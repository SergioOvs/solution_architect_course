# Как референсная модель BIAN помогает в архитектуре данных после слияния
Референсная модель BIAN (Banking Industry Architecture Network) — это стандартизированная карта банковских
бизнес-областей и сущностей. Она позволяет структурировать архитектуру данных, унифицировать терминологию, определить
границы владения и выявить пересечения между системами. Вот как BIAN помогает на каждом этапе:

## Унификация терминологии после слияния
BIAN задаёт единый словарь для всех бизнес-сущностей и процессов. Это позволяет устранить разночтения между FinUnion и
RetailBank, когда одни и те же понятия называются по-разному.

|            Сущность             |  Возможная область BIAN   |    Статус     | Зачем это нужно                      |
|:-------------------------------:|:-------------------------:|:-------------:|:-------------------------------------|
|         Клиент (Party)          |   Party Data Management   | **Ключевая**  | Единый подход к клиентским данным    |
|  Физическое лицо (Individual)   |   Party Data Management   | подтип Party  | Унификация атрибутов ФЛ              |
| Юридическое лицо (Organization) |   Party Data Management   | подтип Party  | Унификация атрибутов ЮЛ              |
|         Счёт (Account)          |      Current Account      | **Ключевая**  | Унификация модели счёта              |
|          Карта (Card)           |       Card Product        | **Ключевая**  | Унификация карточных продуктов       |
|          Кредит (Loan)          |       Loan Product        | **Ключевая**  | Унификация кредитных продуктов       |
|       Договор (Agreement)       |         Agreement         | **Ключевая**  | Единые правила работы с договорами   |
|    Транзакция (Transaction)     |        Transaction        | **Ключевая**  | Унификация операций                  |
|        Платёж (Payment)         |          Payment          | **Ключевая**  | Унификация платежей                  |
|        Продукт (Product)        |      Product Catalog      | **Ключевая**  | Унификация продуктовой линейки       |
| Обращение клиента (Interaction) |   Customer Interaction    | **Ключевая**  | Единый подход к сервису и претензиям |
|       Согласие (Consent)        |    Consent Management     | **Ключевая**  | Единый подход к согласиям            |
|   Справочник (Reference Data)   | Reference Data Management |     Доп.      | Унификация справочников              |
|       Документ (Document)       |    Document Management    |     Доп.      | Унификация документооборота          |
|   Риск/Скоринг (Risk/Scoring)   |      Risk Management      |     Доп.      | Унификация рисковых моделей          |

## Определение границ владения данными
BIAN чётко разделяет бизнес-области и их ответственность. Это помогает назначить владельцев данных и избежать
дублирования функций между системами.

|       Область BIAN        |             Ключевые сущности             |      Владелец данных       | Зачем это нужно                                   |
|:-------------------------:|:-----------------------------------------:|:--------------------------:|:--------------------------------------------------|
|   Party Data Management   | Клиент, Физическое лицо, Юридическое лицо |   MDM/Client Data Office   | Централизованное управление клиентскими данными   |
|      Current Account      |             Счёт, Транзакция              |        Core Banking        | Операционное владение счетами и транзакциями      |
|       Card Product        |                   Карта                   |    Cards/Product Office    | Централизованное управление карточными продуктами |
|       Loan Product        |                  Кредит                   |    Loans/Product Office    | Централизованное управление кредитными продуктами |
|         Agreement         |                  Договор                  |    Legal/Product Office    | Централизованное управление договорами            |
|          Payment          |                  Платёж                   |   Payments/Core Banking    | Централизованное управление платежами             |
|      Product Catalog      |                  Продукт                  |       Product Office       | Централизованное управление продуктами            |
|   Customer Interaction    |                 Обращение                 |     CRM/Contact Center     | Владение сервисными и регуляторными данными       |
|    Consent Management     |                 Согласие                  |       Compliance/CRM       | Владение согласиями                               |
| Reference Data Management |                Справочник                 | MDM/Reference Data Office  | Централизованное управление справочниками         |
|    Document Management    |                 Документ                  | Document Management Office | Централизованное управление документами           |
|      Risk Management      |               Риск/Скоринг                |        Risk Office         | Централизованное управление рисками               |

## Поиск пересечений между системами FinUnion и RetailBank
BIAN позволяет сопоставить сущности и процессы обеих платформ, выявить дубли и пересечения, а также определить,
какие данные требуют мастеринга.

|     Сущность     |                            FinUnion                            |                       RetailBank                        |               Пересечение/Дубли               | Решение                                                                                                                |
|:----------------:|:--------------------------------------------------------------:|:-------------------------------------------------------:|:---------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------|
|      Клиент      |              FinUnion CRM, FinUnion Core Banking               |         RetailBank CRM, RetailBank Core Banking         | Дублирование клиентов, разные идентификаторы  | MDM-хаб, единый идентификатор (Party Data Management)                                                                  |
| Физическое лицо  |                          FinUnion CRM                          |                     RetailBank CRM                      |                Дублирование ФЛ                | MDM-хаб, единый идентификатор                                                                                          |
| Юридическое лицо |                          FinUnion CRM                          |                     RetailBank CRM                      |                Дублирование ЮЛ                | MDM-хаб, единый идентификатор                                                                                          |
|       Счёт       |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 | Разные модели счетов, несогласованные статусы | Current Account, унификация; мастер остаётся в Core Banking (FU Core → единый Core Banking в цели), MDM не назначается |
|      Карта       |      FinUnion Core Banking, FinUnion ESB, Карты FinUnion       |        RetailBank Core Banking, Карты RetailBank        |    Разные статусы, несогласованные тарифы     | Card Product, унификация; мастер — Cards/Product Office у профильной системы, не MDM                                   |
|      Кредит      | FinUnion Core Banking, FinUnion ESB, FU Заимствования FinUnion | RetailBank Core Banking, Заимствования RetailBank Loans |    Разные правила, несогласованные статусы    | Loan Product, унификация; мастер — Loans/Product Office у профильной системы, не MDM                                   |
|     Договор      |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                 Разные модели                 | Agreement, унификация                                                                                                  |
|    Транзакция    |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                Разные форматы                 | Transaction, унификация; мастер — Current Account (Core Banking), не MDM                                               |
|      Платёж      |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                Разные статусы                 | Payment, унификация; мастер — Payments/Core Banking                                                                    |
|     Продукт      |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |            Разные коды и названия             | Product Catalog, кросс-маппинг; золотая запись продукта — MDM-хаб                                                      |
|    Обращение     |                          FinUnion CRM                          |                     RetailBank CRM                      |                Разные процессы                | Customer Interaction, единый пайплайн                                                                                  |
|     Согласие     |                          FinUnion CRM                          |                     RetailBank CRM                      |                Разные процессы                | Consent Management, единый пайплайн                                                                                    |
|    Справочник    |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                  Разные коды                  | Reference Data Management, кросс-маппинг; мастер — MDM/Reference Data Office                                           |
|     Документ     |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                Разные форматы                 | Document Management, унификация                                                                                        |
|   Риск/Скоринг   |              FinUnion Core Banking, FinUnion ESB               |                 RetailBank Core Banking                 |                 Разные модели                 | Risk Management, унификация моделей                                                                                    |

## Подготовка целевых доменов данных и data products
BIAN помогает сформировать целевые домены данных, определить их границы и ответственных, а также спроектировать
data products для аналитики и сервисов.

|    Целевой домен    |               Область BIAN               |                                    Ключевые сущности                                    |                              Data Products                               |          Владелец           |
|:-------------------:|:----------------------------------------:|:---------------------------------------------------------------------------------------:|:------------------------------------------------------------------------:|:---------------------------:|
| Клиентский профиль  |          Party Data Management           |                        Клиент, Физическое лицо, Юридическое лицо                        |                          Customer 360, MDM-хаб                           |   MDM/Client Data Office    |
| Операционный контур |             Current Account              |                                Счёт, Транзакция, Платёж                                 |                    Account Snapshot, Transaction Flow                    |        Core Banking         |
|  Карточный контур   |               Card Product               |                                          Карта                                          |                      Card Portfolio, Card Lifecycle                      |    Cards/Product Office     |
|  Кредитный контур   |               Loan Product               |                                         Кредит                                          |                      Loan Portfolio, Loan Lifecycle                      |    Loans/Product Office     |
|  Договорной контур  |                Agreement                 |                                         Договор                                         |                   Agreement Vault, Agreement Lifecycle                   |    Legal/Product Office     |
| Продуктовый каталог |             Product Catalog              |                                         Продукт                                         |                    Product Catalog, Offer Management                     |       Product Office        |
| Сервис и комплаенс  | Customer Interaction, Consent Management |                                   Обращение, Согласие                                   |                      Interaction Hub, Consent Vault                      |     CRM/Contact Center      |
|   Документооборот   |           Document Management            |                                        Документ                                         |                    Document Vault, Document Lifecycle                    | Document Management Office  |
|   Рисковый контур   |             Risk Management              | Риск/Скоринг (RiskScoring), Клиент, Кредит (Счёт, Транзакция — контекст расчёта, не FK) | Risk Scoring Hub, Fraud Detection, AML Monitoring, Credit Risk Dashboard | Risk Office/Risk Management |