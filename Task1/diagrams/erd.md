# ERD — логическая модель данных FinUnion + RetailBank

```mermaid
erDiagram
    CLIENT ||--o{ CONSENT : "даёт"
    CLIENT ||--o{ AGREEMENT_PARTY_ROLE : "участвует"
    AGREEMENT ||--|{ AGREEMENT_PARTY_ROLE : "имеет участников"
    CLIENT ||--o{ LOAN_APPLICATION : "подаёт"
    CLIENT ||--o{ CASE : "создаёт"
    PRODUCT ||--o{ AGREEMENT : "оформляется как"
    PRODUCT ||--o{ LOAN_APPLICATION : "запрашивается"
    AGREEMENT ||--o{ ACCOUNT : "порождает"
    AGREEMENT ||--o| LOAN : "специализируется"
    LOAN_APPLICATION ||--o| LOAN : "приводит к"
    ACCOUNT ||--o{ CARD : "привязаны"
    ACCOUNT ||--o{ TRANSACTION : "движения"
    ACCOUNT ||--o{ PAYMENT : "инициируются"
    CARD ||--o{ TRANSACTION : "карточные операции"
    PAYMENT ||--o{ TRANSACTION : "порождает проводки"
    CASE }o--o| AGREEMENT : "относится к"
    BRANCH_REF ||--o{ AGREEMENT : "точка оформления"
    SEGMENT_REF ||--o{ CLIENT : "сегментирует"

    CLIENT {
        string client_id PK "целевой корпоративный ID"
        string source_ids "FU CRM ID, RB CRM ID"
        string party_type "ФЛ / ЮЛ / ИП"
        string full_name
        string inn
        string doc_number "паспорт / ОГРН"
        date   birth_date
        string phone
        string email
        string segment_code FK
        string status
    }
    CONSENT {
        string consent_id PK
        string client_id FK
        string consent_type "ПДн / коммуникации / БКИ"
        string channel
        date   given_at
        date   revoked_at
        string status
    }
    AGREEMENT {
        string agreement_id PK
        string product_id FK
        string number
        date   opened_at
        date   closed_at
        string status
        string branch_code FK
        string currency
    }
    AGREEMENT_PARTY_ROLE {
        string agreement_id FK
        string client_id FK
        string role "владелец / созаёмщик / поручитель"
        date   valid_from
        date   valid_to
    }
    ACCOUNT {
        string account_id PK
        string agreement_id FK
        string account_number "20 знаков"
        string account_type
        string currency
        string status
        decimal balance
    }
    CARD {
        string card_id PK
        string account_id FK
        string pan_token "токен, PAN не хранится"
        string card_type
        string payment_system
        string status
        date   expires_at
    }
    LOAN {
        string loan_id PK
        string agreement_id FK
        string application_id FK
        decimal principal
        decimal rate
        int    term_months
        decimal outstanding
        int    dpd "дней просрочки"
    }
    LOAN_APPLICATION {
        string application_id PK
        string client_id FK
        string product_id FK
        decimal requested_amount
        string channel
        string status
        int    score
        string decision
    }
    TRANSACTION {
        string txn_id PK
        string account_id FK
        string card_id FK "опционально"
        string payment_id FK "опционально"
        string txn_type
        decimal amount
        string currency
        datetime txn_at
        string mcc
        string status "авторизована / подтверждена / сторно"
    }
    PAYMENT {
        string payment_id PK
        string account_id FK
        string beneficiary "реквизиты получателя"
        decimal amount
        string purpose
        string status
        string aml_check "результат 115-ФЗ"
    }
    PRODUCT {
        string product_id PK
        string code
        string name
        string category
        string tariff_plan
        date   valid_from
        date   valid_to
        string status
    }
    CASE {
        string case_id PK
        string client_id FK
        string agreement_id FK "опционально"
        string case_type "вопрос / претензия / заявка"
        string channel
        string status
        datetime created_at
        datetime closed_at
    }
    BRANCH_REF {
        string branch_code PK
        string name
        string region
        string status
    }
    SEGMENT_REF {
        string segment_code PK
        string name
        date   valid_from
        date   valid_to
    }
```

Примечания:

- `CLIENT` — Party (ФЛ/ЮЛ — подтипы, на диаграмме не разворачиваются для читаемости).
- `BRANCH_REF` и `SEGMENT_REF` показаны как представители группы НСИ; полный состав — в entities.md.
- PAN карты в модели отсутствует — хранится только токен (PCI DSS, см. data-classification.md).
