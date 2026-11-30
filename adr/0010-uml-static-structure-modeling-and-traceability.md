---
status: "accepted"
date: 2026-11-30
decision-makers: А. В. Голуб (Архитектор / Исполнитель)
consulted: В. О. Кожемякин (@vlad200712)
informed: Преподаватель (О. М. Внук)
---

# Моделирование статической структуры системы Cheq на языке UML 2.5 (классы, компоненты, развёртывание) и сквозная трассируемость с динамическими моделями

## Контекст и постановка задачи

В лабораторной работе № 5 была построена модель динамического поведения Android-приложения **Cheq** (`uml/models/01-use-case.puml`–`04-sequence.puml`, `SDD v0.4`, `ADR-0009`). В рамках лабораторной работы № 6 необходимо дополнить документацию (`SDD`, `ADR`) моделями **статической структуры системы** на языке UML 2.5 — диаграммой классов, диаграммой компонентов и диаграммой развёртывания, объяснить механизмы их построения и связи как между собой, так и с динамическими представлениями ЛР № 5, а также продолжить разработку и регрессионную верификацию функционала по Плану v3 (итерация 5: `F-13`, `F-14`, `F-15.3`, `F-16.2`).

Ключевые вопросы проектирования:
1. Как представить статическую структуру Cheq в нотации UML 2.5 так, чтобы диаграммы классов, компонентов и развёртывания однозначно отражали реальную двухмодульную кодовую базу (`:core` и `:app`), интерфейсы, порты и артефакты ARM64 APK?
2. Какими механизмами связей обеспечить сквозную трассируемость от динамических сценариев ЛР № 5 (`UC-01`–`UC-10`, `Activity`, `State Machine`, `Sequence`) к классам, подсистемам/компонентам и физическим узлам/артефактам развёртывания?

## Драйверы решения

* **Единообразие с ЛР № 5 (`Diagrams-as-Code`):** продолжение серии `uml/models/01..04*.puml` моделями `05-class.puml`, `06-component.puml`, `07-deployment.puml` в едином строгом чёрно-белом стиле PlantUML (`v1.2024.3`, Graphviz `dot 2.44.1`, `PLANTUML_LIMIT_SIZE=8192`).
* **Методические требования ЛР № 6 (UML 2.5 / ISO/IEC 19505):**
  - на диаграмме классов: видимость (`+`, `-`, `#`, `~`), типы и значения атрибутов, сигнатуры операций (включая конструкторы `«create»` и `{static}`), абстрактные классы, `«interface»`, `«record»`, `«enumeration»` и все 6 видов связей (обобщение, реализация, композиция, агрегация, ассоциация, зависимость `«use»`) с ролями и кратностями;
  - на диаграмме компонентов: подсистемы `«subsystem»` с внутренней структурой, внутренние компоненты, граничные порты (`portin`/`portout`), предоставляемые и требуемые интерфейсы в нотации ball-and-socket, соединители сборки и зависимости `«use»`;
  - на диаграмме развёртывания: физические и программные узлы (`«device»`, `«executionEnvironment»`), каналы связи с протоколами и таймаутами, вложенная структура артефакта `cheq-1.0-arm64.apk` (`«file»`, `«folder»`, `«library»`) и связи манифестации (`«manifest»`) к логическим компонентам.
* **Точное соответствие исходному коду и сборке (`REQ-MAINT-001`):** каждый классификатор, порт и артефакт на диаграммах должен соответствовать реальным Java-классам, Gradle-конфигурации (`arm64-v8a`, R8) и схеме `receiptbox.db` v6.

## Рассмотренные варианты

* **Вариант 1: Три текстовые модели PlantUML (`05-class.puml`, `06-component.puml`, двухблочный `07-deployment.puml`) + актуализация `SDD v0.5` и `ADR-0010`**
* **Вариант 2: Смешанное размещение (генерация классов через рефлексию/Doxygen + ручные схемы в Visio/draw.io)**
* **Вариант 3: Использование только C4-диаграмм без детализации портов, интерфейсов ball-and-socket и `«manifest»`**

## Итог решения

Выбран **Вариант 1: 3 текстовые модели PlantUML (`05-class.puml`, `06-component.puml`, `07-deployment.puml` с двумя блоками) и обновление `SDD v0.5` + `ADR-0010`**, поскольку он сохраняет единый цикл текстового ревью в Git с моделями ЛР № 5, полностью покрывает формальную нотацию UML 2.5 (классификаторы, порты, ball-and-socket, `«manifest»`) и воспроизводимо компилируется в PNG без внешних проприетарных средств.

### Механизмы построения и связи между диаграммами

Статическая модель Cheq организована как **трёхуровневая структурная проекция сверху вниз** (от кода к развёртыванию), напрямую сопряжённая с динамической моделью ЛР № 5:

1. **Уровень объектно-ориентированной декомпозиции — Диаграмма классов (`05-class.puml`):**
   - Классификаторы сгруппированы по реальным пакетам: `com.receiptbox.core` (`:core`), `com.waveberry.cheq.data` (`:app/data`), `com.waveberry.cheq.scan & cloud` и `com.waveberry.cheq.ui` (`:app/ui`), а также базовым платформенным типам (`AppCompatActivity`, `AndroidViewModel`, `SQLiteOpenHelper`, `AutoCloseable`).
   - Продемонстрированы все 6 видов связей UML 2.5:
     - **Обобщение (`<|--`):** `MainActivity`, `EditorActivity` → `BaseActivity` → `AppCompatActivity`; `EditorModel` → `AndroidViewModel`; `PendingReceiptStore` → `SQLiteOpenHelper`.
     - **Реализация (`<|..`):** `NbrbRateClient` → `HistoricalRateSource`; `ReceiptStore`, `SettingsPanel` → `AutoCloseable`.
     - **Композиция (`*--`):** `ReceiptDraft "1" *-- "0..200" ReceiptItem : items`; `EditorModel "1" *-- "1" DraftCache : cache`; `SettingsPanel "1" *-- "1" CardManager : cards`; `BudgetProgress *-- BudgetProgress.Level`.
     - **Агрегация (`o--`):** `HistoricalRateRepository` агрегирует `ReceiptStore` и `HistoricalRateSource`; `EditorModel` агрегирует `RecognitionQueue`; `RecognitionQueue` агрегирует `PendingReceiptStore` и `ReceiptRefinement.Cloud`.
     - **Ассоциация (`-->`):** `EditorActivity` → `EditorModel` (`-model`), `MainActivity` → `ReceiptStore` (`-store`) и `SettingsPanel` (`-settings`), `SettingsPanel` → `ReceiptStore` (`-store`).
     - **Зависимость (`..>` `«use»`):** `EditorActivity ..> ReceiptArithmetic`, `MainActivity ..> BudgetProgress`, `ReceiptStore ..> HistoricalRate`, `ReceiptStore ..> BackupCodec ..> BackupSnapshot`, `RecognitionQueue ..> OcrEngine ..> OcrTextMerger`, `RecognitionQueue ..> GroqClient ..> GroqConnection`.

2. **Уровень модульной архитектуры и контрактов — Диаграмма компонентов (`06-component.puml`):**
   - Классы объединены в 5 подсистем `«subsystem»`: `Presentation & UI (:app/ui)`, `Capture & Local OCR (:app/scan)`, `Cloud Adapter (:app/cloud)`, `Persistence & Cache (:app/data)` и `Pure Java Core (:core, Java 17)`.
   - Внешнее взаимодействие подсистем строго инкапсулировано через граничные порты (`portin`/`portout`) и интерфейсы ball-and-socket: `IReceiptStorage`, `IPendingQueue`, `IOcrPipeline`, `IRateSync`, `ReceiptRefinement.Cloud`, `HistoricalRateSource`, `IDomain & IBackupCodec`.
   - Архитектурный инвариант `ADR-0001` (строгая ацикличность `:app → :core`) выражен тем, что все зависимости ядра направлены только внутрь к входным портам `:core`, а внешние сервисы (`Groq API`, `API НБРБ`, `Android Platform`) подключены через выходные порты и стереотипированные зависимости `«HTTPS TLS»`, `«CameraX»`, `«SAF / Intent»`.

3. **Уровень физической топологии и артефактов поставки — Блочная диаграмма развёртывания (`07-deployment.puml`):**
   - **Блок 1 (`07-deployment-1-topology`):** отображает физический узел `«device» Android-смартфон пользователя (arm64-v8a, >= 4 ГБ ОЗУ)`, среду выполнения `«executionEnvironment» ОС Android 8.0–16 (API 26–36) / ART`, приватную песочницу `com.waveberry.cheq` (`allowBackup=false`, `cleartext=false`), встроенный узел `SQLite 3 (WAL, FK=ON)` с файлами `receiptbox.db (v6)` и `pending_receipts.db (v1)`, каталог приватного хранилища (`files/receipts/*.jpg`, `cache/shares/*.txt` с TTL 24 ч, `shared_prefs/preferences.xml`), системные службы Android (`CameraX`, `FileProvider`, `Android SAF`, `ConnectivityManager`), внешний файл резервной копии `cheq-backup-*.zip` (`<= 10 МБ`) и два удалённых HTTPS-узла (`api.groq.com` с таймаутом `<= 55 с`, `api.nbrb.by` с таймаутом `<= 12 с`).
   - **Блок 2 (`07-deployment-2-artifacts`):** раскрывает внутреннюю структуру артефакта `cheq-1.0-arm64.apk` (`AndroidManifest.xml`, `classes.dex` после R8-оптимизации, `res/xml/network_security_config.xml` и `file_paths.xml`, нативные библиотеки `lib/arm64-v8a/libtesseract.so`, `libleptonica.so`, `libmlkit_text.so`, `assets/groq.key`, `assets/tessdata/{rus,eng}.traineddata`, `core-1.0.jar`, `gson-2.13.1.jar`) и связывает их стрелками **`«manifest»`** с компонентами диаграммы компонентов (`Presentation & Queue`, `SQLite Storage`, `Hybrid OCR`, `Cloud Adapter`, `Pure Java Core`).

### Матрица сквозных связей (динамика ЛР № 5 ↔ статика ЛР № 6)

| Динамика ЛР № 5 (`UC` / `Activity` / `State` / `Sequence`) | Классы (`05-class`) | Подсистема и интерфейсы (`06-component`) | Узел и артефакт (`07-deployment`) | Требования и представления |
|---|---|---|---|---|
| `UC-01`, `UC-09`, `Sequence 1`, `State Machine (waiting→processing→ready)` | `EditorActivity`, `EditorModel`, `RecognitionQueue`, `PendingReceiptStore`, `OcrEngine`, `GroqClient`, `GroqConnection`, `OcrTextMerger` | `Presentation & UI` → `IOcrPipeline`, `IPendingQueue`, `ReceiptRefinement.Cloud` → `Capture & Local OCR`, `Cloud Adapter`, `Pure Java Core` | `classes.dex`, `lib/arm64-v8a/*.so`, `tessdata/*.traineddata`, `groq.key` → `pending_receipts.db`, `files/receipts/*.jpg`, канал `HTTPS POST <= 55 с` к `api.groq.com` | `SYS-FUNC-005, 006`, `SYS-NFR-002, 004, 007`; `DV-01, 03, 07, 09, 10, 12` |
| `UC-02`, `UC-08`, `Activity`, `Sequence 2` | `EditorActivity`, `ReceiptDraft`, `ReceiptItem`, `ReceiptArithmetic`, `ReceiptStore` | `Presentation & UI` → `IReceiptStorage`, `IDomain & IBackupCodec` → `Persistence & Cache`, `Pure Java Core` | `classes.dex`, `core-1.0.jar` → `receiptbox.db (v6)` (`receipts`, `items`, `receipt_templates`, `completed_pending`) | `SYS-FUNC-001, 002, 003, 016`, `SYS-NFR-001, 006`; `DV-02, 03, 05, 08` |
| `UC-04`, `UC-10`, `Sequence 3` | `MainActivity`, `HistoricalRateRepository`, `NbrbRateClient`, `HistoricalRateSource`, `HistoricalRate`, `BudgetProgress` | `Presentation & UI` → `IRateSync` → `Persistence & Cache` → `HistoricalRateSource` → `Pure Java Core` | `core-1.0.jar`, `gson-2.13.1.jar` → `exchange_rates`, `monthly_budgets`, канал `HTTPS GET <= 12 с` к `api.nbrb.by` | `SYS-FUNC-008, 009`, `SYS-NFR-005`; `DV-03, 06, 08` |
| `UC-05`, `UC-06`, `UC-07` (`F-15`) | `MainActivity`, `SettingsPanel`, `CardManager`, `ReceiptStore`, `BackupCodec`, `BackupSnapshot` | `Presentation & UI` → `IReceiptStorage`, `IDomain & IBackupCodec` → `Persistence & Cache`, `Pure Java Core` | `AndroidManifest.xml`, `file_paths.xml`, `Android SAF`, `FileProvider` → `cheq-backup-*.zip (<= 10 МБ)`, `cache/shares/*.txt (TTL 24 ч)` | `SYS-FUNC-010, 011, 012, 015`, `SYS-NFR-003`; `DV-05, 06, 12` |

## Последствия

* Хорошо, потому что все 3 статические диаграммы (4 PNG-рендера) полностью согласованы с 4 динамическими моделями ЛР № 5, используют строгую нотацию UML 2.5 и трассируются 1-в-1 к реальным классам и ресурсам сборки Cheq 1.0.
* Хорошо, потому что на ветке `lab6-f14-f15-f16-ui-regression` (коммит `b6bb110`) завершена доработка управления шаблонами в `MainActivity` (`manageTemplates()`) и добавлен UI-тест `BackupAndTemplateUiTest`, подтверждающий сквозную работу `F-15.3` и `F-16.2`.
* Плохо, потому что 2 устаревших Robolectric-теста (`FrostedSurfaceTest.renderUnsavedReceiptPromptDuringEditorStartup`, `NativeFlowTest.replacementPromptSurvivesRotationWithoutDestroyingExistingDraft`) по-прежнему ожидают прежний диалог замены черновика до перехода `EditorActivity` на `RecognitionQueue` и требуют отдельного обновления тестового сценария в следующей итерации.

## Подтверждение

1. Наличие 3 статических моделей (`uml/models/05-class.puml`, `06-component.puml`, `07-deployment.puml`), 5 визуально проверенных PNG-рендеров (`uml/diagrams/05-class-1-core.png`, `05-class-2-app.png`, `06-component.png`, `07-deployment-1-topology.png`, `07-deployment-2-artifacts.png`) и 3 PDF-версий (`05-class.pdf`, `06-component.pdf`, `07-deployment.pdf`).
2. Актуализация `sdd/sdd-cheq.md` до версии `0.5` (раздел `3.6`, матрица трассируемости, реестр ADR и приложения) и создание `adr/0010-uml-static-structure-modeling-and-traceability.md`.
3. Прогон сборки и тестов в локальной ветке `lab6-f14-f15-f16-ui-regression` (`b6bb110`): `:core:test` (19 наборов, 149 тестов — PASS), `:app:testDebugUnitTest --tests com.waveberry.cheq.ui.BackupAndTemplateUiTest` (2 UI-теста — PASS), `:app:lintDebug` (PASS), `:app:assembleDebug` (`app-debug.apk`, `31.66 MB`) и `:app:assembleRelease` (`app-release-unsigned.apk`, R8 `arm64-v8a`, `25.47 MB`) — `BUILD SUCCESSFUL`.

## Плюсы и минусы вариантов

### Текстовые модели PlantUML (`05..07*.puml`) + SDD v0.5 + ADR-0010
* Хорошо, потому что единый текстовый формат с ЛР № 5, полный контроль над UML 2.5 (порты, ball-and-socket, `«manifest»`, 6 видов связей классов) и воспроизводимый рендеринг из CLI.
* Плохо, потому что сложные графы (диаграмма классов и развёртывания) требуют ручной подстройки раскладки (`[hidden]`, `together`) для исключения наложений.

### Автогенерация диаграммы классов из байткода / исходников
* Хорошо, потому что автоматически обновляет список методов.
* Плохо, потому что перегружает диаграмму техническими деталями, не строит диаграммы компонентов с портами и развёртывания с `«manifest»`.

## Дополнительная информация

* **Связанные артефакты UML:** [Исходники PlantUML (ЛР № 6)](../uml/models/), [Диаграммы PNG (ЛР № 6)](../uml/diagrams/).
* **Затронутые представления SDD:** [SDD Cheq v0.5](../sdd/sdd-cheq.md) (`DV-02`, `DV-03`, `DV-04`, `DV-12`, раздел `3.6`).
* **Связанные ADR:** `ADR-0001`, `ADR-0002`, `ADR-0004`, `ADR-0007`, `ADR-0008`, `ADR-0009`.
