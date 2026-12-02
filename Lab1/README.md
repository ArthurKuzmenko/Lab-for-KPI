# Завдання 1 - Домен і модель даних (ER)

## Предметна область
Система бронювання та оренди автомобілів у мережі філій (USER,CAR,OFFICE,BOOKING).

## Фінальна концептуальна ER-діаграма (3NF)

```mermaid
erDiagram
    USER ||--o{ BOOKING : "creates"
    CAR ||--o{ BOOKING : "contains"
    OFFICE ||--o{ CAR : "places"

    USER {
        uuid user_id PK
        string *full_name
        string *email
        string phone
    }
    CAR {
        uuid car_id PK
        uuid office_id FK
        string *brand
        string *model
        number *daily_rate
    }
    OFFICE {
        uuid office_id PK
        string *city
        string *address
    }
    BOOKING {
        uuid booking_id PK
        uuid user_id FK
        uuid car_id FK
        string *start_date
        string *end_date
        number *total_price
    }
```

## Артефакти
- Вхідна специфікація та критерії: [spec.md](./spec.md)
- Код діаграми Mermaid: [model.mmd](./model.mmd)
- Архітектурне рішення (MADR): [adr/0001-domain-normalization.md](./adr/0001-domain-normalization.md)
- Слід роботи з AI: [ai/prompts.md](./ai/prompts.md)
- Захист та аудит: [DEFENSE.md](./DEFENSE.md)