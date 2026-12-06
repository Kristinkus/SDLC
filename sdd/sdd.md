# Описание дизайна программного обеспечения

Для desktop-приложения «Рецептус»

Версия 0.5

Подготовила: Усевич Кристина Дмитриевна

БГУИР, группа 450502

06.12.2026

## Оглавление

* [1. Введение](#1-introduction)
* [2. Обзор дизайна](#2-design-overview)
* [3. Проектные представления](#3-design-views)
* [4. Решения](#4-decisions)
* [5. Приложения](#5-appendixes)

## История изменений

| Name | Date | Reason For Changes | Version |
|------|------|--------------------|---------|
| Усевич К.Д. | 06.11.2026 | Первая версия SDD по согласованному SRS 0.1 | 0.1 |
| Усевич К.Д. | 06.11.2026 | Первый раунд с заказчиком: стандартные компоненты Swing и готовая библиотека JSON вместо собственных, стартовый набор 15 рецептов, свои рецепты выше поиска (журнал CH-01…CH-11 в `docs/plans/priorities.md`) | 0.2 |
| Усевич К.Д. | 06.11.2026 | Второй раунд с заказчиком: добавлен VIEW-009 для REQ-FUNC-012; свои категории перенесены в версию продукта 0.2; в команду добавлен junior (CH-12…CH-15) | 0.3 |
| Усевич К.Д. | 23.11.2026 | Lab5: UML-модель динамического поведения — use case, activity, state, sequence; VIEW-010…VIEW-013; ADR-0003 | 0.4 |
| Усевич К.Д. | 06.12.2026 | Lab6: UML-модель статической структуры — диаграммы классов, компонентов и развёртывания; VIEW-014…VIEW-016; ADR-0004; уточнены VIEW-002, VIEW-003, VIEW-008 (имена классов UI, интерфейс `StorageService`, класс `RecipeCatalog`) | 0.5 |

---

## 1. Введение {#1-introduction}

### 1.1 Назначение документа {#11-document-purpose}

Настоящий SDD описывает, **как** будет устроена desktop-версия «Рецептус» 0.1: слои, модули, хранение данных и ключевые алгоритмы. Документ опирается на согласованный SRS (`srs/srs.md`) и адресован разработчику, архитектору и заказчику при согласовании плана работ.

Связанные документы: SRS 0.1, ADR в `docs/decisions/`, план итераций в `docs/plans/`.

### 1.2 Область применения {#12-subject-scope}

Проектируется локальное приложение «Рецептус» 0.1 для одного холодильника и одного пользователя на Windows: учёт продуктов, контроль сроков, подбор рецептов из стартового набора и рецептов пользователя, список недостающих ингредиентов, поиск, сохранение в локальных файлах. Свои категории проектируются заранее (модель данных их допускает), но реализуются в версии 0.2.

Вне границ дизайна: сеть, СУБД, авторизация, магазин, ИИ, несколько холодильников, уведомления ОС.

### 1.3 Определения, акронимы и сокращения {#13-definitions-acronyms-and-abbreviations}

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record — запись архитектурного решения |
| MVC | Model–View–Controller — разделение данных, отображения и управления |
| SDD | Software Design Description — описание дизайна ПО |
| SRS | Software Requirements Specification — спецификация требований |
| Swing | Библиотека GUI стандартной поставки Java |

### 1.4 Ссылки {#14-references}

| Документ | Владелец | Версия / дата | Где находится | Тип |
|----------|----------|---------------|---------------|-----|
| SRS «Рецептус» | Усевич К.Д. | 0.1 / 25.10.2026 | `srs/srs.md` | Нормативная |
| Шаблон SDD | Кафедра ЭВМ, БГУИР | шаблон курса | `sdd/sdd-template.md` | Нормативная для структуры |
| IEEE 1016 | IEEE | — | стандарт кафедры | Справочная |
| ADR-0001 | Усевич К.Д. | 06.11.2026 | `docs/decisions/0001-local-files-without-db.md` | Нормативная |
| ADR-0002 | Усевич К.Д. | 06.11.2026 | `docs/decisions/0002-swing-layered-architecture.md` | Нормативная |
| ADR-0003 | Усевич К.Д. | 23.11.2026 | `docs/decisions/0003-uml-dynamic-behavior.md` | Нормативная |
| ADR-0004 | Усевич К.Д. | 06.12.2026 | `docs/decisions/0004-uml-static-structure.md` | Нормативная |
| Диаграммы экранов | Усевич К.Д. | 25.10.2026 | `приложения/*.png`, `*.sysml` | Справочная |

### 1.5 Обзор документа {#15-document-overview}

Раздел 2 фиксирует стейкхолдеров и выбранные точки зрения. Раздел 3 содержит проектные представления с идентификаторами. Раздел 4 ссылается на ADR. Раздел 5 — вспомогательные материалы и трассировка к SRS.

---

## 2. Обзор дизайна {#2-design-overview}

### 2.1 Задачи стейкхолдеров {#21-stakeholder-concerns}

| Стейкхолдер | Задачи | Как адресуется в SDD |
|-------------|--------|----------------------|
| Заказчик (Ройко А.А.) | Понятные сроки, приоритеты, границы 0.1 | План итераций, приоритеты функций, ADR о границах |
| Пользователь | Простой экран, быстрый подбор рецептов | Представления Interface / Interaction |
| Разработчик | Ясная структура модулей и данных | Composition, Logical, Information |
| Проверяющий | Трассировка к REQ-* | Ссылки на SRS в каждом View |

### 2.2 Выбранные точки зрения {#22-selected-viewpoints}

Для версии 0.1 используются: **Context**, **Composition**, **Logical**, **Information**, **Interface**, **Interaction**, **Algorithm**, **Deployment**. Точки зрения Physical (серверная инфраструктура), Concurrency (многопоточный сервер) и Patterns сверх MVC не разворачиваются — приложение однопользовательское и локальное.

#### 2.2.1 Контекст {#221-context}

Система — «чёрный ящик» на ПК пользователя. Единственный актор — домашний пользователь. Внешних систем нет.

#### 2.2.2 Композиция {#222-composition}

Три слоя: UI (Swing), Domain (учёт и подбор), Persistence (файлы JSON/CSV в каталоге пользователя). Компонентный состав и интерфейсы между слоями показаны на диаграмме компонентов (VIEW-015).

#### 2.2.3 Логическое представление {#223-logical}

Сущности: `Product`, `Category`, `Recipe`, `Ingredient`, перечисление `Unit`; сервисы `FridgeService`, `RecipeCatalog`, `RecipeMatcher`; интерфейс хранения `StorageService`. Полная статическая модель — диаграмма классов (VIEW-014).

#### 2.2.7 Информация {#227-information}

Данные хранятся в локальных файлах без СУБД (см. ADR-0001).

#### 2.2.8 Интерфейс {#228-interface}

Главный экран и форма продукта по REQ-INT-001 / REQ-INT-002.

#### 2.2.9 Взаимодействие {#229-interaction}

Сценарии: добавить продукт → пересчёт сводки и рецептов; поиск; добавить свой рецепт. Поведение детализировано UML-диаграммами lab5 (VIEW-010…VIEW-013): прецеденты релизов 0.1/0.2, activity и sequence сценария «Добавить продукт», state жизненного цикла продукта.

#### 2.2.10 Алгоритм {#2210-algorithm}

Алгоритм совпадения рецепта и ранжирования по скоропортящимся (REQ-FUNC-006).

#### 2.2.14 Развёртывание {#2214-deployment}

Один узел: ПК пользователя с JRE 17+, jar/Maven-сборка. Узлы, среды выполнения и артефакты показаны на диаграмме развёртывания (VIEW-016).

---

## 3. Проектные представления {#3-design-views}

### VIEW-001 — Контекст системы

* **ID**: VIEW-001-context
* **Title**: Контекст «Рецептус» 0.1
* **Viewpoint**: Context
* **Representation**: Desktop-приложение на ПК пользователя. Актор — домашний пользователь (клавиатура/мышь). Нет внешних API, СУБД и сетевых сервисов.
* **More Information**: SRS REQ-INT-003, REQ-INT-004; ADR-0001.

```text
[Домашний пользователь] --UI--> [Рецептус 0.1] --файлы--> [Каталог пользователя]
```

### VIEW-002 — Композиция слоёв

* **ID**: VIEW-002-composition
* **Title**: Слои приложения
* **Viewpoint**: Composition
* **Representation**:
  * `ui` — `MainWindow`, `ProductForm`, таблицы и кнопки Swing (имена совпадают с диаграммами lab5 и lab6);
  * `domain` — модели и сервисы учёта/подбора, интерфейс `StorageService`;
  * `persistence` — `JsonStorageService`: чтение/запись файлов продуктов, категорий, рецептов.
  Зависимости направлены `ui → domain ← persistence`: интерфейс `StorageService` объявлен в `domain`, реализация лежит в `persistence`.
* **More Information**: ADR-0002; ADR-0004; SRS разделы 3.1–3.2; компонентный вид — VIEW-015.

### VIEW-003 — Логическая модель

* **ID**: VIEW-003-logical
* **Title**: Основные типы
* **Viewpoint**: Logical
* **Representation**:
  * `Product` — name, category, expiryDate, optional weight+unit;
  * `Category` — id, name (пользовательские);
  * `Recipe` — name, list of Ingredient (name, amount?, unit?);
  * `Unit` — перечисление единиц: шт, г, кг, мл, л;
  * `FridgeService` — CRUD продуктов, сводка, срочные (≤ 3 дней), проверка ввода (`ValidationResult`);
  * `RecipeCatalog` — каталог рецептов: стартовый набор и свои рецепты (REQ-FUNC-011);
  * `RecipeMatcher` — фильтр и ранжирование рецептов, результат — `RecipeMatch` (рецепт, недостающие ингредиенты, число срочных продуктов);
  * `StorageService` — интерфейс load/save; реализация `JsonStorageService`.
* **More Information**: REQ-FUNC-001…012. Диаграмма классов — VIEW-014 (`приложения/uml/class.pdf`).

### VIEW-004 — Модель данных в файлах

* **ID**: VIEW-004-information
* **Title**: Локальное хранилище
* **Viewpoint**: Information
* **Representation**: Каталог данных пользователя содержит файлы списка продуктов, категорий и рецептов (стартовый набор + пользовательские). Формат — текстовые структурированные файлы (JSON). СУБД не используется.
* **More Information**: REQ-FUNC-007, REQ-INT-003; ADR-0001.

### VIEW-005 — Пользовательский интерфейс

* **ID**: VIEW-005-interface
* **Title**: Главный экран и форма продукта
* **Viewpoint**: Interface
* **Representation**: Состав блоков совпадает с `приложения/home-page.sysml` / `product-form.sysml` и PNG. Пустые состояния: «В холодильнике пока пусто», «нет срочных списаний», «недостаточно продуктов для рецептов».
* **More Information**: REQ-INT-001, REQ-INT-002, REQ-FUNC-003, REQ-FUNC-005, REQ-FUNC-006.

### VIEW-006 — Сценарий добавления продукта

* **ID**: VIEW-006-interaction-add
* **Title**: Добавление продукта и пересчёт
* **Viewpoint**: Interaction
* **Representation**:
  1. Пользователь нажимает «Добавить продукт».
  2. Открывается форма; ввод и валидация (REQ-FUNC-008).
  3. При «Сохранить» `FridgeService` добавляет продукт.
  4. `StorageService` сохраняет файлы.
  5. UI обновляет список, сводку, срочные и подбор рецептов.
* **More Information**: REQ-FUNC-002, REQ-PERF-001. UML-детализация — VIEW-011 (activity) и VIEW-013 (sequence), дата моделей 23.11.2026.

### VIEW-010 — Диаграмма вариантов использования

* **ID**: VIEW-010-usecase
* **Title**: Прецеденты «Рецептус» 0.1 и 0.2
* **Viewpoint**: Interaction
* **Created**: 23.11.2026
* **Representation**: Диаграмма `приложения/uml/use-case.pdf` (копия в `приложения/pdf/Use-case.pdf`). Актёр — домашний пользователь. Прецеденты UC-01…UC-10 — релиз 0.1; UC-11 «Добавить свои категории» — релиз 0.2. Связи: `<<include>>` UC-02/UC-03 → UC-09 «Проверить ввод»; `<<extend>>` UC-10 → UC-06 «Подобрать рецепты». Описания актёра и потоков — `docs/use-case-descriptions.md`.
* **More Information**: SRS 2.2, 2.6; глоссарий `docs/glossary.md`; доп. спецификации `docs/supplementary-specifications.md`.

### VIEW-011 — Диаграмма активности «Добавить продукт»

* **ID**: VIEW-011-activity-add
* **Title**: Поток добавления продукта
* **Viewpoint**: Interaction
* **Created**: 23.11.2026
* **Representation**: Диаграмма `приложения/uml/activity.pdf` (копия в `приложения/pdf/Activity.pdf`). Старт → открыть форму → ввод полей → ромб «Поля заполнены верно?» → ветка «Нет»: показать ошибку → конец; ветка «Да»: добавить в холодильник → обновить список/сводку/рецепты → сохранить в файл → главный экран (петля к новой форме).
* **More Information**: UC-02, REQ-FUNC-002, REQ-FUNC-008, REQ-FUNC-007.

### VIEW-012 — Диаграмма состояний продукта

* **ID**: VIEW-012-state-product
* **Title**: Жизненный цикл продукта
* **Viewpoint**: Interaction
* **Created**: 23.11.2026
* **Representation**: Диаграмма `приложения/uml/state.pdf` (копия в `приложения/pdf/Диаграмма состояний.pdf`). Состояния: Вводится → В холодильнике → Срочный (срок ≤ 3 дней) → Просрочен → Удалён. Переходы: сохранить / отменить; наступление порога срочности; истечение срока; удалить с подтверждением.
* **More Information**: REQ-FUNC-002, REQ-FUNC-004, REQ-FUNC-005.

### VIEW-013 — Диаграмма последовательности «Добавить продукт»

* **ID**: VIEW-013-sequence-add
* **Title**: Обмен сообщениями при добавлении продукта
* **Viewpoint**: Interaction
* **Created**: 23.11.2026
* **Representation**: Диаграмма `приложения/uml/sequence.pdf` (копия в `приложения/pdf/Диаграмма последовательности.pdf`). Участники: Домашний пользователь, `«swing» :MainWindow`, `«swing» :ProductForm`, `:FridgeService`, `:StorageService`. Общая часть: открыть форму → ввод → `addProduct(...)`. Рамка `alt`: `[поля верны]` — `save` / `ok` / успех / обновление экрана; `[поля неверны]` — ошибка / показать ошибку поля.
* **More Information**: VIEW-006, ADR-0002, ADR-0003.

### VIEW-014 — Диаграмма классов

* **ID**: VIEW-014-class
* **Title**: Статическая структура классов «Рецептус» 0.1
* **Viewpoint**: Logical
* **Created**: 06.12.2026
* **Representation**: Диаграмма `приложения/uml/class.pdf` (PDF: `приложения/pdf/Диаграмма классов.pdf`). Классы размещены по слоям ADR-0002: слева интерфейс и хранение (`ProductForm`, `JsonStorageService`), в центре сервисы предметной логики (`FridgeService`, `RecipeMatcher`, `RecipeCatalog`) и интерфейс `StorageService`, справа результаты и сущности (`RecipeMatch`, `ValidationResult`, `Product`, `Recipe`, `Ingredient`, `Category`, перечисление `Unit`). Главное окно `MainWindow` содержит только операции показа экранов и на диаграмме классов не отображается. Связи: направленные ассоциации (`ProductForm → FridgeService`, `FridgeService → StorageService`, `RecipeMatch → Recipe`, `Product → Unit`, `Product → Category`, `Ingredient → Unit`); агрегация `FridgeService ◇— Product`, `RecipeCatalog ◇— Recipe`, `RecipeMatch ◇— Ingredient`; композиция `Recipe ◆— Ingredient`; зависимости (пунктир) `RecipeMatcher ⇢ RecipeMatch`, `RecipeMatcher ⇢ Product`, `FridgeService ⇢ ValidationResult`; реализация `JsonStorageService ⇢▷ StorageService`; `RecipeCatalog` использует `StorageService` для сохранения своих рецептов. Атрибуты и операции подписаны с типами и видимостью (`-` / `+`); необязательные вес и единица помечены `[0..1]`. Стереотипы и кратности связей (`«create»`, `«use»`, `0..*`, `1..*`) объяснены в ADR-0004.
* **More Information**: REQ-FUNC-001…012, REQ-MAINT-001, REQ-REUSE-001; ADR-0002, ADR-0004; глоссарий `docs/glossary.md`. Операции прослеживаются к прецедентам: UC-01 `getProducts`, UC-02 `addProduct`, UC-03 `updateProduct`, UC-04 `deleteProduct`, UC-05 `nearestExpiry`/`getUrgent`, UC-06 `match`, UC-07 `addCustom`, UC-08 `search`, UC-09 `ValidationResult`, UC-10 `almostMatch`. Класс формы рецепта (по образцу `ProductForm`) добавляется в спринте 5 вместе с REQ-FUNC-011.

### VIEW-015 — Диаграмма компонентов

* **ID**: VIEW-015-component
* **Title**: Компоненты и интерфейсы «Рецептус» 0.1
* **Viewpoint**: Composition
* **Created**: 06.12.2026
* **Representation**: Диаграмма `приложения/uml/component.pdf` (PDF: `приложения/pdf/Диаграмма компонентов.pdf`). Система «Рецептус» состоит из компонентов: интерфейс пользователя (`MainWindow`, `ProductForm`), предметная логика (`FridgeService`, `RecipeMatcher`, `RecipeCatalog`), `Persistence` (`JsonStorageService`) и журнал сбоев записи (`ErrorLog`); внешние компоненты — `JRE 17+` (`javax.swing`) и JSON-библиотека. Связи показаны шариком и розеткой (на рисунке без подписей); в модели это интерфейсы: предметная логика предоставляет `IFridgeService` и `IRecipeMatcher` (требует интерфейс пользователя); `Persistence` предоставляет `StorageService` (требует предметная логика); журнал предоставляет `ILog` (требует `Persistence`); JSON-библиотека предоставляет `JsonApi` (требует `Persistence`); JRE предоставляет Swing API (требует интерфейс пользователя). Узел «file system» содержит артефакты `products.json`, `categories.json`, `recipes.json`, `app.log`; `Persistence` обращается к файлам данных зависимостью.
* **More Information**: REQ-INT-003, REQ-OBS-001, REQ-MAINT-001, REQ-REUSE-001, REQ-INST-001; ADR-0002, ADR-0004. Компонент `Domain` не зависит от `ui` и от формата файлов, поэтому подбор рецептов проверяется без окон (REQ-POC-001).

### VIEW-016 — Диаграмма развёртывания

* **ID**: VIEW-016-deployment
* **Title**: Узлы и артефакты «Рецептус» 0.1
* **Viewpoint**: Deployment
* **Created**: 06.12.2026
* **Representation**: Диаграмма `приложения/uml/deployment.pdf` (PDF: `приложения/pdf/Диаграмма развёртывания.pdf`). Узел `«device» ПК пользователя` (`User's PC`, Windows 10/11 x64, ОЗУ 8 ГБ) содержит среду выполнения `«execution environment» JRE 17+` с артефактом `receptus.jar` (классы `ui`, `domain`, `persistence`, встроенная JSON-библиотека, стартовый набор рецептов) и файловую систему с каталогом `%USERPROFILE%\.receptus\` (`products.json`, `categories.json`, `recipes.json`, `app.log`). К ПК подключены устройства `Монитор` и `Клавиатура и мышь`. Узел `«device» Рабочее место разработчика` (`Developer's workplace`) со средой `Maven 3 + JDK 17+` создаёт `receptus.jar` и передаёт его на ПК копированием (`«deploy»`). Сетевых узлов, сервера и СУБД нет.
* **More Information**: SRS 3.5, REQ-INT-004, REQ-SEC-001, REQ-SEC-002, REQ-DIST-001, REQ-PORT-001, REQ-BUILD-001; ADR-0001, ADR-0004. Расширяет VIEW-008.

### VIEW-007 — Алгоритм подбора рецептов

* **ID**: VIEW-007-recipe-match
* **Title**: Совпадение и приоритет waste
* **Viewpoint**: Algorithm
* **Representation** (псевдокод):
  1. Для каждого рецепта проверить каждый ингредиент: есть продукт с тем же именем (без регистра); если у продукта указан вес — хватает с учётом г/кг и мл/л; если вес не указан — запас считается достаточным.
  2. Оставить только полностью обеспеченные рецепты.
  3. Отсортировать по числу используемых скоропортящихся продуктов (срок ≤ 3 дней) по убыванию.
  4. Если список пуст — показать «недостаточно продуктов для рецептов».
* **More Information**: REQ-FUNC-006; оценка трудоёмкости — см. `docs/plans/priorities.md`.

### VIEW-009 — Список недостающих ингредиентов

* **ID**: VIEW-009-missing-ingredients
* **Title**: Рецепты, которым не хватает одного-двух продуктов
* **Viewpoint**: Algorithm
* **Representation** (псевдокод):
  1. Для каждого рецепта `RecipeMatcher` считает ингредиенты, которых нет в холодильнике или не хватает по количеству.
  2. Если недостающих 1 или 2 — рецепт попадает в список почти подходящих вместе с перечнем недостающего (название, количество, единица).
  3. Рецепты с тремя и более недостающими ингредиентами не показываются.
  4. Если список пуст — показать «нет рецептов, которым не хватает одного-двух продуктов».
  5. Заказ и оплата не выполняются: блок только отображает список.
* **More Information**: REQ-FUNC-012; добавлено во втором раунде с заказчиком (CH-12). Расчёт переиспользует сопоставление из VIEW-007, поэтому вынесен в тот же компонент. Расчёт делает автор, блок интерфейса и проверку экранов — junior (`docs/plans/iteration-plan-v3.md`).

### VIEW-008 — Развёртывание

* **ID**: VIEW-008-deployment
* **Title**: Узел выполнения
* **Viewpoint**: Deployment
* **Representation**: Один ПК Windows + JRE 17. Сборка Maven. Установка — запуск jar/скрипта без сервера. Диаграмма — VIEW-016.
* **More Information**: SRS 3.5; ADR-0002; ADR-0004.

---

## 4. Решения {#4-decisions}

Значимые решения вынесены в ADR:

| ID | Title | Файл |
|----|-------|------|
| ADR-0001 | Локальные файлы без СУБД | `docs/decisions/0001-local-files-without-db.md` |
| ADR-0002 | Java + Swing, слоистая архитектура | `docs/decisions/0002-swing-layered-architecture.md` |
| ADR-0003 | UML-модель динамического поведения | `docs/decisions/0003-uml-dynamic-behavior.md` |
| ADR-0004 | UML-модель статической структуры | `docs/decisions/0004-uml-static-structure.md` |

Краткие записи:

* **001-local-files**: выбран вариант файлов в каталоге пользователя, потому что SRS запрещает СУБД и сеть для 0.1.
* **002-swing-layers**: выбран Swing и три слоя UI/Domain/Persistence, потому что стек темы — Java desktop, команда учебная, нужна сопровождаемость без оверинжиниринга.
* **003-uml-dynamic**: для lab5 выбраны use case на 0.1+0.2 и детализация сценария «Добавить продукт» (activity/sequence) плюс state продукта; связи диаграмм и слоёв описаны в ADR-0003 (23.11.2026).
* **004-uml-static**: для lab6 выбраны диаграммы классов, компонентов и развёртывания поверх трёх слоёв ADR-0002; зависимости `ui → domain ← persistence` обеспечены интерфейсом `StorageService` в `domain`; механизмы построения и виды связей описаны в ADR-0004 (06.12.2026).

---

## 5. Приложения {#5-appendixes}

### A. Трассировка View → SRS

| View | Требования |
|------|------------|
| VIEW-001 | REQ-INT-003, REQ-INT-004 |
| VIEW-002 | REQ-FUNC-*, REQ-INT-* |
| VIEW-003 | REQ-FUNC-001…011 |
| VIEW-004 | REQ-FUNC-007, REQ-INT-003 |
| VIEW-005 | REQ-INT-001, REQ-INT-002 |
| VIEW-006 | REQ-FUNC-002, REQ-FUNC-008, REQ-PERF-001 |
| VIEW-007 | REQ-FUNC-006 |
| VIEW-009 | REQ-FUNC-012 |
| VIEW-008 | ограничения продукта SRS 2.3 |
| VIEW-010 | REQ-FUNC-001…012 (прецеденты 0.1/0.2) |
| VIEW-011 | REQ-FUNC-002, REQ-FUNC-008, REQ-FUNC-007 |
| VIEW-012 | REQ-FUNC-002, REQ-FUNC-004, REQ-FUNC-005 |
| VIEW-013 | REQ-FUNC-002, REQ-FUNC-008, REQ-FUNC-007 |
| VIEW-014 | REQ-FUNC-001…012, REQ-MAINT-001, REQ-REUSE-001 |
| VIEW-015 | REQ-INT-003, REQ-OBS-001, REQ-MAINT-001, REQ-INST-001 |
| VIEW-016 | REQ-INT-004, REQ-SEC-001, REQ-SEC-002, REQ-DIST-001, REQ-PORT-001, REQ-BUILD-001 |

### B. Приоритеты и план

См. `docs/plans/priorities.md`, `docs/plans/iteration-plan-v1.md` (разработанный), `docs/plans/iteration-plan-v2.md` (изменённый), `docs/plans/iteration-plan-v3.md` (согласованный).
