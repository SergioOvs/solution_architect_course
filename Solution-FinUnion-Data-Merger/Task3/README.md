# Целевая архитектура данных и аналитическая платформа объединённого банка
## Назначение
Спроектировать целевую архитектуру данных объединённого банка (FinUnion + RetailBank) через 12 месяцев: компоненты
операционного и аналитического контура, сравнение архитектурных вариантов, пайплайны данных, аналитическую модель и
доменные data-продукты. Рабочий горизонт — два состояния: промежуточное (3 месяца, MVP) и целевое (12 месяцев).

## Структура решения
Решение состоит из 10 взаимосвязанных документов:
1. [`target-data-architecture.md`](target-data-architecture.md) - целевая архитектура To-Be (12 мес.): компоненты,
потоки, слои хранения, принципы, BIAN
2. [`flowchart_target_data_architecture.mmd`](diagrams/flowchart_target_data_architecture.mmd) - диаграмма целевой
архитектуры To-Be (12 мес.)
3. [`architecture-options.md`](architecture-options.md) - сравнение DWH PostgreSQL / Data Lakehouse / Data Mesh по 10
критериям, выбор гибрида
4. [`data-pipelines.md`](data-pipelines.md) - реестр пайплайнов (5 на 3 мес.: PL-CUSTOMER, PL-FINFACTS,
PL-CARD-EVENTS, PL-REG-REPORT, PL-INTERACTION-CONSENT; 6 на 12 мес.: добавляется PL-DOMAIN-DATA-PRODUCTS),
описания, таблица перехода между состояниями, сценарии больших данных
5. [`flowchart_mvp_data_pipelines.mmd`](diagrams/flowchart_mvp_data_pipelines.mmd) - диаграмма пайплайнов промежуточного
состояния (3 мес.)
6. [`flowchart_target_data_pipelines.mmd`](diagrams/flowchart_target_data_pipelines.mmd) - диаграмма пайплайнов целевого
состояния (12 мес.)
7. [`analytical-model.md`](analytical-model.md) - аналитическая модель "звезда" для анализа транзакций: факт
`fact_transactions` + 8 плоских измерений (`dim_customer`, `dim_account`, `dim_card`, `dim_product`, `dim_agreement`,
`dim_channel`, `dim_date`, `dim_currency`)
8. [`er_analytical_model.mmd`](diagrams/er_analytical_model.mmd) - ER-диаграмма аналитической модели
9. [`data-products.md`](data-products.md) - 5 доменных data-продуктов (Customer 360, Transaction Hub, Card Events
Product, Risk Data Product, Interaction & Consent Product) + соответствие названий reference-model
10. [`dwh-lakehouse.md`](dwh-lakehouse.md) - сравнение DWH PostgreSQL и Data Lakehouse для кейса, роль Iceberg/Trino,
что остаётся в DWH и что попадает в Lakehouse (и почему), ограничения выбранного подхода

## Карта решений
### Целевая архитектура
Гибрид: операционный контур (единые Core Banking/CRM/Card/Loan => Kafka (целевое состояние; на MVP — CDC через
Integration Layer) => Integration Layer) + аналитический контур (DWH PostgreSQL — регламентная отчётность, ACID-витрины;
Data Lakehouse Bronze/Silver/Gold — большая история, события, полуструктура, ML, доменные продукты; на MVP — пилотный
контур Lakehouse только для событий FinUnion, поток 3.3, полный медальон/Trino/доменные продукты — 12 мес.). MDM Customer
Hub — золотые записи клиентов и справочников для обоих контуров (мастер для Party, Product, Reference Data; не мастер
для финансовых фактов). Trino — SQL-доступ к Gold; Airflow — оркестрация; DataHub — каталог/lineage/контракты/владельцы.
Принципы: разделение контуров, единый источник правды через MDM Customer Hub, событийная интеграция (целевое состояние),
медальонная архитектура, семантический слой и governance, масштабируемость вычислений отдельно от хранения, безопасность
(ФЗ-152, PCI DSS).

Почему DWH и Lakehouse дополняют друг друга; что остаётся в DWH (регламентная отчётность, ACID-витрины, регуляторные
выгрузки, золотые записи из MDM Customer Hub) и что попадает в Lakehouse (история карточных операций и событий каналов,
архивы после слияния совместно с Объектным хранилищем файлов, полуструктурированные логи, ML-фичи + оценки RiskScoring,
доменные продукты); роль Iceberg (табличный формат, ACID таблиц, снимки/time travel, pruning) и Trino (SQL-движок
Lakehouse, не хранит, не заменяет DWH); 8 ограничений гибрида.

### Сравнение вариантов
Три подхода (DWH PostgreSQL, Data Lakehouse, Data Mesh) сравнены по 10 критериям;
выбран гибрид DWH + Lakehouse + элементы Data Mesh поверх централизованной платформы — ни один чистый подход
не закрывает обе нагрузки (регламентная отчётность и большая история/события/ML) и оба горизонта (3 и 12 мес.).
Полноценный Data Mesh не проектируется.

### Пайплайны
5 пайплайнов промежуточного состояния (PL-CUSTOMER — простой batch DWH на 3 мес., PL-FINFACTS, PL-CARD-EVENTS —
сценарий обработки большой истории в DWH, PL-REG-REPORT, PL-INTERACTION-CONSENT: CDC/ELT в Поисковый движок, Объектное
хранилище файлов, DWH; метаданные в DataHub) и 6 целевых (добавляется PL-DOMAIN-DATA-PRODUCTS); таблица перехода между
состояниями; сценарии больших данных А/Б (промежуточное: архивы после слияния в DWH, batch + CDC; без Kafka на MVP) и
В/Г/Д/Е (целевое: потоковые карточные события и репликация финансовых фактов в Lakehouse Gold, публикация доменных
продуктов, near real-time поиск и lineage обращений/согласий). Пилотный контур Lakehouse на MVP — только события
FinUnion (поток 3.3).

### Аналитическая модель
Одна область — анализ транзакций по счетам и картам; схема "звезда": факт `fact_transactions` + 8 плоских измерений
(`dim_customer`, `dim_account`, `dim_card`, `dim_product`, `dim_agreement`, `dim_channel`, `dim_date`, `dim_currency`).
Обоснование OLAP-пригодности (одна гранулярность, плоские измерения, единая версия показателей в core DWH, суррогатные
ключи и дедупликация через `load_id`, простота для BI, соответствие DWH/Lakehouse Gold/Trino). Справочник №11 (MDM
Reference Data) — атрибуты плоских измерений (сегмент в dim_customer, тариф в dim_product), не девятое измерение.

### Доменные data-продукты
5 продуктов с доменом BIAN, основными данными (факты/измерения задачи 4 + золотые записи MDM Customer Hub), владельцем
и потребителями (Customer 360, Transaction Hub, Card Events Product, Risk Data Product, Interaction & Consent Product);
принципы data-продукта (продукт ≠ таблица, домен владеет продуктом по бизнес-возможности, публикация через контракт,
единая семантика через центр, централизованная платформа самообслуживания, Data Mesh не заменяет DWH/Lakehouse, границы
не пересекают BIAN без обоснования, мастер продукта не переписывает SoR). Отдельные строки «в реестре нет»:
Справочник продукта (Product Catalog), Справочник (Reference Data) — справочники MDM Customer Hub, не data-продукты;
документы — файловый контур (Объектное хранилище файлов + учётная запись документа в MDM Customer Hub). Соответствие
названий reference-model — раздел в data-products.md.

## Потоки данных (кратко)
- Операционные системы => Kafka (CDC/события, целевое состояние; на MVP — CDC через Integration Layer, без Kafka) =>
Integration Layer => DWH (batch, Airflow/dbt) и Lakehouse (streaming/CDC, Bronze/Silver/Gold; на MVP — пилот событий
FinUnion, поток 3.3).
- MDM Customer Hub поставляет мастер-данные в оба контура: суррогатные ключи, справочники, атрибуты клиентов
(GlobalPartyID для всех систем).
- DataHub собирает метаданные от всех компонентов: схемы таблиц, владельцев, контракты данных, lineage.
- BI подключается к витринам DWH напрямую из DWH (PostgreSQL) и к подготовленным таблицам Gold-слоя Lakehouse через
Trino.
- Trino предоставляет SQL-доступ к Gold-слою Lakehouse для BI-платформы (читает только нужные столбцы Parquet Gold).
- Поисковый контур: CRM обеих платформ => Поисковый движок — полнотекстовый индекс обращений и согласий (на MVP индекс
охватывает обращения и согласия из CRM); запись живёт в CRM, индекс — проекция, не хранилище записи.
- Файловый контур: документальные системы обеих платформ => Объектное хранилище (файл: сканы договоров, KYC, согласия,
вложения обращений, batch-выгрузки, архивы; на MVP — файлы новых договоров и согласий) => MDM Customer Hub (учётная
запись документа: метаданные, FK на владельца/договор/обращение/согласие/продукт); ссылки на документы возвращаются в
операционные системы.
- Событийный контур риска: риск-системы FinUnion (на MVP — пилот; целевое — обе платформы) => Lakehouse Gold
(событийные и ML-данные скоринга и антифрода, streaming); отчётные значения RiskScoring => DWH (batch по расписанию
отчётности).
- Регуляторная отчётность — batch-выгрузка из DWH (внешний потребитель, XML/XLSX/CSV по форматам регулятора,
электронная подпись, шифрование выгрузок).