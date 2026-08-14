# Целевая архитектура данных (To-Be, 12 месяцев)

```mermaid
flowchart TB
    subgraph OLTP["Операционный слой (OLTP)"]
        CRM["FU CRM
        (единый фронт + КЦ)"]
        CORE["FU Core Banking
        (+ портфель RB)"]
        CARDS["FU Cards
        (PCI-контур)"]
        LOANS["FU Loans
        (единый конвейер)"]
        MDM[("MDM
        Customer Hub + RDM:
        клиенты, согласия,
        НСИ, продуктовый каталог")]
    end

    subgraph INT["Интеграционный слой"]
        API["API-шлюз /
        сервисы данных (sync)"]
        KAFKA{{"Kafka + Schema Registry
        события, DLQ"}}
        CDC["CDC (Debezium)"]
    end

    subgraph LH["Lakehouse (S3 + Iceberg + Trino)"]
        BRONZE[("Bronze
        сырые события, выгрузки,
        архив RB")]
        SILVER[("Silver
        очищенные, согласованные,
        единый ID")]
        GOLD[("Gold
        наборы для потребителей")]
        TRINO["Trino (SQL-доступ)"]
    end

    subgraph DWHL["DWH (PostgreSQL)"]
        STG[("staging")]
        COREL[("core: согласованная
        модель, SCD2")]
        MARTS[("data marts
        (звезда)")]
    end

    subgraph GOV["Управляющий слой"]
        AF["Airflow (оркестрация)"]
        DBT["dbt (трансформации DWH)"]
        DH["DataHub
        каталог, lineage, владельцы"]
        DQ["DQ-контур
        правила, карантин, пороги"]
    end

    subgraph CONS["Потребители"]
        BI["BI (единый)"]
        RISK["Риск-модели / антифрод
        (+ графовая БД на токенах)"]
        SEARCH["OpenSearch (КЦ)"]
        REG([Регулятор])
        AN([Аналитики])
    end

    CRM & LOANS -->|события| KAFKA
    CORE --> CDC --> KAFKA
    CARDS -->|"операции (токены)"| KAFKA
    MDM -->|"золотые записи, НСИ"| KAFKA
    CRM & CORE & CARDS & LOANS <-->|sync-запросы| API
    API <--> MDM

    KAFKA --> BRONZE
    KAFKA --> STG
    BRONZE --> SILVER --> GOLD
    GOLD --> TRINO
    SILVER -.->|"агрегаты истории"| STG
    STG --> COREL --> MARTS

    MARTS --> BI --> AN
    MARTS -->|"регуляторные выгрузки"| REG
    TRINO --> BI
    TRINO --> RISK
    GOLD --> RISK
    CRM -->|индексация| SEARCH

    AF -.->|оркеструет| STG & COREL & MARTS & BRONZE & SILVER & GOLD
    DBT -.-> COREL & MARTS
    AF & DBT & KAFKA -.->|lineage, метаданные| DH
    DQ -.->|проверки как шаги пайплайнов| AF
```

Пояснения:

- Аналитические потребители не касаются OLTP: данные приходят через CDC/Kafka/batch.
- Bronze хранит и полный архив выведенных систем RB (исторические выгрузки).
- Пунктир Silver → staging DWH: DWH забирает из Lakehouse только агрегаты/срезы истории, необходимые для отчётности; полные детальные данные остаются в Iceberg.
- Критичные бизнес-метрики считаются в dbt-моделях DWH; gold-слой не переопределяет их.
