# Use Case: UC-2 створення бронювання автомобіля

## Опис:
Прецедент описує бронювання вільного автомобіля в вибраній філії від вибору авто й дат оренди(ISO-8601 start_date,end_date) до підтвердження онлайн оплати(UC-3 через «include») з можливістю застосування промокоду(UC-4 через «extend»).
Взаємодія узгоджена з ER моделлю 1 завдання(USER,CAR,OFFICE,BOOKING) без зміни схеми бази даних,15 хвилинне утримання слота і валідація промокодів винесені в оперативний кеш lockcache та довідник promoconfig.

## Критерії прийняття:
1. Узгодженість з ER моделлю: всі учасники та параметри(тобто user_id,car_id,office_id,start_date,end_date,total_price) відповідають сутностям USER,CAR,OFFICE,BOOKING без додавання нових полів в базу даних.
2. Атомарність та консистентність кешу: захоплення блокування виконується атомарно,всі операції з кешем використовують складений ключ(car_id,start_date,end_date) з TTL 900s.
3. Єдиний контракт сервісів: виклик синхронної оплати в PaymentGateway уніфікований як charge(user_id,total_price) в всіх сценаріях,будь яка відповідь шлюзу має відповідний вихідний запит.
4. Структурна повнота UML: кожна діаграма містить комбіновані фрагменти(alt чи opt) з всіма гілками розгалуження та наскрізні activation bars на лініях BookingUI і BookingController поверх рамок фрагментів.

## Учасники взаємодії:
1. Клієнт(Client : USER) це авторизований користувач який обирає філію,авто,дати оренди,вводить промокод і підтверджує оплату.
2. Сайт(BookingUI) це веб-інтерфейс вибору авто,введення промокоду,таймера на 15 хвилин і статусів бронювання.
3. Сервіс бронювання(BookingController) це контролер який перевіряє доступність,керує блокуванням,рахує total_price і координує оплату.
4. Кеш блокувань(LockCache) це сховище тимчасових блокувань слотів за ключем(car_id,start_date,end_date) з TTL 900 с.
5. Довідник промокодів (PromoConfig) це реєстр промокодів з ставкою знижки та строком дії поза базою даних.
6. База даних(RentalDB) це реляційна база даних для перевірки перетину інтервалів в BOOKING та збереження підтвердженого бронювання.
7. Платіжний шлюз(PaymentGateway) це зовнішній сервіс синхронної онлайн оплати.

## Опис кожного сценарію

### SC-01: Успішне створення бронювання та оплата оренди
BookingUI передає initiateBooking(user_id,car_id,office_id,start_date,end_date) до BookingController.Контролер атомарно резервує слот через tryAcquireLock(car_id,start_date,end_date,900s) в LockCache та перевіряє перетин дат через checkBookingOverlap(car_id,start_date,end_date) в RentalDB.
- ALT [слот вільний:lockStatus == acquired && hasOverlap == false]: BookingController розраховує ціну, проводить оплату charge в PaymentGateway,зберігає запис через insertBooking в RentalDB,звільняє кеш releaseLock та повертає bookingConfirmed на BookingUI.
- ALT [слот зайнятий:lockStatus == locked || hasOverlap == true]: за наявності тимчасового лока в кеші він знімається через releaseLock, BookingController повертає slotUnavailable(409 Conflict).

![Sequence-діаграма SC-01](diagrams/SC-01.png)

### 2. SC-02: Створення бронювання з застосуванням дійсного промокоду
На екрані активної сесії клієнт вводить промокод KPI2026.
- OPT [клієнт застосовує промокод]: BookingUI викликає validateAndApplyPromo(session_id,KPI2026),контролер отримує правила з PromoConfig, перераховує суму і повертає updatedPrice(3600).
Після підтвердження клієнтом контролер виконує charge(user_id,3600),записує insertBooking в RentalDB,знімає блокування releaseLock(car_id,start_date,end_date) і повертає bookingConfirmed(booking_id,3600).

![Sequence-діаграма SC-02](diagrams/SC-02.png)

### 3. SC-03: Відхилення бронювання через стан гонки
Клієнт намагається забронювати авто яке щойно перехопив інший користувач. BookingController виконує атомарну спробу захоплення tryAcquireLock(car_id,start_date,end_date,900s).
- ALT [слот уже заблоковано в кеші:lockStatus == locked]: контролер зразу відхиляє запит без звернення до RentalDB.
- ALT [в кеші чисто, але запис з'явився в базі даних lockStatus == acquired && hasOverlap == true]: checkBookingOverlap повертає true, контролер знімає лок через releaseLock(car_id,start_date,end_date) і повертає slotUnavailable(409 Conflict).

![Sequence-діаграма SC-03](diagrams/SC-03.png)

### 4. SC-04: Скасування резервування через відмову або вичерпання часу оплати
Слот заблоковано в LockCache, клієнт ініціює оплату, після чого BookingController надсилає запит charge(user_id,total_price) до PaymentGateway.
- ALT [платіжний шлюз відхилив транзакцію]: PaymentGateway повертає paymentDeclined(reason), контролер знімає блокування через releaseLock(car_id,start_date,end_date) і повертає paymentFailed без запису в RentalDB.
- ALT [спливли 15 хвилин очікування]: LockCache видаляє ключ за таймаутом і надсилає подію onKeyExpired(car_id,start_date, end_date,session_id) до BookingController який закриває сесію без звернення до бази даних.

![Sequence-діаграма SC-04](diagrams/SC-04.png)

### 5. SC-05: Відхилення недійсного промокоду зі збереженням базової вартості
Під час активної сесії бронювання клієнт вводить промокод і натискає "Застосувати". BookingController запитує правила в PromoConfig через getPromoRule.
- ALT [промокод недійсний або прострочений: promoInvalid(EXPIRED)]: контролер зберігає базову ціну, перевіряє активність блокування через extendOrVerifyLock(car_id,start_date,end_date) в LockCache і повертає promoRejected(4000,reason).
- **ALT [промокод дійсний: promoValid(discount)]:** контролер перераховує вартість з врахуванням знижки, перевіряє активність блокування в LockCache та повертає updatedPrice(new_total).

![Sequence-діаграма SC-05](diagrams/SC-05.png)