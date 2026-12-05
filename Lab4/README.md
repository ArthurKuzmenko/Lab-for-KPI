# Завдання 4 - Процес/поведінка(Activity)

## Предметна область

Система бронювання та оренди автомобілів у мережі філій, наскрізний процес створення бронювання автомобіля за участю 4 виконавців(Client:USER, BookingUI,BookingController,PaymentGateway).

## Фінальна Activity діаграма процесу

```mermaid
flowchart LR
    Start((Початок))

    subgraph Client ["Клієнт (Client : USER)"]
        direction TB
        C1[Обрати філію, авто та дати оренди]
        C2[Переглянути базову суму та таймер 15 хв]
        D2{Ввести промокод?}
        C3[Ввести промокод]
        C4[Підтвердити оплату на Сайті]
        C5[Отримати сповіщення про скасування]
        C6[Отримати квитанцію підтвердженого бронювання]
        End((Кінець))
    end

    subgraph UI ["Сайт (BookingUI)"]
        direction TB
        S1[Передати запит initiateBooking]
        S2[Вивести «Автомобіль недоступний на вибрані дати»]
        S3[Відобразити базову суму та таймер 15 хв]
        S4[Передати запит validateAndApplyPromo]
        S5[Оновити суму до сплати на екрані]
        S6[Показати повідомлення про недійсний промокод]
        S7[Надіслати запит на проведення оплати]
        S8[Відобразити повідомлення про відмову або таймаут]
        S9[Відобразити квитанцію успішного бронювання]
    end

    subgraph Ctrl ["Сервіс бронювання (BookingController)"]
        direction TB
        B1[Перевірити LockCache та перетин у RentalDB]
        D1{Автомобіль вільний?}
        B_ERR[Повернути помилку slotUnavailable]
        B2[Заблокувати слот у LockCache на 15 хв та обчислити total_price]
        B3[Повернути параметри сесії та вартість на Сайт]
        B4[Перевірити промокод у довіднику PromoConfig]
        D3{Промокод дійсний?}
        B5[Перерахувати total_price зі знижкою]
        B6[Зберегти базову ціну та перевірити блок у LockCache]
        B7[Ініціювати транзакцію в Платіжному шлюзі]
        D4{Оплату підтверджено за 15 хв?}
        B8[Зняти блок у LockCache без запису BOOKING]
        Fork[Fork]
        B9[Створити запис BOOKING у RentalDB]
        B10[Зняти 15-хвилинне блокування в LockCache]
        B11>Надіслати підтвердження bookingConfirmed]
        Join[Join]
    end

    subgraph Pay ["Платіжний шлюз (PaymentGateway)"]
        direction TB
        P1[Обробити платіж у межах 15-хвилинної сесії]
    end

    Start --> C1
    C1 --> S1
    S1 --> B1
    B1 --> D1

    D1 -- "Ні [SC-03]" --> B_ERR
    B_ERR --> S2
    S2 --> C1

    D1 -- "Так [SC-01]" --> B2
    B2 --> B3
    B3 --> S3
    S3 --> C2
    C2 --> D2

    D2 -- "Ні (до оплати) [SC-01]" --> C4
    D2 -- "Так [UC-4]" --> C3
    C3 --> S4
    S4 --> B4
    B4 --> D3

    D3 -- "Так [SC-02]" --> B5
    B5 --> S5
    S5 --> C4

    D3 -- "Ні [SC-05]" --> B6
    B6 --> S6
    S6 --> D2

    C4 --> S7
    S7 --> B7
    B7 --> P1
    P1 --> D4

    D4 -- "Ні [SC-04]" --> B8
    B8 --> S8
    S8 --> C5
    C5 --> End

    D4 -- "Так [SC-01 / SC-02]" --> Fork
    Fork --> B9
    Fork --> B10
    Fork --> B11

    B9 --> Join
    B10 --> Join
    B11 --> S9
    S9 --> Join

    Join --> C6
    C6 --> End

    style Fork fill:#222,stroke:#222,color:#fff
    style Join fill:#222,stroke:#222,color:#fff
```

## Артефакти

* Вхідна специфікація та критерії:[spec.md](spec.md)
* Код діаграми Mermaid:[diagrams/UC2-activity.mmd](diagrams/UC2-activity.mmd)
* PNG рендер діаграми:[diagrams/UC2-activity.png](diagrams/UC2-activity.png)
* Архітектурне рішення(MADR):[adr/0001-activity-flow.md](adr/0001-activity-flow.md)
* Слід роботи з AI:[ai/prompts.md](ai/prompts.md)
* Захист та аудит:[DEFENSE.md](DEFENSE.md)