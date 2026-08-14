# Схема «звезда»: fact_transactions

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_TRANSACTIONS : "customer_key"
    DIM_ACCOUNT ||--o{ FACT_TRANSACTIONS : "account_key"
    DIM_CARD ||--o{ FACT_TRANSACTIONS : "card_key (opt)"
    DIM_PRODUCT ||--o{ FACT_TRANSACTIONS : "product_key"
    DIM_CHANNEL ||--o{ FACT_TRANSACTIONS : "channel_key"
    DIM_MERCHANT_MCC ||--o{ FACT_TRANSACTIONS : "mcc_key (opt)"
    DIM_DATE ||--o{ FACT_TRANSACTIONS : "date_key"
    DIM_CURRENCY ||--o{ FACT_TRANSACTIONS : "currency_key"
    DIM_BRANCH ||--o{ FACT_TRANSACTIONS : "branch_key (opt)"
    DIM_SOURCE_SYSTEM ||--o{ FACT_TRANSACTIONS : "source_key"

    FACT_TRANSACTIONS {
        string source_txn_id "бизнес-ключ источника"
        int    source_key FK
        int    customer_key FK
        int    account_key FK
        int    card_key FK "опционально"
        int    product_key FK
        int    channel_key FK
        int    mcc_key FK "опционально"
        int    date_key FK
        int    currency_key FK
        int    branch_key FK "опционально"
        string txn_type "покупка / перевод / сторно ..."
        string txn_status
        decimal amount_orig "в валюте операции"
        decimal amount_rub "по курсу на дату"
    }
    DIM_CUSTOMER {
        int    customer_key PK "суррогатный, SCD2"
        string client_id "корпоративный ID (псевдоним)"
        string party_type
        string segment
        string region
        string origin_bank "FU / RB"
        date   valid_from
        date   valid_to
    }
    DIM_ACCOUNT {
        int    account_key PK "SCD2"
        string account_type
        string currency
        string status
    }
    DIM_CARD {
        int    card_key PK
        string pan_token
        string card_type
        string payment_system
        string status
    }
    DIM_PRODUCT {
        int    product_key PK "SCD2"
        string product_code "единый каталог"
        string category
        string subcategory
        string tariff_plan
    }
    DIM_CHANNEL {
        int    channel_key PK
        string channel_name "офис / ДБО / моб. / ATM / POS"
    }
    DIM_MERCHANT_MCC {
        int    mcc_key PK
        string mcc_code
        string mcc_category
    }
    DIM_DATE {
        int    date_key PK
        date   calendar_date
        int    month
        int    quarter
        int    year
        bool   is_workday
    }
    DIM_CURRENCY {
        int    currency_key PK
        string currency_code
    }
    DIM_BRANCH {
        int    branch_key PK
        string branch_code "из НСИ"
        string region
    }
    DIM_SOURCE_SYSTEM {
        int    source_key PK
        string system_name "FU Core / RB Core / FU Cards / RB Cards"
    }
```
