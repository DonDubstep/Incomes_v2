## Схема базы данных
```mermaid
erDiagram
    period ||--o{ monthly_balances : ""
    type_money ||--o{ monthly_balances : ""
    type_money ||--o{ incomes : ""
    currency ||--o{ monthly_balances : ""
    currency ||--o{ incomes : ""

    period {
        int id PK
        text name
    }
    type_money {
        int id PK
        text name
    }
    currency {
        int id PK
        text abbr
        text name
        double cource
    }
    monthly_balances {
        int id PK
        int period_id FK
        int type_money_id FK
        int currency_id FK
        double actual_sum
    }
    incomes {
        int id PK
        double amount
        text description
        int type_money_id FK
        int currency_id FK
        text date
    }
```

---

| Таблица | Назначение | Ключевые поля и индексы |
| :--- | :--- | :--- |
| `period` | Отчётные периоды | `id` (PK), `name`(Формат: YYYY-MM) |
| `type_money` | Вид денег | `id` (PK), `name` ("Наличные"/"Безналичные") |
| `currency` | Валюты | `id` (PK), `abbr` ("USD", "RUB", ...) `name` (Полное название), `cource` (Курс в рублях), |
| `monthly_balances` | Записи общих сумм в конце периода | `id`, `period_id` (FK -> period), `type_money_id` (FK -> type_money), `currency_id` (FK -> currency), `actual_sum` (общая сумма денег) |
| `incomes` | Записи поступлений | `id`, `amount`(Сумма поступлений), `description` (Описание), `type_money_id` (FK -> type_money), `currency_id` (FK -> currency), `date` (Дата поступления) |
