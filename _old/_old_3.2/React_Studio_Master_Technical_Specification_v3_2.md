---
title: "REACT STUDIO 3.2 — MASTER TECHNICAL SPECIFICATION"
author: "React Studio Product & Engineering"
date: "17 декабря 2026 года"
---

# Паспорт документа

| Поле | Значение |
|---|---|
| Назначение | Зафиксировать продукт, архитектуру, функциональные и нефункциональные требования, модульные границы, внешние интеграции, стандарты качества, критерии приёмки и порядок реализации React Studio; настоящая редакция Master TS имеет номер 3.2. |
| Базовый документ | React Studio Master Technical Specification v3.0 (полная консолидированная редакция); дополнительный архитектурный доклад `add_report.md`, переданный пользователем и интегрированный в настоящую редакцию; исходный Master Technical Specification v2.0 как историческая база. |
| Дополнительная база | Переданный пользователем консолидированный аудит модернизации React Studio и решения, согласованные в предыдущем обсуждении. |
| Изменение фундамента | Самостоятельная сборка Code-OSS вместо собственной IDE-оболочки Electron + React вокруг Monaco. |
| Продуктовая идентичность | React Studio — самостоятельный продукт, не являющийся переупаковкой установленного Visual Studio Code. |
| Основной источник истины | Реальные файлы пользовательского проекта: исходники, конфигурации, зависимости и assets. |
| Приоритет | Безопасность, сохранность пользовательского кода, воспроизводимость и корректность проекта выше удобства визуального редактирования. |
| Совместимость | Заявляется по проверенным версиям, адаптерам и отдельным capabilities, а не по одному факту обнаружения технологии. |
| Нормативные термины | MUST — обязательно; MUST NOT — запрещено; SHOULD — рекомендуется; SHOULD NOT — не рекомендуется; MAY — допустимая опция. |

## Статус и правила применения документа

**Состав исходных материалов:** Master Technical Specification v3.0, полный дополнительный доклад `add_report.md`, исходный Master Technical Specification v2.0 и официальные технические источники, перечисленные в Приложении T. Отдельная UI/UX-спецификация v2.0 не использовалась как источник требований.

1. Настоящий документ является полной консолидированной редакцией Master Technical Specification v3.2. После утверждения он заменяет v3.1 как действующую нормативную спецификацию и включает требования v3.0/v3.1 с расширениями и уточнениями настоящей редакции.
2. Все продуктовые и архитектурные требования v3.0 и v3.1 сохраняются, если они явно не уточнены, расширены или заменены v3.2. Новые главы 83–119 являются нормативной частью документа, а не необязательным отчётом.
3. Требования дополнительного доклада интегрированы по тематическим разделам. Требования к документации и встроенной справке добавлены в v3.2. Приоритет имеет формулировка настоящего Master TS v3.2.
4. Архивная копия исходного Master v2.0 в конце PDF имеет исторический и трассировочный статус. Она не является параллельным источником действующих требований. При расхождении между архивом и основной нормативной частью действует v3.2.
5. Отдельная будущая UI/UX Design Specification является сопутствующим проектным документом. Master TS v3.2 содержит обязательные UI/UX архитектурные, поведенческие, доступностные, документационные и тестовые требования; companion document будет детализировать конкретные экраны, макеты и состояния и не может отменять Master TS.
6. Версии Code-OSS, Node.js, Electron, React, TypeScript, фреймворков, браузеров, DevTools Protocol, сборщиков, SDK, package managers, remote agents и сторонних библиотек фиксируются в release manifest конкретной сборки. Этот документ задаёт правила выбора и проверки, но не замораживает быстро меняющиеся версии.
7. Любое отступление от архитектурного решения MUST оформляться Architecture Decision Record (ADR), проходить review и сопровождаться изменением трассировки требований и Acceptance ID Registry.
8. При интеграции функций v3.2 запрещено создавать параллельные системы, дублирующие Code-OSS Workbench, Module Manager, Adapter Registry, Build Orchestrator, Permission Broker, Document Session, Recovery или Design System.

## Структура документа

- Часть I. Видение продукта и границы — разделы 1–5
- Часть II. Проекты и визуальная React-разработка — разделы 6–20
- Часть III. Архитектура платформы — разделы 21–29
- Часть IV. Инженерные стандарты — разделы 30–40
- Часть V. Протокол реализации и работа с LLM — разделы 41–46
- Часть VI. Приёмка, риски и план — разделы 47–51
- Часть VII. Консолидированные платформенные дополнения — разделы 52–66
- Часть VIII. Theme Manager и визуальное производство — разделы 67–68
- Часть IX. Архитектурная модернизация v3.0 — разделы 69–82
- Часть X. Дополнительные платформенные подсистемы v3.1 — разделы 83–91
- Часть XI. UI/UX Architecture, Design System и UX Engineering — разделы 92–105
- Часть XII. Интеграция, приёмка, дорожная карта и управление v3.1 — разделы 106–113
- Часть XIII. Product Documentation & In-Application Help — разделы 114–119
- Приложения A–F. Исходные контракты, глоссарий и технические источники
- Приложения G–J. Трассировка v2.0, versioned contracts, сквозная приёмка и актуализация источников
- Приложения K–R. Собственная оболочка продукта, Custom Code, IDE operations, Visual Production, AI, project matrix, workflows and source validation
- Приложение S. Матрицы соответствия и контроль полноты исходных материалов
- Приложение T. Официальные технические источники для дополнений v3.1
- Приложение U. Реестр изменений v3.0 → v3.1 и правила принятия требований
- Приложение V. Реестр изменений v3.1 → v3.2: документация и встроенная справка
- Историческое приложение Z в итоговом PDF. Полная неизменённая копия Master Technical Specification v2.0

---

# ЧАСТЬ I. ВИДЕНИЕ ПРОДУКТА И ГРАНИЦЫ

## 1. Назначение и позиционирование

React Studio — desktop-first Universal Modular React Development Environment: профессиональная IDE для создания, открытия, исследования, редактирования, визуального проектирования, запуска, тестирования, сборки, упаковки и сопровождения React-проектов и приложений, в которых React является основным или одним из основных UI-слоёв.

React Studio объединяет пять возможностей:

1. Профессиональную IDE с полноценной работой с кодом, проектами, терминалом, поиском, задачами, Git, тестированием и отладкой.
2. Визуальную разработку реальных React-компонентов через Canvas, Component Model, Inspector, Component Tree и безопасное редактирование исходного кода.
3. Универсальную модель проектов, в которой Project Type, Framework, Build Tool, Runtime, Target Platform и Package Manager являются независимыми измерениями.
4. Подключаемую платформу модулей и адаптеров для фреймворков, сборщиков, preview, runtime, тестирования, отладки, упаковки и экспорта.
5. Управляемую AI-платформу, которая исследует проект, строит планы, формирует patch sets, проверяет изменения и применяет их только через разрешения и безопасный source-editing workflow.

### 1.1. Продуктовая формула

**Code-OSS Foundation + React Studio Core + Visual React Development + Feature Modules + Adapter Ecosystem + AI Agent Platform.**

Code-OSS предоставляет профессиональный IDE-фундамент. React Studio владеет своей проектной моделью, визуальной React-системой, Source Intelligence, Safe Editing, модульными контрактами, Capability Engine, безопасностью и интеграцией внешних инструментов.

### 1.2. Цели продукта

- Сократить время создания интерфейсов без перехода в no-code-модель.
- Работать с обычными React/TypeScript-проектами и не требовать проприетарного формата как единственного источника истины.
- Обеспечить бесшовную работу между кодом, Canvas, Inspector, диаграммой и preview.
- Поддерживать переиспользование: одна Component Definition и множество Component Instances.
- Позволить открывать один ресурс в нескольких редакторских представлениях и безопасно редактировать точные AST-фрагменты.
- Подключать технологии через заменяемые адаптеры, не изменяя ядро при каждом новом фреймворке или сборщике.
- Предоставить полноценную ежедневную IDE даже при отключённых визуальных модулях.
- Не привязывать пользовательский проект к обязательному React Studio runtime.
- Обеспечить Windows, macOS и Linux на уровне desktop-продукта с проверяемыми platform-specific ограничениями.

### 1.3. Не является целью

- React Studio не является no-code-конструктором, Figma-клоном или генератором статического HTML.
- React Studio не должна пытаться визуально редактировать любую произвольную конструкцию React.
- React Studio не должна переписывать весь JSX/TSX при каждом изменении Props или CSS.
- React Studio не заменяет React, Node.js, TypeScript, Vite, Webpack, Metro, Electron, Tauri, SDK или package managers.
- React Studio не обязана предоставлять одинаковый визуальный Canvas для DOM- и Native-проектов.
- React Studio не запускает проектный код в привилегированном контексте IDE.
- React Studio не обещает совместимость со всеми сторонними VS Code extensions без тестирования.
- React Studio не зависит от Microsoft Visual Studio Marketplace и не использует его сервисы вопреки условиям их использования [R1].

### 1.4. Главный продуктовый результат

Пользователь должен иметь возможность открыть существующий React-проект, получить профессиональную кодовую среду, понять его технологический состав, подключить подходящие adapters, запустить проект и затем использовать визуальные функции там, где источник и runtime можно надёжно сопоставить.

Если визуальная модель не может безопасно представить часть кода, кодовая работа продолжает функционировать. Неизвестная конструкция не должна исчезать, упрощаться или переписываться автоматически.

## 2. Продуктовые принципы и архитектурные инварианты

Следующие принципы обязательны и имеют приоритет над удобством реализации отдельных функций.

| ID | Инвариант | Обязательное следствие |
|---|---|---|
| PI-01 | Source Code Is the Source of Truth | Обычные файлы проекта являются главным источником истины; React Studio metadata — вспомогательные и восстанавливаемые данные. |
| PI-02 | Code-OSS Is the IDE Foundation | Не создаётся вторая IDE-оболочка поверх Monaco. |
| PI-03 | Own the Product, Not the Entire Toolchain | React Studio владеет контрактами и оркестрацией, но не переписывает внешние сборщики и SDK. |
| PI-04 | Modular Monolith | Внутренние продуктовые модули не превращаются в набор микросервисов. |
| PI-05 | Core Cannot Be Removed | Фундамент IDE и минимальный Core остаются работоспособными при отключении опциональных функций. |
| PI-06 | Feature Modules Have Independent Lifecycles | Модули можно активировать, деактивировать, обновлять, восстанавливать и отключать в пределах зависимостей. |
| PI-07 | Adapters Are Replaceable | Новая технологическая интеграция не требует изменения доменного ядра. |
| PI-08 | Project Type Is Not Framework | Тип приложения не смешивается с фреймворком, bundler, runtime или package manager. |
| PI-09 | Project Recipe Is a Composition | Конкретный проект описывается проверенной комбинацией технологических измерений. |
| PI-10 | Capabilities Are Explicit | Поддержка описывается по каждой возможности отдельно. |
| PI-11 | Code-only Is Always a Safe Fallback | При отсутствии визуального адаптера исходники остаются доступны. |
| PI-12 | One Resource, One Canonical Document Session | Несколько редакторских представлений используют единую актуальную модель документа. |
| PI-13 | Source Fragments Are Not Copies | JSX-фрагмент не становится отсоединённой копией исходного кода. |
| PI-14 | Safe Editing Is Mandatory | Изменения визуальных инструментов и AI проходят проверку версии, план, diff и возможность отмены. |
| PI-15 | DOM and Native Are Separate Models | DOM Renderer и Native Renderer имеют разные модели компонентов и capabilities. |
| PI-16 | External Toolchains Remain External | Реальные сборщики, runtime, SDK и package managers остаются внешними инструментами проекта или системы. |
| PI-17 | Builds Are Supervised | Внешние команды запускаются и контролируются Process Supervisor. |
| PI-18 | No Hidden Dependency Changes | Изменения package manifests и lockfiles не происходят скрыто. |
| PI-19 | No Hidden Destructive Changes | Разрушающие операции требуют preview, подтверждения и recovery-механизма. |
| PI-20 | Module Isolation Protects Core | Сбой отдельного модуля не должен блокировать базовую IDE. |
| PI-21 | Extensions Are Not Automatically Trusted | Сторонний extension не считается безопасным только из-за наличия в registry. |
| PI-22 | AI Cannot Escalate Permissions | AI Agent не может самостоятельно увеличить свои разрешения. |
| PI-23 | Security Policy Has Priority | Проектные и пользовательские настройки не отменяют обязательные ограничения безопасности. |
| PI-24 | Code-OSS Upstream Is Maintained | Собственные патчи регулярно проверяются на совместимость с upstream. |
| PI-25 | Marketplace Independence | Продукт использует разрешённые каталоги и не зависит от закрытых сервисов Microsoft. |
| PI-26 | No Mandatory React Studio Runtime | Обычный экспортированный проект продолжает работать без установленной React Studio. |
| PI-27 | Compatibility Is Proven | Статус поддержки подтверждается fixtures, contract tests и release gates. |
| PI-28 | Performance Is Measured | Ресурсы редакторов, модулей, индексов и процессов контролируются. |
| PI-29 | Recovery Is Designed In | Несохранённые документы, workspace state и проектные транзакции имеют определённые сценарии восстановления. |
| PI-30 | Every Feature Has Acceptance Criteria | Функция не считается готовой только по факту появления панели или кнопки. |

## 3. Типы проектов и дорожная карта

React Studio использует многомерную модель проектов. Никакой плоский список не должен смешивать приложение, фреймворк, инструмент сборки и целевую платформу.

### 3.1. Целевые продуктовые типы

| Категория | Project Type | Приоритет / статус |
|---|---|---|
| Web | React Web Application / SPA | P0 |
| Web | Server-rendered React Application | P2, framework adapter dependent |
| Desktop | Electron + React | P1 |
| Desktop | Tauri + React | P2 |
| Mobile Hybrid | React + Capacitor | P2 |
| Mobile Native | Expo + React Native | P3 |
| Mobile Native | React Native CLI / Bare | P3 compatibility |
| Browser | Browser Extension | P2 |
| Components | React Component Library | P1 |
| Components | Design System | P1, library + tooling profile |
| Integration | Embedded React Widget | P3 |
| Architecture | Microfrontend | Architecture Profile |
| Workspace | Monorepo | Workspace Type, не Project Type |
| Web capability | PWA | Capability Profile, не отдельный runtime |

### 3.2. Frameworks и совместимость

Перечень framework adapters может включать React SPA, Next.js, React Router Framework Mode, TanStack Start, Astro + React и Gatsby. Gatsby рассматривается в первую очередь как Legacy / Compatibility. Create React App не рекомендуется как новый default recipe, но существующие проекты должны оставаться доступными для Code-only editing и миграционных сценариев.

### 3.3. Приоритеты

- **P0:** React + TypeScript + Vite/Rolldown; npm/pnpm/Yarn/Bun; web runtime; run/build/preview; professional code workspace.
- **P1:** Electron + React; Component Library; Storybook; PWA Profile; Multi-root/Monorepo базовая поддержка.
- **P2:** Next.js; React Router Framework; Rsbuild/Rspack; Webpack 5 compatibility; Parcel; Tauri; Capacitor; Browser Extensions.
- **P3:** Expo; React Native; TanStack Start; Astro + React; Gatsby compatibility; embedded React; microfrontends.
- **P4:** React Native Windows как отдельный native target; **P5 / последующая очередь:** React Native macOS и иные native desktop targets после отдельной проверки реализуемости и спроса.

Приоритет не является заявлением о готовности. Каждый target допускается к release только после прохождения соответствующего compatibility gate.

## 4. Пользовательские роли и основные сценарии

Основные роли:

- **React Developer:** редактирование исходников, навигация, refactoring, tasks, tests, Git и debugging.
- **Visual React Developer:** Canvas, Component Tree, Inspector, CSS, responsive preview, Source Mapping и Safe Editing.
- **Component / Design System Engineer:** создание переиспользуемых компонентов, variants, tokens, documentation, stories и package builds.
- **Desktop / Mobile Developer:** управление platform adapters, runtime, SDK, packaging и device preview.
- **Reviewer / QA:** diff, annotations, diagnostics, tests, audit и безопасная проверка изменений.
- **Extension / Adapter Developer:** создание и сопровождение модулей и расширений через типизированные API.
- **Project Maintainer:** зависимости, toolchains, compatibility, build profiles, backups, release и project health.

Ключевые сценарии:

1. Создать новый React + TypeScript + Vite проект по Project Recipe.
2. Открыть существующий проект и безопасно определить его структуру без выполнения scripts.
3. Открыть ресурс в Code Editor или через `Open With` в зарегистрированном редакторе.
4. Выбрать компонент на Canvas и перейти к его исходному AST-узлу.
5. Изменить поддерживаемый prop/style и увидеть patch до применения.
6. Запустить локальный dev server через adapter и Process Supervisor.
7. Выполнить test/debug/build и увидеть агрегированные diagnostics.
8. Открыть Multi-root workspace с несколькими приложениями и общими пакетами.
9. Отключить ненужный модуль без удаления проектных файлов.
10. Использовать AI для анализа и изменения проекта через permission-gated patch workflow.

## 5. Рабочая среда IDE и продуктовая оболочка

### 5.1. Основа

React Studio MUST использовать Code-OSS Workbench как базу основной desktop IDE. В продуктовую поставку входит собственная сборка Code-OSS, а не установленный пользователем Visual Studio Code как вложенное приложение.

Code-OSS используется для:

- основного Code Editor и Editor Groups;
- вкладок, split view и navigation history;
- Explorer, Search и Command Palette;
- стандартных Workbench panels/views и notification model;
- terminal/task infrastructure;
- базовой SCM/Git integration;
- debugger UI и DAP integration;
- settings/keybindings;
- Extension Host и extension lifecycle;
- multi-root workspace;
- Custom Editors и расширяемых UI contribution points.

React Studio MUST NOT создавать самостоятельную параллельную систему tabs, docking, command palette, terminal, Git UI и code editor там, где Code-OSS уже предоставляет подходящий механизм.

### 5.2. Собственная идентичность интерфейса

React Studio MAY иметь собственную визуальную систему и собственную композицию Application Shell. Это достигается тремя уровнями:

1. **Public Extension API:** используемые официальные points для views, commands, menus, activity containers, themes, icons, editors и других объявленных расширяемых сущностей.
2. **Custom Editors / Webviews:** специализированные React Studio поверхности — Canvas, Component Diagram, визуальный Inspector, Animation Editor, Form Builder и другие rich editors. Webviews используются по назначению, а не как замена всех стандартных панелей.
3. **Controlled Code-OSS Fork Changes:** собственные изменения shell, navigation, workbench composition, visual design tokens и поведения, если они невозможны через публичные API. Такие патчи имеют владельца, тесты и upstream merge policy.

Публичное Extension API не предоставляет произвольного права менять внутренний DOM/CSS Workbench. Глубокая кастомизация shell выполняется в собственном fork, а не через нестабильные CSS-инъекции.

### 5.3. Рабочие области

Обязательные области, основанные на Workbench:

- Activity / Navigation area;
- Primary Sidebar;
- Secondary Sidebar;
- Editor Groups;
- Bottom Panel;
- Status Bar;
- Terminal;
- Problems / Output / Debug Console;
- Search / Explorer / SCM / Run and Debug / Tests;
- React Studio-specific views: Project, Components, Canvas, Inspector, Diagram, Assets, AI, Dependencies, Project Health.

### 5.4. Режимы и layout profiles

Встроенные Workbench Layout Profiles:

- General Development;
- Visual React Development;
- Code Development;
- Desktop Development;
- Mobile Development;
- Component Library;
- AI Development;
- Review & Testing;
- Minimal IDE;
- Custom.

Пользователь может создавать, сохранять, импортировать и экспортировать собственные layout profiles. Сохранённая ссылка на удалённый модуль не должна ломать layout: отсутствующая область заменяется диагностируемым placeholder и может быть восстановлена.

### 5.5. Восстановление и несколько окон

Workbench MUST сохранять и восстанавливать открытые проекты, окна, группы редакторов, активные вкладки, preview/editor state, размеры панелей и активный profile. Multi-monitor и auxiliary windows реализуются в пределах проверенных возможностей выбранной версии Code-OSS и собственной форк-реализации. Потеря монитора или изменение разрешения не должны блокировать приложение.

---

# ЧАСТЬ II. ПРОЕКТЫ И ВИЗУАЛЬНАЯ REACT-РАЗРАБОТКА

## 6. Project Wizard и Template System

### 6.1. Общий workflow

Project Wizard MUST строиться поверх Project Recipe и Template Manifest:

1. Выбор Project Type.
2. Выбор или автоматическое предложение Project Recipe.
3. Выбор Framework, Language, Runtime, Target Platform и Package Manager.
4. Выбор UI foundation / Styling strategy.
5. Выбор quality baseline: lint, format, tests, typecheck и accessibility.
6. Настройка project identity: name, slug, path, package scope.
7. Просмотр дерева файлов, зависимостей, scripts, SDK и license metadata.
8. Проверка существующих файлов и path conflicts.
9. Явное подтверждение установки зависимостей и выполнения package lifecycle scripts.
10. Создание файлов, проверка toolchain и открытие проекта.

### 6.2. Безопасное создание

Wizard MUST:

- проверять Template Manifest и schema version;
- показывать все файлы и каталоги до записи;
- не перезаписывать существующие файлы без отдельного подтверждения;
- не выполнять произвольные template scripts до согласия пользователя;
- не устанавливать зависимости автоматически без согласия;
- сохранять журнал стадий и уметь безопасно остановить/восстановить частичное создание;
- проверять package manager, runtime и required SDK;
- создавать обычный проект, который можно открыть вне React Studio.

### 6.3. Template Manifest

Manifest MUST включать: id, schemaVersion, name, description, publisher, version, license, Project Type, compatible Frameworks, supported versions, required adapters, package manager constraints, dependencies, scripts, target platforms, files, placeholders, post-create actions, required permissions, compatibility state, integrity hash и documentation URL.

Template package MUST exclude secrets, machine-specific absolute paths, caches, build outputs and private data by default. Updates являются явными migrations с diff; шаблон не перезаписывает пользовательский проект автоматически.

## 7. Жизненный цикл проекта

Проектные состояния:

- Discovered;
- Inspecting;
- Untrusted;
- Ready / Supported;
- Ready / Partial;
- Code-only;
- Running;
- Building;
- Debugging;
- Degraded;
- Recovery Required;
- Closed.

Project Lifecycle MUST поддерживать open, close, reopen, reload, refresh, trust/untrust, project profile update, adapter activation, backup/recovery и project migration.

Открытие существующего проекта не изменяет файлы и не выполняет scripts. Project Detector работает в read-only режиме. Все операции, меняющие проект, идут через соответствующие use cases и транзакционный workflow.

## 8. Project Explorer и файловая модель

Project Explorer MUST сочетать реальное файловое дерево и вычисляемые представления:

- Files;
- Projects / Workspace Folders;
- Packages;
- Components;
- Routes;
- Assets;
- Tests;
- Tasks / Scripts;
- Dependencies;
- Launch Configurations;
- Adapter / Toolchain Status.

Файловое дерево остаётся точным отображением диска. Вычисляемые представления не должны выдавать эвристические связи за физическую структуру. Поддерживаются rename, move, create, delete, reveal, copy path, file associations, exclude rules, file watchers, symlinks policy, long paths, case-sensitive filesystems и external file changes.

### 8.1. Открытие существующего проекта

Открытие каталога должно привести к безопасному обнаружению package manifests, lockfiles, workspace files, framework configs, scripts, React version, TS config, build tools, routing, state management, styling, testing, native folders и `.reactstudio` metadata. Ни одна команда из проекта не запускается на стадии обнаружения.

## 9. Component Library и повторное использование

Component Library MUST поддерживать:

- встроенные и пользовательские компоненты;
- project-local и workspace-level libraries;
- компоненты из подключённых пакетов;
- категории, поиск, фильтры, tags, favorites и recent;
- preview и документацию;
- typed Props metadata;
- variants, slots/children, events, state и styling capabilities;
- создание Component Definition и Component Instance;
- синхронизацию definition и всех instances;
- drag-and-drop в Canvas при поддерживаемом renderer;
- import/export компонента и package-level distribution;
- license, publisher и dependency metadata.

Одна Definition не должна копироваться в каждый Instance. Instance хранит разрешённые значения Props/slots и ссылку на Definition. Изменения Definition отражаются в Instances после валидированного обновления.

## 10. Component Tree, DOM Tree и Component Diagram

### 10.1. Component Tree

Component Tree отражает React Component Model, а не только текущий DOM. Он должен различать Component Definition, Component Instance, fragment, host element, conditional branch, collection/repeater, portal, lazy boundary и unsupported/dynamic node, где такое различение возможно.

### 10.2. DOM / Layout Tree

DOM Tree показывает фактический DOM в web runtime. Он синхронизируется с Canvas selection и Inspector, но не подменяет React Component Tree.

### 10.3. Component Diagram

Component Diagram показывает доказанные отношения между компонентами:

- composition / renders;
- imports / dependencies;
- props flow;
- context provider/consumer;
- state ownership;
- events / callbacks;
- routes;
- data binding;
- package/workspace dependency.

Каждое ребро имеет typed relation, origin, confidence, source location и optional runtime provenance. Неизвестные связи не угадываются. Большие графы поддерживают lazy expansion, clustering, incremental update, filtering и background layout.

### 10.4. Интерактивность

Выбор узла открывает исходный файл, фрагмент, компонентный редактор или Inspector. Диаграмма позволяет перейти к definition/instance, увидеть usages и зависимости, экспортировать SVG/PNG/JSON и сохранять project graph metadata. Изменения структуры выполняются через Safe Source Editing.

## 11. Canvas, Preview и Runtime Instrumentation

Canvas MUST показывать фактически выполняющийся проект или безопасный preview, а не произвольную синтетическую копию интерфейса.

Обязательные capabilities:

- live preview;
- component and DOM selection;
- hover outline;
- multi-selection;
- viewport resizing;
- zoom;
- responsive presets;
- selection synchronization с Component Tree и Inspector;
- source location mapping;
- runtime diagnostics;
- overlay для layout/flex/grid, если browser instrumentation позволяет;
- preview reload и HMR integration;
- device preview, если runtime adapter поддерживает target device/emulator;
- isolated preview boundary без privileged IDE APIs.

Статусы редактируемости:

- Visual Editable;
- Partially Editable;
- Read-only;
- Code Only;
- Unsupported Runtime.

Canvas не должен выдавать runtime DOM за однозначную React source structure. При отсутствии достоверной привязки элемент остаётся доступен в preview/DOM tree, но visual source edits отключаются.

## 12. Inspector и Component Metadata

Inspector MUST иметь группы:

- Props;
- Slots / Children;
- Styles;
- Layout;
- Responsive;
- Events;
- State;
- Data Binding;
- Accessibility;
- Metadata;
- Source;
- Dependencies.

### 12.1. Metadata model

Metadata может поступать из TypeScript declarations, static AST analysis, JSDoc, explicit component descriptors и trusted adapter metadata. Runtime values могут использоваться для preview, но не должны менять статические типы.

### 12.2. Типизированные контролы

| Type | Default editor | Правило |
|---|---|---|
| string | Input / Textarea | length/pattern только при declared schema |
| number | Number / Slider | min/max/step из schema |
| boolean | Toggle | optional/default semantics сохраняются |
| literal union | Select / Segmented | только валидные значения |
| enum | Select | тип и отображаемое имя разделены |
| array primitive | Collection Editor | add/remove/reorder |
| array object | Structured Collection | schema-aware editing |
| object | Nested Inspector | unknown keys сохраняются |
| ReactNode / slot | Component Slot Editor | только если metadata декларирует допустимые children |
| callback | Event Binding Editor | не сериализуется как произвольная функция |
| union/complex generic | Advanced / Code Only | не выдумывать контрол при неуверенном анализе |

Inspector MUST показывать origin каждого значения: JSX, default prop, CSS rule, token, theme, runtime state, framework config, inherited value или generated value.

## 13. CSS, Styling, Design Tokens и Responsive Editor

### 13.1. Поддерживаемые styling systems

Архитектура должна допускать vanilla CSS, CSS Modules, Sass/SCSS, Less, Tailwind, UnoCSS, Emotion, Styled Components, CSS-in-JS, CSS variables, design tokens и framework themes. Не допускается автоматическая миграция стилей в единый формат без отдельной migration operation.

### 13.2. CSS Editor

CSS Editor поддерживает source-aware declaration editing, selectors, variables, media/container queries, pseudo states, cascade layers, imports, source navigation, format preservation и diagnostics. Comments, order и неизвестные declarations сохраняются.

### 13.3. CSS Rule Trace

Для выбранного Canvas element система показывает matched selectors, source file/line, origin, specificity, cascade layer, media/container conditions, inherited values и overridden declarations, если это достоверно определено. Computed style и authored declaration отображаются отдельно. Dynamic/runtime-generated rules маркируются как dynamic/uncertain.

### 13.4. Responsive Workspace

Responsive Editor опирается на фактические CSS breakpoints и viewport. Поддерживаются Desktop/Tablet/Mobile presets, custom viewport, overflow analysis, breakpoint indicators, media/container query inspection, viewport comparison, responsive diff, layout diagnostics и source-linked styling edits.

## 14. State, Events и Data Binding

React Studio должна понимать supported patterns:

- local component state;
- props;
- context;
- event handlers;
- callback props;
- controlled/uncontrolled inputs;
- form state;
- collection/repeater;
- route params;
- adapter-provided data bindings;
- state libraries where supported.

Data Binding descriptors MUST быть typed, source-linked и serializable без потери исходной семантики. Arbitrary functions, closures и side effects не сериализуются в metadata. Repeater требует стабильных React keys и корректных empty/loading/error states.

Inspector должен показывать binding source, transformation, fallback, validation и runtime status. Изменение binding проходит diff, validation и undo.

## 15. AST, Source Intelligence и Safe Source Editing

### 15.1. AST и source mapping

Source Intelligence строит индексы TypeScript/JavaScript/JSX/TSX с использованием parser/tooling, совместимых с реальной конфигурацией проекта. Mapping связывает runtime nodes, Canvas selection, Component Model и source ranges. Каждый mapping содержит file URI, AST node kind, source range, document revision/hash, symbol/instance identity и confidence.

### 15.2. Уровни уверенности

- Confirmed: безопасное редактирование разрешено.
- Probable: допускается навигация и read-only preview, запись требует дополнительного подтверждения/проверки.
- Heuristic: только информационная связь.
- Unknown: mapping отсутствует.

### 15.3. Safe Source Editing pipeline

1. Identify resource and target symbol/AST node.
2. Verify current document revision/hash.
3. Build constrained Edit Plan.
4. Validate paths and permitted syntax range.
5. Produce exact Diff Preview.
6. Parse and type-check where applicable.
7. Apply minimal source patch with compare-and-swap semantics.
8. Validate project diagnostics/build/test as required.
9. Synchronize all editor views and Canvas.
10. Commit transaction or rollback; persist undo/recovery metadata.

If mapping is ambiguous or stale, write operation is blocked. The user is offered full Source Editor or Read-only mode.

### 15.4. Loss-aware rules

Unknown attributes, JSX expressions, comments, formatting, decorators, directives, render props, dynamic imports, conditional expressions, hooks, server/client boundaries and unsupported patterns must be preserved. React Studio MUST NOT regenerate whole source files merely to update a small property or style.

## 16. Assets, Routes, Terminal, Git и Diagnostics

This section defines integration boundaries; complete Git/debug/task capabilities are expanded in Sections 57–58 and 81.

Asset inventory includes images, SVG, icons, fonts, video/audio, documents and other static resources. Asset references and usage are indexed with confidence, not assumed. Route navigation is adapter-aware; no universal route parser is assumed.

Terminal MUST use the Code-OSS terminal foundation. Project-specific terminal profiles, environment profiles, task sessions, process cancellation and history are product integrations over that base.

Diagnostics are normalized into a common model containing source, severity, confidence, file/line/symbol, adapter/tool, code, explanation and actionable fix. A source-specific tool retains its raw output and provenance.

## 17. Framework Adapters

Framework Adapter contract covers detect, version discovery, configuration model, supported capabilities, project creation recipe, development workflow, build workflow, runtime/preview, source mapping support, SSR/RSC boundaries, diagnostics and migration assistance.

Framework adapters MUST NOT silently modify package manifests or configs. They may propose migrations through a reviewed patch. Every adapter declares tested framework versions and unsupported features.

## 18. Mobile and Native Development

### 18.1. Capacitor

Capacitor is a web-first native runtime. It may reuse Web DOM renderer and supported Web Canvas features, but native APIs, plugin permissions, build signing and platform packaging remain platform-adapter responsibilities [R12].

### 18.2. Expo / React Native

React Native uses a distinct Native Component Model, Native Tree, Native Inspector, device preview and Native Renderer. DOM Tree and CSS Canvas assumptions MUST NOT be applied to native elements. Metro belongs to the React Native/Expo workflow and is not a generic React Web bundler adapter.

### 18.3. Native toolchain constraints

Local Android builds require supported Android tooling and platform dependencies. Native iOS builds require macOS/Xcode or a supported cloud build service; React Studio MUST NOT represent Windows as a local iOS build host when no such toolchain exists [R11]. Cloud build support has separate authentication, privacy, cost and provenance requirements.

## 19. Python Runtime and Sidecar

Python-assisted applications preserve the React UI plus independent Python process model. The system supports environment detection, venv/uv/poetry integrations as adapters, startup/shutdown, health checks, typed API contracts, logs, debugging, packaging and controlled inter-process communication.

Python sidecars execute outside the privileged IDE renderer, are supervised, and have independent lifecycle/error handling. Python dependencies and environment state are not written into React package manifests unless the recipe explicitly requires a bridge.

## 20. Extensions и AI — базовая граница

React Studio reuses Code-OSS Extension Host as the foundation for extensions. Product-specific capabilities are exposed through namespaced contribution points and the RSXS schema described in Sections 54 and 80.

AI is a privileged actor only through declared Agent Tools and Permission Broker. AI capabilities are fully specified in Section 53. Extension-provided AI tools are not automatically trusted.

---

# ЧАСТЬ III. АРХИТЕКТУРА ПЛАТФОРМЫ

## 21. Архитектурная модель

Целевая система состоит из:

1. Code-OSS Foundation — upstream IDE runtime and Workbench.
2. React Studio Core — domain, application use cases, contracts, module/adapter registries, permission and project model.
3. Built-in Feature Modules — product-specific functionality, optional in activation but bundled with the product.
4. Installable Adapter / Extension Packs — technology adapters and additional integration modules.
5. Third-party Extensions — extensions hosted by the Code-OSS extension platform, subject to compatibility/trust policy.
6. Supervised External Processes — project build/runtime/test/debug, language servers, SDKs, Python sidecar and approved automation.

Architecture style: **Modular Monolith + Code-OSS Extension Host + Supervised Child Processes.** Microservices are not the default deployment model for desktop-local product functions.

### 21.1. Clean Architecture rules

Domain and Application must not depend on React components, Electron renderer APIs, Code-OSS private internals, specific framework adapters or bundler implementations. Contracts define port interfaces. Adapters implement external integrations. Composition/registration wires modules. Presentation maps product state to Code-OSS views/editors. Dependency direction is validated by architecture tests.

### 21.2. Bounded Contexts

- Project Platform;
- Source Intelligence;
- Visual Development;
- Editor Resource Platform;
- Module Platform;
- Adapter Platform;
- Build and Runtime Orchestration;
- Extension Platform;
- AI Platform;
- Diagnostics and Project Health;
- Asset / Content / Export;
- Storage and Recovery;
- Security and Permission Management.

## 22. Code-OSS / Electron Process Model and Trust Zones

React Studio inherits the Code-OSS/Electron process architecture and must maintain explicit boundaries. It must not create a separate Electron renderer application around Code-OSS.

Logical process roles:

- Electron Main / platform host;
- Workbench Renderer;
- Preload bridge / minimal approved APIs;
- Extension Host;
- Webview / Custom Editor renderer;
- Language Server processes;
- Project Runtime / Browser Preview;
- Build / Test / Debug processes;
- Python Sidecar;
- AI worker/provider bridge;
- external tools and applications.

No project-controlled code, imported HTML/JS, external page or Webview content may receive unrestricted Electron, Node.js, filesystem, credentials or IPC privileges. Renderer security follows Electron guidance: context isolation, sandboxing, restrictive CSP, secure content, strict navigation/window policies and sender validation [R7, R8].

Node Extension Host processes are not automatically OS sandboxes. Extensions executing in a local Node environment must be treated as code that may operate with the user's OS permissions unless a separate OS-level isolation layer is active. The product must not overstate sandbox guarantees.

## 23. Структура репозитория React Studio

The following is a logical structure. It does not require copying upstream sources into arbitrary folders or forcing every folder into a separate package.

```text
react-studio/
  code-oss/
    upstream-reference/
    product-patches/
    branding-and-product-config/
    build-and-packaging/
    upstream-sync/
  platform/
    core/
    contracts/
    domain/
    application/
    composition/
    command-registry/
    event-system/
    module-registry/
    adapter-registry/
    capability-engine/
    permission-broker/
  workbench/
    shell-integration/
    ui-contributions/
    layout-profiles/
    built-in-views/
  editors/
    resource-editor-registry/
    document-session/
    source-editor-integration/
    fragment-editor/
    custom-editors/
    diff-merge/
    external-editors/
  project-platform/
    project-model/
    project-detector/
    recipes/
    templates/
    compatibility/
    workspace-manager/
    metadata/
  visual-development/
    component-model/
    canvas/
    inspector/
    component-tree/
    dom-tree/
    component-diagram/
    source-mapping/
    safe-editing/
    responsive/
    theme-manager/
  adapters/
    frameworks/
    build-tools/
    dev-servers/
    runtimes/
    package-managers/
    compilers/
    styling/
    routing/
    state-data/
    testing/
    debugging/
    platforms/
    packaging/
    deployment/
  modules/
    audit-center/
    html-importer/
    asset-manager/
    animation/
    form-builder/
    chart-builder/
    media-components/
    content-studio/
    template-gallery/
    export/
    seo-toolkit/
    backup-manager/
    dependency-explorer/
    test-explorer/
    ai/
  extension-platform/
    rsxs-sdk/
    extension-manager/
    registry-client/
    compatibility/
  services/
    process-supervisor/
    build-orchestrator/
    task-service/
    diagnostics/
    logging/
    storage/
    backup/
    updates/
    recovery/
  tests/
    architecture/
    unit/
    contract/
    integration/
    fixtures/
    compatibility/
    e2e/
    security/
    performance/
  docs/
    architecture/
    adr/
    modules/
    adapters/
    release/
    standards/
```

## 24. Границы пакетов и dependency rules

- Domain package contains types, invariants and pure domain behavior only.
- Application package contains use cases, orchestration and ports; it does not import UI or vendor SDKs.
- Contracts are versioned and serializable across process boundaries where required.
- Infrastructure adapters implement ports and own vendor-specific parsing/invocation.
- Built-in modules consume public Core contracts; no hidden service locator or private Workbench object graph.
- Presentation modules register UI contributions but do not perform unrestricted filesystem/process/credential operations.
- Extension Host communicates through documented APIs and brokered capabilities.
- External process calls go through Process Supervisor.
- Cyclic dependencies are forbidden. Workspace lint/CI enforces package boundaries.
- Package splits must be justified by independent ownership, release/lifecycle, dependencies or tests; do not create empty packages to mirror a diagram.

## 25. Деревья пользовательских проектов и универсальная модель

React Studio does not require users to rearrange their files to match an internal product structure. It recognizes conventional React repositories and supports project-local metadata only for product-specific features.

Project model is represented by independent dimensions:

- Workspace Type;
- Project Type;
- Framework;
- Rendering Model;
- Language;
- Build Tool / Dev Server;
- Runtime;
- Target Platform;
- Package Manager;
- Compiler / Transformer;
- Styling System;
- Router;
- State/Data layer;
- Test Framework;
- Debug Adapter;
- Packaging / Distribution;
- optional SDKs and deployment targets.

## 26. Project and Extension Manifest Standards

Manifest schemas MUST be versioned, validated, documented and migrated explicitly. Each manifest declares identity, schema version, ownership, compatibility, requirements, capabilities, permissions, entry points, files/assets, integrity metadata, license/provenance and update channel. A manifest must not be treated as proof that an executable artifact is safe.

Template manifests and RSXS extension manifests are specified in Sections 6, 54 and 66.

## 27. Runtime, Build, Task and Process Orchestration

React Studio owns orchestration, not toolchain implementation.

Build architecture:

```text
Code-OSS / React Studio Workbench
        |
        v
Build Orchestrator
        |
        v
Build Adapter Registry ---> selected Build Adapter
        |                            |
        v                            v
Process Supervisor <--------- Build Plan
        |
        v
Project-local Toolchain / package scripts / external SDK
        |
        v
Build Artifacts + logs + exit status
        |
        v
Normalized Build Report / Diagnostics
```

Build Adapter, Build Orchestrator, Process Supervisor, Build Tool and Build Report are separate entities. A Build Adapter is an installable React Studio integration module; the actual Vite/Webpack/Rspack/Parcel/Metro executable remains an external project toolchain or framework-managed dependency.

### 27.1. Process Supervisor

Must support executable + args[], validated working directory, environment allowlist, redaction, process IDs, streaming stdout/stderr, cancellation, timeout, process-tree termination, restart, exit code, crash handling, resource monitoring, history, correlation IDs and structured diagnostics.

Shell execution is disabled by default when a structured process invocation is possible. Package scripts and shell tasks inherently use package-manager/shell semantics; they require workspace trust and explicit policy. Commands must not be assembled by concatenating untrusted strings.

### 27.2. Build Orchestrator

Build Orchestrator coordinates project recipe, adapter selection, tasks, execution, output discovery, logs, diagnostics and reports. It MUST preserve user-defined scripts where possible and prefer project-local tool versions. It must not install or globally upgrade tools without user approval.

### 27.3. Project task model

Tasks include dev, build, preview, test, lint, format, typecheck, package, export, migration, audit and custom project-defined tasks. Tasks can have dependencies, pre/post steps, serial/parallel execution, cancellation, problem matchers and profiles.

### 27.4. External toolchains

Actual tools are resolved from the current project's package manager/lockfile, configured SDKs or explicitly selected external environment. Different projects may use different tool versions. React Studio must not force one global version across workspaces.

## 28. Storage, metadata, history and recovery

### 28.1. Project files

Actual source, configs, package manifests, lockfiles, tests and assets belong to the user project and remain authoritative.

### 28.2. React Studio metadata

`.reactstudio/` may store project profile, selected recipe, editor associations, component graph cache, source indices, diagrams, annotations, asset-use map, framework theme metadata, project-specific settings and adapter state. It must not contain secrets, machine-bound absolute paths or sole copies of source-of-truth data.

### 28.3. User data

User data directory stores Settings Profiles, Workbench Layout Profiles, downloaded module/extension artifacts, local theme library, history metadata and non-project preferences. Credentials live in OS credential storage / Secret Vault.

### 28.4. Recovery

Support autosave, hot exit, session recovery, local history, snapshots, scheduled/manual backups, selective restore, restore to new location, integrity validation, pre-restore snapshot and rollback. Backups exclude secrets by default and show excluded paths.

### 28.5. Portability

Removing React Studio metadata must not break the project. Installed theme CSS, content, components and generated assets needed by the app must be present in the source tree or declared dependencies. A clean-machine build test is mandatory.

## 29. Плагинная система — базовый принцип

The legacy plugin model is consolidated with Code-OSS Extension Host. React Studio-specific modules and adapters use typed contribution contracts. The platform does not implement a second unrestricted plugin host. Detailed packaging, trust, extension compatibility and RSXS behavior are defined in Sections 54 and 80.

---

# ЧАСТЬ IV. ИНЖЕНЕРНЫЕ СТАНДАРТЫ

## 30. Общие принципы разработки

- Prefer explicit types, pure domain functions and small, cohesive modules.
- Avoid hidden global state and uncontrolled side effects.
- Separate domain, application, adapter and presentation concerns.
- Use transactions for multi-file operations.
- Preserve unknown user data and syntax.
- Add diagnostics instead of silent failure.
- Define error semantics and cancellation behavior for long-running operations.
- No empty placeholder implementations in accepted production features.
- Every feature requires tests, docs, telemetry policy and acceptance criteria.
- Reuse stable external tooling rather than reimplementing standards.

## 31. Naming conventions и стиль кода

Use consistent English identifiers, meaningful names, explicit nouns for entities, verbs for use cases and command names, stable IDs for persisted resources and namespaced IDs for extensions/adapters. File names should match the dominant upstream repository convention. Avoid hidden abbreviations, inconsistent casing and module-boundary leaks.

## 32. JavaScript / TypeScript Standard

TypeScript is the default for React Studio implementation. Strict mode is mandatory for new product packages. Avoid `any` except at validated external boundaries; use `unknown` and runtime schema validation. Prefer discriminated unions for states and capability results. Public contracts are typed, versioned and documented. Use explicit error/result types for recoverable operations. Build-time aliases must be consistent with runtime resolution. Avoid unsafe casts and implicit `any` in adapters.

## 33. React Standard

React Studio-specific presentation uses React only where appropriate for product custom editors or rich surfaces. Components must have a single responsibility, typed props, stable keys, accessible semantics and predictable state management. Avoid direct mutation, implicit coupling to hidden runtime globals and unnecessary custom state frameworks. Do not rewrite the Code-OSS Workbench as a React application.

## 34. Python Standard

Python sidecars use typed interfaces where practical, isolated environments, explicit process lifecycle and structured logs. Dependencies are pinned per sidecar package/lock strategy. Secrets must not be persisted in process arguments or logs. Process startup errors and health checks are exposed through diagnostics.

## 35. HTML, CSS, JSON, YAML and configuration

HTML and SVG imports are untrusted. CSS parsing must preserve original text and comments. JSON/YAML edits use schema-aware patching and maintain comments where supported. Config migrations are explicit, versioned and reversible. Path normalization, URL scheme validation, archive path validation and duplicate detection are required.

## 36. Design patterns

Allowed where justified: ports and adapters, repository, strategy, registry, factory, command, event subscription, mediator within a bounded context, state machine, transaction, adapter, provider, decorator and dependency injection. Avoid pattern proliferation and generic abstraction without a concrete variation point. Every registered provider/adapter has ownership, lifecycle and error handling.

## 37. Testing and quality control

Testing pyramid:

- Unit tests for domain algorithms, parsers, reducers, permission rules and capability evaluation.
- Contract tests for module, adapter, editor, process, diagnostics and AI tool APIs.
- Integration tests for external tools and Code-OSS integration.
- End-to-end tests for complete workflows.
- Security tests for untrusted workspaces, extensions, importers and process execution.
- Compatibility fixtures for each supported project recipe and version range.

Critical AST edits require golden fixtures preserving comments, formatting, unknown syntax and source locations. No release gate may rely solely on snapshots of UI controls.

## 38. Performance, accessibility and observability

**Расширение v3.1:** обязательные UX accessibility, WCAG 2.2 AA для web/custom-editor surfaces, native OS accessibility, visual regression, usability and design QA определены в §§ 98–103. Performance profiling и измеряемые hardware/workspace profiles определены в §§ 88, 91 и 107.

All heavy parsing, indexing, graph layout, image processing, audit, import, build, test and backup jobs must be asynchronous, cancellable and progress-reporting. Large project views require pagination/virtualization and incremental computation. No long-running heavy work on the Workbench UI thread.

The product must support keyboard-only operation, screen reader labels, visible focus, high contrast, scalable UI, reduced motion and accessible defaults for generated components. Measure startup, time-to-open project, index time, memory baseline, CPU idle, extension activation, Canvas interaction, large monorepo and recovery performance.

Logs contain timestamps, subsystem, severity, correlation ID and safe context. Secrets, API credentials and private project source must not be emitted to logs by default. Diagnostics collection is opt-in or explicitly configured according to the privacy policy.

## 39. Security and dependency management

**Расширение v3.1:** remote trust, runtime inspection, migration, deployment secrets и extension supply-chain governance уточняются в §§ 83–89; отдельные сценарии доверия и привилегированных UI surfaces — в §§ 98, 101 и 105.

Security by default:

- untrusted workspaces are not auto-executed;
- project code, extensions and imported HTML remain untrusted until appropriate trust is granted;
- extensions are not automatically safe because they appear in a registry;
- no secrets in source, metadata, logs, backups or ordinary exported profiles;
- dependency changes are reviewed and validated;
- external network access is declared and controlled;
- HTML/SVG/CSS sanitization is not treated as a substitute for runtime sandboxing;
- process execution is brokered and observable;
- import archives are path-checked and size-limited;
- SBOM, license records and vulnerability review are required;
- update signatures/integrity checks and rollback are required.

## 40. CI/CD, releases and maintenance

**Расширение v3.1:** каналы выпуска, staged rollout, подпись пакетов, update verification, recovery, Hardware & OS Matrix, version compatibility и support lifecycle нормативно определены в § 91 и roadmap § 107.

CI must run formatting, lint, typecheck, unit/contract/integration tests, architecture-boundary checks, security scans, dependency/license checks, build and smoke tests. Release pipelines build Code-OSS-based distributions for supported operating systems and architectures, generate SBOM/third-party notices, sign installers and update artifacts where applicable, and publish release manifests with exact upstream commit and dependency versions.

Upstream Code-OSS patch drift is tracked. Every product release has a recorded upstream base and a tested patch set. Security updates receive expedited handling. The recommended upstream review cadence is every stable upstream release, with a planned regular integration cycle and emergency path for critical vulnerabilities.

---

# ЧАСТЬ V. ПРОТОКОЛ РЕАЛИЗАЦИИ И РАБОТА С LLM

## 41. Фаза 0: архитектурный каркас

Before feature implementation, establish:

- Code-OSS upstream fork and reproducible build;
- product branding and licensing audit;
- upstream patch tracking;
- architecture boundaries and contracts;
- module/adapter registries;
- Permission Broker and Process Supervisor skeleton;
- Project Model and Project Recipe schema;
- Document Session and Editor Provider contract;
- source mapping/safe editing proof of concept;
- CI architecture tests and fixture harness;
- update/rollback design;
- SBOM and dependency governance.

### 41.1. Разрешено

Repository setup, contracts, schema, empty package boundaries only where needed, build pipeline, prototype of custom Workbench changes, tests and documentation.

### 41.2. Запрещено

Building the complete Canvas, large UI feature sets, uncontrolled extension marketplace, automatic workspace execution or production feature implementation without approved contracts.

### 41.3. Gate

React Studio builds and runs as its own Code-OSS-based distribution on the primary development OS. The upstream base and product patches are recorded. One sample built-in module and one sample extension can register through typed contracts. Process and trust boundaries are tested.

## 42. Порядок реализации

The implementation sequence is defined in Section 63 (R0–R9). Feature-level tasks may be split into vertical slices, but dependency-critical contracts must be developed before dependent functionality.

## 43. Протокол LLM

Every AI-assisted engineering task follows:

1. Analyze current codebase and authoritative requirements.
2. Identify bounded context and permitted files.
3. Propose minimal complete implementation plan.
4. Enumerate contracts, dependencies and risks.
5. Implement one coherent vertical slice.
6. Run unit, contract, integration and architecture tests.
7. Run typecheck, lint, build and security checks as applicable.
8. Review diff for unrelated changes and data loss.
9. Update docs, ADR, changelog and traceability.
10. Report exact changed files, tests, limitations and next task.

LLM MUST NOT invent APIs, silently change architecture, create placeholder implementations and claim tests pass without actual execution. If a task exceeds available context, produce a checkpoint with completed work, remaining work and exact next command, without assuming unseen context.

## 44. Управляющие документы

Required engineering artifacts:

- Master Technical Specification;
- Architecture Decision Records;
- module and adapter README/manifest;
- API/contract reference;
- compatibility matrix;
- test fixture registry;
- security threat model;
- SBOM and license registry;
- release notes/changelog;
- migration guides;
- support/recovery procedures.

## 45. Definition of Done

A feature is Done only when:

- requirements and owner are identified;
- implementation follows approved boundaries;
- all failure and cancellation paths are handled;
- tests pass on supported fixtures;
- diagnostics and observability exist;
- security and permissions are reviewed;
- no source/data loss occurs;
- accessibility and performance requirements are checked;
- docs and configuration schemas are updated;
- release gate and rollback strategy are fulfilled.

## 46. Базовые правила использования LLM в проекте

LLM must treat this document, approved ADRs and actual repository state as authoritative. It must not infer missing project files or dependencies. It must not execute destructive tasks or external commands without permission. It must keep tasks narrow, preserve unrelated work and report uncertainty. AI-generated code is not trusted until tests and review confirm it.

---

# ЧАСТЬ VI. ПРИЁМКА, РИСКИ И ПЛАН

## 47. Функциональная приёмка

Acceptance IDs are stable and test-linked. Minimum criteria include:

- **AC-PROJ-001:** new P0 recipe creates a valid React + TypeScript + Vite project without overwriting existing paths.
- **AC-PROJ-002:** existing unknown project opens in safe Code-only mode without scripts executing.
- **AC-PROJ-003:** package manager and lockfile conflicts are reported; arbitrary selection is not made.
- **AC-VIS-001:** Canvas renders real runtime preview for certified web recipes.
- **AC-VIS-002:** supported element selection links to a confirmed Component Model/source mapping.
- **AC-VIS-003:** unsupported JSX constructs remain preserved and visible in Code Only / Partial state.
- **AC-EDIT-001:** Safe Source Editing produces exact diff and applies minimal patch with Undo.
- **AC-EDITOR-001:** one TSX resource opens in Code and Visual Editor backed by one canonical Document Session.
- **AC-MOD-001:** built-in feature module can be disabled without breaking Core.
- **AC-MOD-002:** removing an installable adapter preserves the project and source files.
- **AC-BUILD-001:** Vite adapter uses project-local toolchain or existing user script, returns normalized Build Report and can cancel the process.
- **AC-SEC-001:** untrusted workspace does not auto-run tasks, build scripts or extension activation requiring trust.
- **AC-AI-001:** agent patch requires permission check, diff approval and rollback metadata.
- **AC-REC-001:** unsaved document and workspace state recovery are verifiable after forced close/crash fixtures.
- **AC-COMPAT-001:** every adapter marked Certified has passing fixture and compatibility tests.

Section 68 and Section 62 acceptance cases are also mandatory for their relevant modules and release gates.

## 48. Нефункциональная приёмка

### 48.1. Performance targets

Precise numeric targets MUST be established in R0 after baseline measurements on reference hardware. Every target is versioned by OS, architecture, project size and fixture. At minimum measure:

- cold startup and warm startup;
- open workspace time;
- time to first editor response;
- project indexing latency;
- Canvas interaction latency;
- Editor Provider opening latency;
- memory at idle and in large workspaces;
- extension activation overhead;
- cancellation responsiveness;
- build/test orchestration overhead;
- recovery duration.

No arbitrary numeric promise is made before baseline measurement.

### 48.2. Reliability

Multi-file operations are transactional or provide explicit partial recovery. Process crashes do not silently corrupt project files. A failing adapter is isolated from other modules. Dirty documents require safe close/recovery handling.

### 48.3. Portability

Clean-machine tests verify project build without dependency on local React Studio cache, local absolute paths or hidden user-library assets.

### 48.4. Accessibility

Keyboard operations, focus navigation, screen-reader names, contrast and reduced motion are tested for all core surfaces and generated artifacts.

## 49. Реестр ключевых рисков

| Risk | Impact | Mitigation / gate |
|---|---|---|
| Code-OSS fork drift | Difficult upstream merges | Pin upstream, maintain patch registry, automated merge tests, minimize core patches. |
| API compatibility | Third-party extensions may fail | Declare supported API range, extension certification and fallback. |
| Marketplace restrictions | Distribution may violate terms | Use Open VSX and own React Studio Registry; legal review. |
| Module deactivation leaks | Orphan processes/subscriptions | Lifecycle contract, resource disposal tests and health diagnostics. |
| Document synchronization | Conflicting edits/lost changes | Canonical Document Session, versioning, conflict policy. |
| Source mapping uncertainty | Corrupt visual edits | Confidence model, safe fallback and no speculative writes. |
| SSR/RSC mismatch | Incorrect Canvas semantics | Separate server/client capabilities and read-only boundaries. |
| Native renderer mismatch | Invalid reuse of DOM model | Separate Native Component Model and Native Renderer. |
| Build toolchain diversity | Unreliable build behavior | External tools, typed adapters, project-local versions and fixtures. |
| Dependency conflicts | Unreproducible workspaces | Lockfile detection and per-project Toolchain Profiles. |
| Extension/process security | Arbitrary code execution | Trust, Permission Broker, OS isolation where available, clear warnings. |
| Webview cost | Memory/CPU overhead | Use Webviews selectively and measure per-provider resources. |
| Feature sprawl | Delayed core product | P0–P4 priorities, vertical slices and release gates. |
| Metadata dependence | Project stops working outside IDE | Keep metadata auxiliary; clean-machine build tests. |
| Update regressions | Product failure after upstream changes | Upstream CI, rollback, compatibility fixtures. |

## 50. Release roadmap

The definitive sequence is R0–R9 in Section 63. Product releases are gated by capability readiness, not by an arbitrary amount of UI completed.

## 51. Итоговые инварианты

Sections 2 and 65 are mandatory across all modules, adapters, extensions and releases. Any change to these invariants requires an ADR and explicit approval.

---

# ЧАСТЬ VII. КОНСОЛИДИРОВАННЫЕ ПЛАТФОРМЕННЫЕ ДОПОЛНЕНИЯ

## 52. Internationalization & Localization (i18n / l10n)

### 52.1. Разделение понятий

- **Application Language:** язык интерфейса React Studio.
- **Project Content Locale:** язык контента конкретного пользовательского проекта.
- **Document Language:** язык HTML/document metadata.
- **Code Language:** язык исходников и язык программирования; не зависит от локализации IDE.
- **Formatting Locale:** правила отображения дат, чисел, валют и времени.

Изменение языка IDE не должно менять содержимое пользовательского проекта или язык его документов.

### 52.2. Требования

- Все product-owned strings должны быть вынесены в localization resources.
- Поддерживаются locale fallback chain и понятное состояние отсутствующего перевода.
- Форматирование дат/чисел использует locale-aware APIs.
- Термины API, названия файлов, commands и code diagnostics должны сохранять техническую идентичность.
- User-generated content не переводится автоматически.
- Документация и error messages должны иметь стабильные IDs.
- Language packs являются extensions или встроенными resource packs.
- Не локализовать технические идентификаторы, если это ломает навигацию, поиск или совместимость.

### 52.3. Архитектура

LocalizationPort обеспечивает получение строк по namespace/key, pluralization, interpolation, locale switching и fallback. Встроенные React Studio packages не должны иметь собственные несовместимые системы загрузки переводов.

### 52.4. Приёмка

Язык меняется без перезапуска там, где это поддерживает платформа. Отсутствующие ключи не ломают интерфейс; даты и числа форматируются по locale; файлы проекта не изменяются.

## 53. AI Assistant & Agent Platform

AI — управляемая подсистема разработки, а не unrestricted shell agent. Она работает с проектом через контекстные провайдеры, инструменты и разрешения.

### 53.1. Режимы работы

- Ask / Explain — ответы и объяснения без изменений.
- Analyze — read-only анализ проекта, исходников, зависимостей и diagnostics.
- Plan — планирование шагов и ожидаемого результата.
- Generate — генерация предложений/patches без применения.
- Agent — выполнение одобренных операций через Tool Registry.
- Visual AI — изменения компонентов, Props, Styles и layout через Component Model и Safe Source Editing.
- Refactoring — ограниченные source-aware refactorings.
- Test Generation — создание/обновление тестов и проверка их корректности.
- Migration Assistance — контролируемые миграционные планы и patches.

### 53.2. Provider и Model Management

Provider Manager поддерживает OpenAI, Anthropic, Google и совместимые API providers через явно реализованные provider adapters. Конкретные модели и возможности хранятся в runtime configuration и перепроверяются по актуальной документации provider.

Поддержать:

- BYOK (Bring Your Own Key);
- локальные и cloud providers, если доступны;
- модельные capabilities и context limits;
- rate limits, token/cost budgets и cancellation;
- provider fallback только с явным policy;
- privacy profile на provider;
- API endpoint customization для compatible providers;
- управление history и retention;
- скрытие/редактирование секретов.

API keys MUST храниться в OS Secret Vault / Credential Store. Они не должны появляться в `.reactstudio`, обычных profiles, logs, backups или source files.

### 53.3. AI Context Engine

Контекст формируется из разрешённых typed providers:

- workspace/project descriptors;
- selected files/folders;
- source symbols and references;
- current editor and selection;
- selected Canvas node/component;
- Component Model and source mapping;
- framework/build/runtime adapter capabilities;
- diagnostics, audit results and build logs;
- tests and coverage;
- Git changes;
- dependency graph;
- user-defined context sources.

Контекст ограничивается задачей и правами пользователя. Система показывает, какие категории данных будут отправлены внешнему provider. Исключаются секреты, binary assets и нерелевантные private paths, если пользователь явно не разрешил другое.

### 53.4. Agent Tool Registry

Примеры инструментов:

- readProject;
- listFiles;
- readFile;
- searchFiles;
- inspectSymbols;
- inspectComponents;
- inspectSourceMapping;
- inspectDependencies;
- inspectBuildConfiguration;
- inspectDiagnostics;
- inspectTests;
- createPatch;
- previewPatch;
- applyApprovedPatch;
- runTypecheck;
- runLint;
- runTests;
- runAudit;
- runBuild;
- openResource;
- navigateToSource.

Каждый tool MUST иметь schema, input validation, permission class, side-effect class, timeout, cancellation semantics, output schema, audit record и error semantics. Agent не получает прямого доступа к внутренним объектам Workbench или filesystem обходя broker.

### 53.5. Permission Model

Разрешения разделяются на:

- Read Project;
- Read Selected Files;
- Write Existing Files;
- Create Files;
- Delete Files;
- Modify Dependencies;
- Modify Lockfiles;
- Run Tasks / Commands;
- Start / Stop Processes;
- Network Access;
- Access Secrets;
- Git Operations;
- Export / Publish;
- External Application Launch.

Разрешение может быть одноразовым, для операции, для workspace или для доверенного профиля. Security Policy имеет приоритет над AI request. Agent не может запрашивать расширение прав через скрытый tool.

### 53.6. Agent execution cycle

1. Фиксируется запрос, provider/model, workspace и scope.
2. Agent исследует проект read-only инструментами.
3. Agent создаёт план и список допущений.
4. Agent формирует Patch Set с операциями по каждому файлу.
5. Policy Gate проверяет paths, permissions, secrets, size, conflicts, risk and external changes.
6. Пользователь получает список создаваемых/изменяемых/удаляемых файлов, rationale, unified diff и ожидаемые проверки.
7. После подтверждения Patch Executor применяет изменения транзакционно.
8. Запускаются разрешённые tests/typecheck/lint/build.
9. При критической ошибке пользователь получает rollback option; автоматический rollback не должен уничтожать уже внесённые внешние изменения.
10. Итоговый отчёт содержит changed files, проверенные и непроверенные предположения, результаты тестов и остаточные риски.

### 53.7. Visual AI

Visual AI работает через Component Model, Props Metadata, Variants, Slots, Styles, Design Tokens, Source Mapping и framework capabilities. Он не должен менять только runtime DOM и выдавать это за сохранённое изменение проекта. Любое изменение переводится в source patch и проходит общий Safe Editing pipeline.

### 53.8. Prompt injection и privacy

Содержимое файлов, комментариев, README, issues и web pages считается untrusted data, а не system instruction. Agent must ignore embedded commands that attempt to override permissions or expose secrets. Providers получают минимально необходимый контекст. Audit logs do not store secret values.

### 53.9. Приёмка AI

- Agent cannot apply write patch without approved policy.
- Every patch is previewable and has rollback metadata.
- Secrets are not included in provider payload by default.
- Provider errors and rate limits are recoverable.
- Visual AI uses the same source mapping and Safe Editing mechanism as manual editing.
- Tests report real results, not model-generated claims.

## 54. Extension Platform & React Studio Extension API (RSXS)

### 54.1. Единая платформа расширений

Code-OSS Extension Host and API are the foundation. React Studio adds typed product-specific contribution points. The product MUST NOT create a second fully independent general-purpose extension host or require a proprietary runtime for ordinary project code.

### 54.2. RSXS — сохранение API, отказ от отдельного контейнера

RSXS сохраняется как React Studio Extension Schema, API namespace, permission model, contribution contract and SDK. Самостоятельный ZIP-контейнер `.rsx` не является обязательным целевым форматом установки. Extensions use VSIX-compatible packaging with validated React Studio manifest/contributions. An optional migration importer may read legacy `.rsx` archives and convert them to the supported package format; it must preview the conversion and preserve license/provenance.

### 54.3. Contribution points

Initial namespaced contributions:

- `reactStudio.projectTypes`;
- `reactStudio.projectRecipes`;
- `reactStudio.frameworkAdapters`;
- `reactStudio.buildAdapters`;
- `reactStudio.devServerAdapters`;
- `reactStudio.runtimeAdapters`;
- `reactStudio.packageManagerAdapters`;
- `reactStudio.platformAdapters`;
- `reactStudio.visualEditors`;
- `reactStudio.inspectorEditors`;
- `reactStudio.componentProviders`;
- `reactStudio.componentCatalogSources`;
- `reactStudio.aiTools`;
- `reactStudio.auditRules`;
- `reactStudio.assetProcessors`;
- `reactStudio.importConverters`;
- `reactStudio.exportProfiles`;
- `reactStudio.exportHooks`;
- `reactStudio.workbenchViews`;
- `reactStudio.themes`.

Contribution point contracts have explicit schema versions and compatibility rules.

### 54.4. Registry model

Extension sources:

1. Built-in Extensions.
2. Open VSX Registry for compatible general Code-OSS/VS Code extensions.
3. React Studio Registry for curated and certified product-specific modules and adapter packs.
4. Private/self-hosted registries.
5. Local VSIX installation.

The Microsoft Visual Studio Marketplace MUST NOT be configured as an extension source for the React Studio Code-OSS fork because its terms restrict use to designated Visual Studio family products [R1]. Open VSX is a vendor-neutral open registry for VS Code-compatible extensions [R2, R3].

### 54.5. Compatibility and installation

Each extension declares publisher, ID, version, license, API compatibility, Code-OSS base range, React Studio API range, dependencies, capabilities, permissions, activation events, integrity and update channel. Registry presence does not mean compatibility or safety. Extension installation goes through package inspection, dependency resolution, license review, permission display and confirmation.

### 54.6. Extension Host and trust

A local Node.js Extension Host is process-separated but not automatically a full OS sandbox. Extensions that execute local code are treated as trusted executable software. Untrusted extensions may be disabled or restricted to supported non-privileged execution models. Strong isolation requires additional OS-level sandboxing/permissions and must be verified rather than claimed abstractly.

### 54.7. Developer Experience

SDK/CLI, sample extensions, extension development host, manifest validator, test harness, compatibility checker, package signer/integrity tool, contribution point docs, debugging and publish validation are required.

### 54.8. Acceptance

- compatible extension installs/uninstalls through supported registry or VSIX;
- invalid manifest is rejected with clear diagnostics;
- unsupported API usage is reported;
- extension failure does not crash Core Workbench;
- permissions are shown before activation where relevant;
- disable/uninstall disposes contributions and resources;
- rollback restores previous compatible package;
- Open VSX presence does not bypass trust policy.

## 55. Application UX, Settings & Workbench Completeness

**Расширение v3.1:** общая UX-модель, Information Architecture, Design System, UI Component Library, state/interaction contracts и accessibility определены в §§ 92–105. Эти разделы уточняют данную базовую главу, не создавая второй Workbench.

This section defines functional completeness of the application shell and settings and the product-level behavior required from the desktop IDE.

### 55.1. Application functions

Required: main menu/command surface, Welcome/Recent Projects, Open Folder/Workspace, Create Project, Settings, Keyboard Shortcuts, Help/About, Release Notes, Update Manager, Notifications, Session Restore and Recovery Mode.

### 55.2. Settings scopes and precedence

Scopes:

1. Policy (locked enterprise/security policy; highest priority and not overridable by ordinary project settings).
2. Default.
3. User.
4. Settings Profile.
5. Workspace.
6. Folder/Project.
7. Language-specific overlay.
8. Session override, only for keys that explicitly permit it.

The effective value is calculated by the applicable most-specific scope while Policy restrictions remain authoritative. Conflicts and the origin of the winning value must be visible.

### 55.3. Categories

- Application;
- Workbench;
- Code Editor;
- Project & Workspace;
- Toolchain;
- Development Workflow;
- Modules & Extensions;
- Visual Development;
- AI;
- Privacy & Security;
- Localization;
- Accessibility;
- Updates & Diagnostics;
- External Editors;
- Backup & Recovery.

### 55.4. Profiles are separate entities

| Profile | Stores |
|---|---|
| Workbench Layout Profile | Panel positions, editor groups, views and window arrangement. |
| Settings Profile | Settings, themes, keybindings and selected extensions. |
| Project Recipe | Technology composition of a project. |
| Launch Profile | Run/debug configuration. |
| Environment Profile | Non-secret environment values, SDK references and secret vault references. |
| Toolchain Profile | Selected tool versions/paths, compatibility constraints and environment. |

These profile types must not be merged into one generic profile. Secrets are never exported into plain JSON.

### 55.5. Editor settings

Autosave, Hot Exit, Format on Save, Organize Imports, Code Actions on Save, default formatter per language, default editor per file type, file associations, encoding, line endings, whitespace, indentation, tab/space preferences, word wrap, minimap, Sticky Scroll, Inlay Hints, CodeLens, semantic highlighting, suggestions, inline suggestions, snippet settings, cursor settings and accessibility options.

### 55.6. External Editors

Profiles for code, image, SVG, Markdown and other supported file types. Store executable, structured launch args, file/line/column parameters, default associations, process status, file watcher and conflict policy. Changes from an external editor offer Compare / Reload / Keep Buffer and never silently overwrite a dirty internal document.

### 55.7. Module settings

Installed/enabled/disabled modules, adapters, registry sources, update policy, startup activation, permissions, compatibility warnings, resource usage, dependency conflicts and rollback. If a module is required by the current project, the UI must explain the dependency and propose a replacement before disabling it.

## 56. Advanced Code Editor & Navigation

Code-OSS Editor and Language Services are used as the code editing foundation. Do not build a second editor implementation.

### 56.1. Languages and language services

At minimum support syntax/editing for JSX, TSX, JS, TS, CSS, SCSS, HTML, JSON, YAML, Markdown and MDX. Language Services provide IntelliSense, completions, imports, signature help, hover, diagnostics, code actions and navigation. TypeScript/JavaScript use the compatible TypeScript language service. Other languages connect through LSP where available [R4].

### 56.2. Navigation and editing

- Go to Definition / Type Definition;
- Find References;
- Go to Implementation;
- Peek Definition / References;
- Go to Symbol / Line;
- Quick Open;
- breadcrumbs;
- back/forward navigation;
- workspace search, regex and replace with preview;
- multi-cursor and column selection;
- folding and bracket matching;
- rename symbol;
- extract function/component where language tools support it;
- organize imports;
- format document/selection;
- code actions and quick fixes;
- semantic tokens;
- CodeLens;
- Inlay Hints;
- Sticky Scroll;
- minimap and editor display options;
- snippets and user templates;
- inline debug values and test gutter actions where adapters provide them.

### 56.3. Snippet and generator system

Use native Code-OSS snippet infrastructure for placeholder, tabstop, variables and language scopes. Extend with built-in, user, workspace, project and extension snippets. File generators may create components, hooks, tests, styles, documentation and stories from approved project templates. Generators preview files and dependencies before writing.

### 56.4. Search and refactoring

Workspace-wide file/symbol search, regex, replace preview, rename, extract, import organization and source-aware React-specific commands. Any refactor that changes multiple resources must be atomic or expose recovery.

### 56.5. Multi-root

Code workspace supports multiple roots; language services and project references remain correctly scoped. One workspace may contain projects with different framework and package manager versions.

## 57. Debugger, Task Runner & Terminal Operations

### 57.1. Debugger

Use Code-OSS Debugger UI and Debug Adapter Protocol. DAP defines communication between IDE/editor and debug adapter/runtime [R5].

Support:

- Launch / Attach;
- Compound Configurations;
- Pre-launch Tasks;
- Environment Profiles;
- source maps;
- breakpoints and conditional breakpoints;
- logpoints;
- exception breakpoints;
- data breakpoints where supported;
- Call Stack;
- Variables;
- Watch;
- Debug Console;
- step into/over/out;
- pause/continue/restart;
- inline values;
- test debugging;
- debug history where provided.

Debug adapters are technology integrations. Browser, Node, Electron Main/Renderer, Tauri and React Native use appropriate adapters and declare supported configurations.

### 57.2. Task Runner

Tasks include package scripts, build/dev/test/lint/typecheck/format, custom tasks, compound tasks, serial/parallel execution, dependencies, pre/post hooks, cancellation, problem matchers, environment profiles and history. Task Provider integrations may discover tasks and register them with Workbench. Prefer structured ProcessExecution when shell interpretation is unnecessary; shell execution requires correct quoting and trust controls [R6].

### 57.3. Terminal

Use Code-OSS terminal infrastructure: multiple terminals, split, profiles, shell selection, working directory, task integration, session restore and process status. Terminal commands are user-controlled; automation and adapters must use supervised process APIs.

## 58. Git Workflow & Source Control UI

Use Code-OSS SCM/Git foundation; React Studio adds project-aware and visual metadata integrations.

Required:

- multiple repositories;
- status and file changes;
- staged/unstaged;
- stage/unstage file and hunk;
- inline/side-by-side diff;
- three-way merge;
- branches and checkout;
- commit/amend;
- fetch/pull/push;
- stash;
- worktrees;
- commit graph/history;
- blame;
- timeline;
- conflict resolution;
- repository diagnostics.

Additional React Studio capability may map changed files to components, routes, styles, Canvas and Component Diagram. This is a derived view; it must not replace native Git operations or infer unverified component impact.

## 59. Updates, Desktop Integration & Diagnostics

**Расширение v3.1:** Remote Development, Multi-Window sessions, Distribution/Updates, Hardware & OS Matrix и Support Lifecycle дополнительно определены в §§ 83, 90, 91 и 100.

Separate update types:

- React Studio application update;
- Code-OSS upstream base update;
- built-in module update;
- adapter update;
- third-party extension update;
- user project dependency update.

Each update type has its own compatibility check, integrity check, changelog, user consent where required, staged activation and rollback.

Desktop integration includes native file dialogs, drag/drop, OS credential store, notifications, shell profiles, file watchers, file associations, application protocol handlers, multi-monitor recovery, long-path support, filesystem case sensitivity and platform-specific permissions.

Diagnostics include startup, crash, extension host, adapter, process supervisor, project compatibility, update, resource pressure and recovery issues. Support bundles redact secrets and allow review before export.

## 60. Architecture Updates & Package Boundaries

This section supersedes v2 architecture assumptions that require a standalone React Workbench. Product services remain in Clean Architecture layers, while Workbench and base IDE facilities are provided by Code-OSS. React Studio-specific features register as built-in modules or extensions through public contracts.

Required architectural services:

- Core / Domain / Application;
- Contract registry;
- Project System;
- Module Registry / Manager;
- Adapter Registry;
- Capability Engine;
- Permission Broker;
- Process Supervisor;
- Document Session;
- Resource Editor Registry;
- Source Intelligence;
- Safe Source Editing;
- Build Orchestrator;
- Runtime / Preview orchestration;
- Diagnostics;
- Storage / Recovery;
- AI Orchestration.

## 61. Security, Privacy & Trust Model

**Расширение v3.1:** Extension Governance, remote workspace trust, deployment credential boundaries, runtime inspection permissions, telemetry privacy и supply-chain controls определены в §§ 83–89, 101, 103 и 110.

### 61.1. Trust states

- Untrusted Workspace;
- Restricted Workspace;
- Trusted Workspace;
- Managed / Policy-controlled Workspace.

### 61.2. Restricted operations

On untrusted workspace, block or ask for explicit approval before tasks, package scripts, postinstall, build hooks, extension activation with project code, AI writes, shell execution, process launch, network access and native SDK actions.

### 61.3. Extension trust

Record publisher, source, version, package hash, license, API compatibility, requested permissions, known advisories and update history. User consent does not guarantee absolute safety; the product must communicate that executable extensions may run with user permissions unless OS isolation is active.

### 61.4. Import trust

HTML, CSS, JS, SVG, media, templates, archives, themes and packages are untrusted input. Parsing/inspection must not execute imported scripts. Reject path traversal, invalid schemes and dangerous archive paths. Limit file size and decompression. External URLs and remote resources are enumerated before fetching.

### 61.5. Secret management

Use OS Credential Store; project files may only contain references to secrets, never raw secrets. Logs, backups, support bundles, agent context and exported profiles redact credentials.

### 61.6. Telemetry

Telemetry is transparent, minimal, configurable and documented. Source code, tokens and private file contents are not included by default. Crash/support collection exposes the exact data categories to the user.

## 62. Дополнительные критерии функциональной приёмки

| ID | Проверка | Критерий |
|---|---|---|
| AC-IDE-001 | Standalone product | React Studio launches as its own Code-OSS distribution, not embedded VS Code. |
| AC-IDE-002 | Branding | Product identity and legal notices are correct; proprietary Microsoft assets are not copied without rights. |
| AC-IDE-003 | Upstream update | An upstream patch can be rebased/applied with automated build and regression tests. |
| AC-EDITOR-001-02 | Multi-editor | Same resource opens in multiple providers backed by one canonical Document Session. |
| AC-EDITOR-002 | Fragment | Confirmed JSX AST fragment edit produces minimal patch to original file. |
| AC-EDITOR-003 | Stale revision | Stale fragment edit is rejected and requires rebase/reopen. |
| AC-EDITOR-004 | External conflict | External save conflicts are shown; no silent overwrite. |
| AC-MOD-001-02 | Disable built-in | Built-in optional module can be disabled and fully disposed. |
| AC-MOD-002-02 | Remove adapter | Removing adapter does not delete or modify project source. |
| AC-MOD-003 | Layout resilience | Missing module in saved layout does not corrupt other views. |
| AC-PROJ-001-02 | Safe detection | Unknown project is read-only inspected; scripts do not execute. |
| AC-PROJ-002-02 | Lockfile | Conflicting package manager signals cause explicit warning. |
| AC-BUILD-001-02 | Project-local toolchain | Build Adapter prefers project-local tool and respects scripts/config. |
| AC-BUILD-002 | Cancellation | Build/test task cancellation terminates process tree and records status. |
| AC-BUILD-003 | Secrets | Sensitive environment values are not written to logs/reports. |
| AC-EXT-001 | Registry | Open VSX/own Registry integration works without Microsoft Marketplace. |
| AC-EXT-002 | Compatibility | Incompatible extension is blocked or explicitly marked unsupported. |
| AC-SEC-001-02 | Workspace trust | Untrusted project does not auto-run scripts/hooks. |
| AC-AI-001-02 | Permission | Agent cannot execute undeclared/unapproved operations. |
| AC-AI-002 | Patch review | User sees files/diff/risks before write; rollback is available. |
| AC-NATIVE-001 | Native boundary | Native projects use Native Model, not DOM Canvas masquerading as native. |
| AC-REC-001-02 | Recovery | Crash fixture restores dirty documents/workspace safely. |
| AC-COMPAT-001-02 | Certification | Certified adapter has passing fixtures and contract tests. |

## 63. Updated Implementation Order & Release Roadmap

**Расширение v3.1:** roadmap A0–A9 для UI/UX, Runtime Inspection, Migration, Remote Development, Deployment, Extension Governance, Profiler, Multi-Window и Distribution приведён в § 107 и синхронизируется с R0–R9.

The new roadmap is sequential, but contracts are designed earlier than the user-facing feature rollout.

### R0 — Architecture & Code-OSS Foundation

Scope: upstream selection, fork strategy, license/SBOM, product identity, reproducible builds, custom Workbench prototype, public/private API boundary, module/adapter contracts, Document Session proof of concept, source-mapping spike, Permission Broker, Process Supervisor, architecture CI and fixture harness.

Exit gate: standalone React Studio build runs; upstream commit and patches are tracked; one built-in module and one extension register; security model is reviewed; no dependency on VS Code installed on the host.

### R1 — Professional Code Workspace

Scope: editor, Explorer, Search, Quick Open, Editor Groups, tabs, Command Palette, terminal, tasks, Settings, SCM/Git, debugger, language services, Multi-root, notifications, local history and session recovery.

Exit gate: existing React project can be opened, edited, searched, run through user commands, tested and debugged even when visual modules are disabled.

### R2 — Universal Project Platform

Scope: Project Model, Detector, Project Recipes, Template System, Package Manager adapters, Build/Dev Server/Runtime adapters, Build Orchestrator, Process Supervisor, compatibility matrix and initial Project Health. P0 stack: React Web + TypeScript + Vite/Rolldown.

Exit gate: certified P0 project detection, creation, dev, build, preview, diagnostics and safe package manager behavior.

### R3 — Visual React Workspace

Scope: Component Model, Canvas, Preview Instrumentation, Component/DOM Tree, Inspector, CSS, Responsive, Source Mapping, Safe Source Editing, Multi-Selection, Component Diagram, Resource Editor Registry, Fragment Editor and Theme Manager.

Exit gate: user edits a supported component visually and in source; views synchronize; unknown source remains preserved; invalid/stale edits are rejected.

### R4 — Modular Workbench

Scope: Module Manager, Module Lifecycle, dependency resolver, UI contributions, adapter manager, Workbench Profiles, extension compatibility and rollback.

Exit gate: modules/adapters install, enable, disable, update and rollback without Core degradation or project data loss.

### R5 — Professional Project Ecosystem

Scope: Test Explorer, Dependency Explorer, Project Health Center, Monorepo, Component Libraries, Storybook, PWA, Browser Extensions, Asset Manager, Audit Center, HTML Importer, Content Studio, Export, Backups and SEO.

Exit gate: supported multi-project workspace and visual production capabilities pass end-to-end fixture matrix.

### R6 — AI Development Platform

Scope: providers, context, tool registry, permissions, Plan/Agent, Visual AI, patch review, test generation, refactoring, migration and diagnostics analysis.

Exit gate: AI completes a scoped task with policy enforcement, diff approval, tests and rollback records.

### R7 — Framework & Desktop Ecosystem

Scope: Next.js, React Router Framework, TanStack Start, Astro+React, Rsbuild/Rspack, Webpack, Parcel, Electron, Tauri, Browser Extensions and packaging/deployment integrations.

Exit gate: each recipe has adapter version matrix, source/visual capabilities and complete workflows.

### R8 — Mobile Ecosystem

Scope: Capacitor, Expo, React Native, Metro, Android SDK, iOS/Xcode, device preview, Native Component Model/Inspector, native debugging and EAS integration.

Exit gate: each local/cloud build path clearly states host and SDK prerequisites.

### R9 — Additional Native Platforms

Scope: React Native Windows/macOS and additional justified native targets. They must not delay the stable Web/Visual React Core.

Exit gate: native adapter and fixture certification for each target.

## 64. Consolidated Feature Coverage Register

| Product Area | v3 destination | Coverage expectation |
|---|---|---|
| Product vision / roles | 1–4 | Full, adapted to Code-OSS base |
| Workbench / tabs / profiles | 5, 55, 69, 71, 79 | Reuse Code-OSS + custom contributions |
| Project Wizard / lifecycle / Explorer | 6–8, 74 | Full |
| Component Library / Tree / Diagram | 9–10, 13, 68, 78 | Full where adapters certify |
| Canvas / Inspector / styling / data binding | 11–14 | Full/Partial by capability |
| AST / source mapping / Safe Editing | 15, 72, 73 | Full for confirmed mappings only |
| Assets / external tools / diagnostics | 16, 68, 81 | Full for declared tools |
| Framework/build/platform ecosystem | 17–19, 74–78 | Adapter/version specific |
| Python Sidecar | 19, 22, 27 | Full when supported runtime exists |
| AI / Agent | 20, 53, 80 | Permission-gated |
| Architecture / packages / storage | 21–29, 60, 69–80 | Full |
| Engineering / LLM / DoD | 30–46 | Full |
| Acceptance / risks / release | 47–51, 62–64, 82 | Full |
| Localization | 52 | Full |
| Extension platform / RSXS | 54, 80 | Unified with Code-OSS host |
| Code Editor / LSP | 56, 73 | Full IDE basis; language-specific extensions |
| Debugger / Tasks / Terminal | 57, 81 | Adapter-aware |
| Git | 58 | Code-OSS SCM base + visual integration |
| Updates / diagnostics / security | 59, 61, 82 | Full |
| Framework Theme Manager | 67, 75, 76 | Adapter-based |
| Audit / Import / Asset / Animation / Forms / Charts / Media | 68 | Preserved as feature modules |
| CMS / Templates / Export / SEO / Backups / CSS Trace | 68 | Preserved as feature modules/adapters |
| Code-OSS fork/upstream | 69 | New normative foundation |
| Modular lifecycle | 70 | New mandatory subsystem |
| Workbench contribution | 71 | New mandatory subsystem |
| Multi-editor / fragment editor | 72 | New mandatory subsystem |
| Universal Project Model | 74 | New mandatory subsystem |
| Capability certification | 75, 82 | New mandatory subsystem |
| Toolchain adapters / orchestration | 76, 81 | New mandatory subsystem |
| Monorepo/component ecosystem | 78 | New mandatory subsystem |

## 65. Product Invariants — additions v3.0

In addition to Section 2:

- Code-OSS is the sole IDE foundation; no parallel Workbench implementation.
- React Studio may deeply customize its fork, but upstream patches must remain auditable.
- Product shell customization is distinct from a new editor/workbench engine.
- Feature module activation is not the same as package installation or removal.
- Adapter removal never deletes user project dependencies or source.
- Build adapter and real build tool are separate entities.
- Package manager and build system are separate entities.
- Next.js Adapter owns framework-controlled bundling; Turbopack is not treated as an independent generic app type.
- Metro is integrated through React Native/Expo workflows.
- Project Detector never executes project scripts.
- Editor Provider never owns a duplicate canonical copy of text resource content.
- Custom document editors own a versioned document model and correct Save/Undo/Backup behavior.
- External editor changes are explicit conflict events.
- Native and DOM component trees remain distinct.
- Unsupported source semantics remain untouched.

## 66. Appendices: Contracts, Glossary & External References

### 66.1. Module Contract (conceptual)

```ts
interface ModuleDescriptor {
  id: string;
  version: string;
  apiVersion: string;
  kind: 'builtin-feature' | 'installable-pack' | 'extension';
  dependencies: DependencyDescriptor[];
  conflicts?: DependencyDescriptor[];
  capabilities: CapabilityDeclaration[];
  contributions: ContributionDeclaration[];
  permissions: PermissionDeclaration[];
  activation: ActivationCondition[];
}

interface ModuleLifecycle {
  activate(context: ModuleContext): Promise<Disposable>;
  deactivate(reason: DeactivationReason): Promise<void>;
  health(): ModuleHealth;
}
```

### 66.2. Adapter Contract (conceptual)

```ts
interface AdapterDescriptor {
  id: string;
  version: string;
  apiVersion: string;
  adapterKind: string;
  supportedVersions: VersionRange[];
  capabilities: CapabilityDeclaration[];
  requirements: Requirement[];
  permissions: PermissionDeclaration[];
}

interface ProjectAdapter {
  detect(project: ProjectContext): Promise<DetectionResult>;
  validate(project: ProjectContext): Promise<ValidationResult>;
  describeCapabilities(project: ProjectContext): Promise<CapabilitySet>;
  dispose(): Promise<void>;
}
```

### 66.3. Build Adapter Contract (conceptual)

```ts
interface BuildAdapter {
  detect(project: ProjectContext): Promise<DetectionResult>;
  getTasks(project: ProjectContext): Promise<BuildTaskDescriptor[]>;
  createBuildPlan(task: BuildTaskDescriptor, context: BuildContext): Promise<BuildPlan>;
  mapDiagnostics(output: ProcessOutput): Promise<Diagnostic[]>;
  discoverArtifacts(result: ProcessResult): Promise<BuildArtifact[]>;
}
```

### 66.4. Glossary

- **Code-OSS:** Open-source codebase used as the upstream foundation of the VS Code family, distributed under its repository license; not the same as Microsoft's branded VS Code distribution.
- **Workbench:** IDE workspace shell and the core layout/editor/view system.
- **Module:** Product or integration package with a defined lifecycle.
- **Feature Module:** Built-in optional product capability such as Canvas or Asset Manager.
- **Adapter:** Technology integration that detects and orchestrates an external technology.
- **Build Tool:** External executable/library that performs an actual build.
- **Build Orchestrator:** React Studio service coordinating build plans and results.
- **Process Supervisor:** Controlled process manager for external commands.
- **Capability:** Individual operation supported at a declared level.
- **Project Recipe:** Validated combination of Project Type, Framework, Runtime, Build, Platform and other dimensions.
- **Resource:** Canonical logical identity of a project file or document.
- **Document Session:** Single canonical in-memory document state with revision/dirty/undo lifecycle.
- **Editor Provider:** Registered presentation/editor implementation for a resource.
- **Source Mapping:** Mapping from visual/runtime element to source symbol/AST range.
- **Safe Source Editing:** Reviewed, version-aware and transactional modification of source.
- **RSXS:** React Studio Extension Schema/API for product-specific contributions and permissions.
- **Extension Host:** Code-OSS process/runtime executing extensions.
- **Workspace Trust:** User/policy decision determining which project-controlled actions may run.
- **SBOM:** Software Bill of Materials.

### 66.5. Official technical references

The following primary references ground the platform and integration choices. Product release implementation must re-check current versions, licenses and policies.

- [R1] Microsoft, Visual Studio Code FAQ — Code-OSS vs VS Code distribution and Marketplace conditions: https://code.visualstudio.com/docs/supporting/faq
- [R2] Eclipse Foundation, Open VSX project: https://projects.eclipse.org/projects/ecd.openvsx
- [R3] Eclipse Foundation, Open VSX Registry FAQ: https://www.eclipse.org/legal/open-vsx-registry-faq/
- [R4] Language Server Protocol: https://microsoft.github.io/language-server-protocol/
- [R5] Debug Adapter Protocol specification: https://microsoft.github.io/debug-adapter-protocol/
- [R6] Visual Studio Code Task Provider guide: https://code.visualstudio.com/api/extension-guides/task-provider
- [R7] Electron Security: https://www.electronjs.org/docs/latest/tutorial/security
- [R8] Electron Process Model: https://www.electronjs.org/docs/latest/tutorial/process-model
- [R9] Next.js Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- [R10] Next.js Turbopack: https://nextjs.org/docs/app/api-reference/turbopack
- [R11] React Native Environment Setup: https://reactnative.dev/docs/set-up-your-environment
- [R12] Capacitor Documentation: https://capacitorjs.com/docs
- [R13] VS Code Extension API: https://code.visualstudio.com/api/
- [R14] VS Code Custom Editors: https://code.visualstudio.com/api/extension-guides/custom-editors
- [R15] Vite CLI / project scripts / build / preview: https://vite.dev/guide/cli
- [R16] Microsoft, Code-OSS source repository and MIT licensing: https://github.com/microsoft/vscode

---

# ЧАСТЬ VIII. FRAMEWORK THEMES И РАСШИРЕННЫЕ ВИЗУАЛЬНЫЕ ВОЗМОЖНОСТИ

## 67. Framework Theme Manager & Project Theme Import System

### 67.1. Семантика Theme

React Studio MUST различать:

- Application / Workbench Theme — оформление самой IDE;
- Editor Color Theme — подсветка кода;
- Project Framework Theme — реальный CSS bundle конкретного UI framework;
- Project Design Tokens / Theme Variants — дизайн-токены проекта;
- Project Template — целый проект, а не theme.

Этот раздел описывает главным образом Project Framework Theme.

### 67.2. Пользовательский сценарий

Пользователь открывает Framework Settings конкретного target, видит обнаруженные framework/version/current theme, импортирует CSS, получает анализ, license/provenance, warnings и preview, добавляет тему в user library и отдельно применяет её к проекту.

Import to Library и Apply to Project — разные операции. Импорт не меняет активную тему без явного действия пользователя.

### 67.3. Import and analysis

В MVP обязателен CSS import; дальнейшее расширение может использовать `.rstheme` package. Проверяются family/version, selectors, variables, @imports, url(), fonts, images, external references, license/provenance и compatibility. Недостающие ресурсы и неизвестная лицензия показываются без предположений.

Remote resources не загружаются автоматически. Пользователь выбирает, сохранять ли внешние URL, загружать ли конкретные ресурсы или отменить импорт. `file://`, `javascript:` и path traversal запрещаются.

### 67.4. Storage model

- User Theme Library: оригинальный artifact в user data, content hash, metadata.
- Project-installed Theme: реальные CSS/assets в source tree проекта.
- Project Theme Metadata: `.reactstudio/framework-themes.json` либо versioned equivalent.

Project metadata не является runtime dependency. После удаления `.reactstudio` проект должен продолжать использовать CSS, подключённый обычным способом.

### 67.5. Apply workflow

Preview -> Apply -> Save. Apply создаёт draft, формирует Patch Plan, показывает CSS import/order changes, assets и Diff, проверяет revision/hash, применяет multi-file transaction и выполняет диагностику/build smoke test. Ошибка приводит к rollback или явному recovery workflow.

### 67.6. CSS include order

Framework Theme Adapter определяет реальный CSS entry для Vite, Next.js или другого framework. Он MUST не делать слепой replace. При неопределённом entry/order автоматическое применение блокируется и выдаётся actionable diagnostic. Existing project overrides remain intact.

### 67.7. Switching and removal

Theme можно переключить на Default/None или другую совместимую тему без повторного импорта. Неактивная тема может оставаться в user library. Удаление из library не удаляет project-installed copy. Изменённый пользователем CSS не перезаписывается без compare/backup/confirmation.

### 67.8. Export

SHOULD support Export Compiled CSS. Later package format `.rstheme` includes manifest, CSS, assets, license/provenance, README, preview and compatibility metadata. Exported project includes only the selected installed theme and its required assets.

### 67.9. Framework Theme Adapter

Each adapter supports detectTargets, detectFrameworkVersion, analyzeTheme, checkCompatibility, resolveAssets, createInstallPlan, preview, apply, export and rollback. Bootstrap is initial adapter; later adapters depend on demand and certified capabilities.

### 67.10. Acceptance

- Imported CSS is analyzed without executing scripts.
- Incompatible framework version is flagged.
- Apply shows exact file and dependency impact.
- CSS include order is source-aware.
- Project builds on a clean machine without user theme library.
- Removing IDE metadata does not break project.
- User-modified theme files are not silently replaced.

## 68. Product & Engineering Extension: Visual Production Capabilities

All features below are product capabilities adapted to ordinary React projects. No feature may introduce an undisclosed mandatory React Studio runtime. Their implementation follows Module, Adapter, Permission and Safe Editing contracts.

### 68.1. Common principles

- Source code remains authoritative.
- Adapters own framework/vendor-specific behavior.
- Unknown constructs are preserved and marked Partial/Code Only.
- Structural and bulk changes preview exact files/diff and can rollback.
- Generated artifacts are ordinary source/resources or declared dependencies.
- No capability is considered done without a real workflow and security tests.

### 68.2. Project Audit Center

Audit Center aggregates checks for:

- React/HTML structure;
- links and routes;
- accessibility;
- SEO and metadata;
- CSS and design tokens;
- assets and performance;
- dependencies and supply chain;
- responsive behavior;
- framework compatibility;
- security and import warnings.

Every Diagnostic contains ID, rule ID, severity, confidence, explanation, source location, affected resource, suggested fix, auto-fix capability, adapter/source and suppression state. Severity = Error/Warning/Info. Confidence = Confirmed/Probable/Heuristic. Heuristic issues must not be presented as confirmed facts.

Quick Fix uses Safe Source Editing. Unused asset/CSS deletion is blocked when dynamic imports, runtime data or external integration make usage uncertain. Suppression requires reason and optional expiry; security errors cannot be hidden via ordinary suppression.

### 68.3. Website / HTML Importer

Importer accepts one/multiple HTML files, site directories and template folders. It detects linked CSS/JS/fonts/images/SVG/favicon/manifest and local page links. It proposes one of:

- Preserve HTML / Code Only;
- Convert supported markup to JSX;
- Extract repeated regions into React Components;
- Import as static asset/reference if conversion is unsafe.

It may detect likely Bootstrap/Tailwind/Bulma/Foundation/Material patterns but must not add dependencies automatically. It must not execute imported JavaScript. It presents routes, file tree, assets, licenses and dependency changes before Apply. Unknown attributes, scripts and styles are preserved or isolated.

### 68.4. Advanced Asset Manager

Supports images, SVG, icons, fonts, media, metadata, usage map, duplicates, missing assets, optimization, conversion, responsive variants and previews. Originals are preserved by default. Replacement is explicit, reversible and includes output quality/size metrics. SVG/HTML-based formats are sanitized and isolated for preview.

Font Manager supports family/weight/style metadata, local/remote source, license/provenance and fallback stack. No remote font is silently downloaded.

### 68.5. Visual Animation Editor

Animation timeline, keyframes, trigger, duration, delay, easing, direction, iterations, scroll/hover/load triggers where supported, preview and responsive states. Output is normal CSS/JS project code or explicitly declared dependency. Reduced-motion behavior and keyboard-accessible controls are mandatory.

### 68.6. Multi-Selection & Bulk Editing

Multiple selected nodes may be edited only for compatible property contracts. Mixed values are represented explicitly. Incompatible elements are skipped and explained. Bulk changes create one staged transaction with preview, skipped-item report and single Undo/Rollback.

### 68.7. External Editor Integration

Supports code/image/SVG/Markdown profiles, Open In, executable and structured args, path/line/column handoff, file watcher and dirty/conflict states. External save offers Compare / Reload / Keep Buffer. No silent overwrite of unsaved internal changes.

### 68.8. Live / Device Preview

Supports browser preview, local preview and opt-in LAN device preview. LAN mode uses short-lived token, explicit enablement, local binding by default, revoke/stop control and visible address. Public tunnel is never launched without separate confirmation. External preview has no privileged IDE bridge.

### 68.9. Component Catalog, Favorites & Marketplace

Catalog supports built-in/user/workspace/third-party components, search, categories, preview, version, publisher, license, framework, dependencies and compatibility status. Component packages are inspected before installation; registry presence is not a safety guarantee. Favorites and custom collections persist independently of the current project.

### 68.10. Component Annotations & Review Notes

Annotations attach to stable source/component identity where possible and include author, time, content, status and optional location. If mapping becomes stale, annotation is marked unresolved rather than attached to a different node. Annotations are metadata and do not appear in production output by default.

### 68.11. Visual Form Builder

Supports input types text, textarea, number, select, checkbox, radio, date/time, file upload and hidden field; fieldsets, labels, help text, required markers, responsive groups and submit/reset. Validation may use declared schema/adapters such as React Hook Form, Zod or Valibot where compatible. States: idle, submitting, success, validation error, server error and disabled. Accessible associations/focus behavior are mandatory. Generated code remains editable; callbacks are not serialized as opaque JSON.

### 68.12. Visual Chart Builder

Initial types: line, area, bar, stacked bar, pie, doughnut, scatter and radar subject to chart adapter. Data sources: typed arrays, props, local state, CMS collections and API bindings. Inspector controls axes, scale, labels, legend, tooltip, series, colors, grid, formatting and responsive behavior. Charts require accessible text/table fallback. Adapter declares dependencies, compatibility and export limitations.

### 68.13. Interactive Media Components

Component families: image gallery/lightbox; carousel/slider; video/audio embed; responsive embed; tabs/accordion; maps/location embed; scroll-to-top/tracker; preloader; sticky navigation and utility UI. Must have typed props, responsive behavior, keyboard interaction, accessible names, safe external embed policy, explicit provider credentials and license metadata.

### 68.14. Content Studio / Local CMS

Optional local content model, not a remote backend. Collections have stable IDs/schema versions. Field types: text, long text, Markdown/rich text, number, boolean, date/time, URL, image/file reference, slug, enum and relation. Relations: one-to-one, one-to-many, many-to-many with integrity validation. Collection editor supports search/filter/sort/duplicate/validation/bulk operation.

Bindings connect component props/text/images/links to typed content descriptors. Repeater supports filter/sort/pagination/empty states/stable keys. Collection Page Template integrates with router/SSG adapters. Markdown and untrusted rich text are sanitized. Local CMS must not imply multi-user production persistence or a backend database.

### 68.15. Template Gallery & Template Management

Templates for applications, routes/pages, sections and component groups. Metadata includes author/publisher, version, license, framework, tools, package manager, dependencies and support status. Preview file tree and dependency changes before create. User templates exclude secrets, build output, caches and private paths by default. Updates are explicit diff-based migrations.

### 68.16. Custom Export Profiles

Profile declares target adapter, build mode, output directory, minification, source maps, asset hashing, CDN/local dependencies, environment, base path and clean-output policy. Custom selection includes files/assets/routes/changed files/exclusions with dependency closure where adapter can compute it. Export preview lists emitted, omitted, transformed and copied files. Output must be deterministic and verified by build/smoke hooks.

React Studio must not promise standalone HTML when a client-side React app requires runtime bundles, routing or server rendering.

### 68.17. Export Automation Hooks

Pre/post-export hooks declare executable, args[], cwd, input/output schema, environment allowlist, timeout, cancellation, permission class and expected file effects. Default is no shell. First execution and policy changes require user review. Logs redact secrets. Failure must not corrupt project source. CI-mode execution uses a separate trust policy.

### 68.18. SEO & Web Quality Toolkit

Route-aware metadata: title, description, canonical, locale, robots, OG/social metadata, favicon, manifest, PWA, Schema.org JSON-LD, sitemap, robots.txt and hreflang where real localized routes exist. Adapter must disclose if a client-only SPA lacks server-rendered metadata output. No automatic false promise of SSR/SEO behavior.

### 68.19. Backup Manager UI & Snapshot Policy

Configurable interval, retention, destination, per-project enable/disable and manual backup. Scopes include project files, selected folders/files, React Studio metadata and content collections; secrets excluded by default. Restore supports full/selected/new-directory restore, preview, integrity check, pre-restore snapshot and rollback. Large caches/node_modules/dist may be excluded with visible report.

### 68.20. CSS Rule Trace & Responsive UX

Show matched selectors, exact source file/line, origin, specificity, cascade layer, media/container query, overridden declarations and inherited values when trace is reliable. Computed styles and authored declarations are separate. Dynamic rules are labeled. Active breakpoint indicator and viewport comparison reveal overflow/layout issues. Flex/Grid overlays are provided where browser instrumentation supports them.

### 68.21. Architecture integration and boundaries

Audit, importer, assets, animation, forms, charts, media, CMS, export, SEO, backups and CSS Rule Trace are feature modules or adapter-backed capabilities. They reuse Asset, Runtime, Diagnostics, Process, Safe Editing and Extension services. They must not create direct dependencies on Electron internals or private Workbench APIs.

### 68.22. Security, privacy, licensing and data integrity

All imported content is untrusted. Parse separately from execution. Enumerate external URLs, fonts, iframe origins, CSS @import/url resources and media providers. Apply path canonicalization, archive traversal checks, decompression/file limits, symlink policy and duplicate path checks. Sanitization does not replace sandboxing. License/provenance is preserved. LAN preview is opt-in. Rich text is sanitized. Secrets are excluded from backups.

### 68.23. Non-functional requirements

- Heavy audit/import/asset/backup jobs are async/cancellable and report progress.
- Large lists use pagination/virtualization.
- Multi-file operations are transactional or provide explicit partial-recovery.
- Comments, formatting and unknown syntax are preserved.
- Visual controls are keyboard accessible.
- Exported content is portable without hidden local cache.
- Jobs include correlation ID, duration, safe logs and diagnostics.
- Every adapter publishes tested versions, limits and flags.

### 68.24. Acceptance cases

The following IDs remain mandatory and link to fixtures/E2E tests:

| ID | Scenario | Acceptance |
|---|---|---|
| AC-068-001 | Project Audit Center | Categorized diagnostics with confidence/source navigation; no destructive auto-fix. |
| AC-068-002 | Audit Quick Fix | Exact diff, transactional apply, Undo. |
| AC-068-003 | HTML Import | Multi-page assets and file tree discovered. |
| AC-068-004 | JSX Conversion | Supported markup parses/typechecks; unsupported constructs preserved. |
| AC-068-005 | Asset Optimization | Preview/metrics; originals retained unless replacement confirmed. |
| AC-068-006 | Font Manager | Font metadata, fallback and license/source preserved. |
| AC-068-007 | Animation Editor | Normal project CSS/JS output; reduced-motion behavior. |
| AC-068-008 | Multi-Selection | Compatible nodes only; one reversible transaction. |
| AC-068-009 | External Editor | Save detection and Compare/Reload/Keep resolution. |
| AC-068-010 | Live Preview | Local/LAN mode permissioned, revocable and secured. |
| AC-068-011 | Component Catalog | Component installs with metadata/license/dependency check. |
| AC-068-012 | Annotations | Stable mapping or unresolved state; excluded from production. |
| AC-068-013 | Form Builder | Typed schema and validation/submission/error states. |
| AC-068-014 | Chart Builder | Typed data and accessible text/table fallback. |
| AC-068-015 | Media Components | Responsive, keyboard accessible and safe embeds. |
| AC-068-016 | Content Studio | Schema, items, relations and import/export round-trip. |
| AC-068-017 | CMS Page Generation | Route/SSG adapter generates correct URLs. |
| AC-068-018 | Template Gallery | Preview and create without overwrite; dependencies shown. |
| AC-068-019 | Export Profile | Deterministic artifacts and emitted/omitted report. |
| AC-068-020 | Export Hooks | Permission, timeout and cancellation; no source corruption. |
| AC-068-021 | SEO Toolkit | Metadata/sitemap follow adapter routes and disclose limitations. |
| AC-068-022 | Backup Manager | Full/partial restore to safe target and integrity check. |
| AC-068-023 | CSS Rule Trace | Matched/overridden rules link to source where confidence permits. |
| AC-068-024 | Breakpoint UX | Active media/container conditions and viewport comparison. |
| AC-068-025 | Portability | Clean machine builds theme/assets without Studio cache. |
| AC-068-026 | Security | Malicious archive paths, unsafe SVG/HTML, scripts and URLs rejected/isolated. |
| AC-068-027 | License Metadata | Import/export preserves attribution and flags unknown redistribution rights. |

### 68.25. Implementation priority for visual-production capabilities

- P0: contracts, AST/Safe Editing, asset metadata, audit diagnostic model, import preview, export contracts.
- P1: Audit Center, HTML Import MVP, Asset Manager, External Editor, Live Preview, Multi-Selection, CSS Rule Trace, Backup Manager, SEO baseline, Template Gallery.
- P1 interaction: Animation Editor and initial Media Components after CSS/source mapping/accessibility baseline.
- P2 authoring: Form Builder, Chart Builder, annotations, expanded component catalog, custom export profiles.
- P2 content: CMS, collection pages, export hooks and template sharing.
- P3 ecosystem: remote community catalogs, advanced marketplace and collaboration.

### 68.26. Cross-reference rule

All AC-068 cases are release gates for their feature flags. Sections 67–68 remain part of the product model and are integrated through new module/adapter contracts rather than dropped or duplicated in Core.

### 68.27. Visual product invariants

- Audit uses confidence and source mapping.
- Import does not execute imported JS.
- Asset optimization preserves originals by default.
- Animation/forms/charts/media emit ordinary code/resources or declared dependencies.
- Multi-selection is transactional.
- External editor and hooks use Process Supervisor.
- LAN preview is opt-in and revocable.
- Annotations are metadata, excluded from production output.
- Export is framework-correct.
- Backup excludes credentials and supports safe restore.
- CSS Rule Trace distinguishes computed and authored styles.
- No hidden proprietary runtime dependency.
- Third-party packages/templates/assets/imports are untrusted until validated.

---

# ЧАСТЬ IX. АРХИТЕКТУРНАЯ МОДЕРНИЗАЦИЯ v3.0

## 69. Code-OSS Platform Foundation & Product Integration

### 69.1. Нормативное решение

React Studio MUST поставляться как самостоятельная поддерживаемая дистрибуция Code-OSS, собранная из исходного репозитория Code-OSS с продуктовой идентичностью React Studio. Code-OSS является платформой приложения и базовой реализацией Workbench. Репозиторий Code-OSS распространяется под MIT, тогда как официальная дистрибуция Visual Studio Code включает отдельные компоненты и условия Microsoft [R16]. React Studio MUST NOT запускать Code-OSS как вложенное приложение внутри второй собственной Electron-оболочки.

React Studio MUST NOT строить самостоятельную полноценную IDE вокруг отдельно встроенного Monaco Editor. Monaco остаётся редакторским движком внутри Code-OSS, но не является заменой всей IDE-платформы.

Code-OSS и Microsoft Visual Studio Code — не взаимозаменяемые названия. React Studio использует открытую кодовую базу Code-OSS и формирует собственную сборку; она не должна включать закрытые компоненты или сервисы официальной сборки VS Code без отдельного правового основания [R1].

### 69.2. Разделение ответственности

| Область | Владелец ответственности |
|---|---|
| Desktop runtime, базовый Workbench, Editor Groups, встроенный текстовый редактор | Code-OSS Foundation |
| Базовые команды, настройки платформы, терминал, задачи, SCM и инфраструктура отладки | Code-OSS Foundation |
| Project Model, Project Recipes, Project Detector | React Studio Core |
| Module Registry, Adapter Registry, Capability Engine | React Studio Core |
| Component Model, Canvas, Inspector, Source Intelligence | React Studio Product Platform |
| Визуальные редакторы, Asset Manager, Theme Manager, Audit и специализированные инструменты | React Studio Feature Modules |
| Framework/Build/Runtime/Test/Debug/Platform integrations | Adapter Ecosystem |
| Внешние расширения | Code-OSS Extension Host при соблюдении React Studio policy |
| Внешние процессы проектов и инструменты | Process Supervisor |

React Studio Domain и Application layers MUST оставаться независимыми от внутренних классов Code-OSS, React renderer, Electron APIs и конкретных сторонних инструментов. Интеграция с Code-OSS размещается в отдельном Infrastructure/Workbench Integration layer.

### 69.3. Допустимые уровни кастомизации Code-OSS

React Studio использует три уровня кастомизации.

1. **Штатные API и точки расширения.** Команды, меню, views, activity contributions, editor providers, language integrations и task/debug providers. Также используются документированные settings, themes и иные extension contributions.
2. **Custom Editors и Webviews.** Специализированные поверхности для Canvas, Component Diagram, Animation Editor, Form Builder, Chart Builder и других инструментов, которым действительно нужен собственный визуальный runtime. Для текстового файла по возможности применяется общий TextDocument/Code-OSS model, а не независимая копия.
3. **Контролируемый fork Workbench.** Для собственной композиции Application Shell, изменения базовой навигации, системных областей, продуктовых layout primitives и иных изменений, недоступных через публичный API, React Studio может менять исходный код собственного Code-OSS fork.

Обычные расширения MUST NOT модифицировать внутренний DOM/CSS Workbench через неофициальные runtime-инъекции, monkey-patching или поиск нестабильных селекторов. Если изменение является фундаментальной частью продукта, оно реализуется контролируемым патчем собственного fork и сопровождается ADR, тестами и записью в Upstream Patch Register.

React Studio MAY полностью менять визуальную идентичность и композицию собственного Workbench. Это не означает переписывание Workbench с нуля: качественные механизмы платформы сохраняются, а продуктовые изменения ограничиваются необходимыми областями.

### 69.4. Upstream и стратегия fork

Для каждого релиза React Studio MUST фиксировать точный upstream commit/tag Code-OSS, Node/Electron toolchain, patches, dependencies, build environment и generated artifacts.

Обязательные правила:

- upstream source и собственные изменения должны быть логически разделены;
- каждый собственный патч имеет владельца, цель, область влияния, тесты и причину невозможности использовать публичный API;
- собственные изменения должны быть минимальными и по возможности изолированными;
- внутренние API Code-OSS не объявляются стабильным публичным API React Studio;
- upstream security fixes анализируются вне обычного планового цикла;
- плановая оценка upstream-релизов проводится регулярно; ориентир для планового обновления — каждые 1–2 месяца, если тесты и риски позволяют;
- перед обновлением создаётся baseline, выполняется rebase/merge, regression suite и проверка extensions/adapters;
- неудачное обновление не должно незаметно попадать в стабильный канал;
- поддерживается rollback на предыдущую проверенную сборку.

Обязателен Upstream Integration Policy, содержащий branch strategy, patch ownership, version pinning, merge procedure, security update procedure, compatibility tests, release notes и порядок удаления устаревших патчей.

### 69.5. Product identity, branding и независимость

Собственная сборка MUST иметь собственные application name, product identifier, executable identity, icons, update channel, settings namespace, product configuration, default extensions, registry endpoints, telemetry policy и release metadata.

React Studio MUST clearly identify itself as an independent product based on Code-OSS. Нельзя заявлять, что продукт является официальной сборкой Microsoft Visual Studio Code или поддерживается Microsoft.

Product configuration MUST explicitly control:

- имя и идентификаторы приложения;
- branding и ресурсы;
- встроенные расширения и defaults;
- каталог расширений;
- update endpoints и каналы;
- telemetry defaults и privacy policy;
- crash reporting;
- settings sync и cloud features, если они вообще включаются;
- external URL handling;
- product release metadata.

Функции, требующие закрытых сервисов Microsoft, не должны молча активироваться в собственной дистрибуции. Каждая внешняя интеграция должна иметь понятное основание, лицензионную проверку и отдельное пользовательское согласие, когда это требуется.

### 69.6. Лицензии, SBOM и notices

Перед первым публичным выпуском MUST быть выполнен legal/license review Code-OSS, его зависимостей, встроенных расширений, сторонних библиотек, шрифтов, иконок, тем, шаблонов и assets.

Для каждого релиза MUST формироваться:

- Software Bill of Materials (SBOM);
- список прямых и транзитивных зависимостей;
- лицензии и обязательные notices;
- сведения об upstream provenance;
- перечень собственных патчей;
- список third-party bundled extensions;
- vulnerability/advisory report;
- release manifest.

MIT-лицензия исходной кодовой базы не отменяет обязанности проверять лицензии каждого включённого компонента и товарные знаки. Применение названий и брендинга Microsoft/Visual Studio должно пройти отдельную юридическую проверку [R1].

### 69.7. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-OSS-001 | Продукт собирается как самостоятельная дистрибуция Code-OSS и не запускает вторую IDE-оболочку поверх него. |
| AC-OSS-002 | Release manifest фиксирует upstream revision, toolchain и собственные patches. |
| AC-OSS-003 | Собственный branding и product configuration отделены от исходных настроек upstream. |
| AC-OSS-004 | Ни одна функция не зависит от закрытого сервиса Microsoft без отдельного решения и законного основания. |
| AC-OSS-005 | Все собственные изменения Workbench имеют tests, owner и Upstream Patch Register entry. |
| AC-OSS-006 | CI строит продукт из чистого checkout и повторяемого build environment. |
| AC-OSS-007 | SBOM, лицензии и third-party notices формируются для каждого релиза. |
| AC-OSS-008 | Обновление upstream проходит regression/compatibility suite и имеет rollback. |

## 70. Modular Core Architecture & Module Lifecycle

### 70.1. Четыре уровня модульности

React Studio MUST использовать четыре разных уровня, а не одну универсальную сущность «плагин».

| Уровень | Состав | Управление |
|---|---|---|
| Core Platform | Code-OSS Foundation, React Studio Core contracts, storage, security, базовый editor, project opening, command/process foundations | Не удаляется пользователем; минимальные функции должны оставаться работоспособными |
| Built-in Feature Modules | Canvas, Inspector, Component Diagram, Asset Manager, Audit Center, Theme Manager, Animation, AI и другие функции продукта | Поставляются вместе с продуктом; могут включаться/отключаться и скрывать собственные contributions |
| Installable Platform & Toolchain Adapter Packs | Framework, Build, Runtime, Package Manager, Test, Debug, Platform, Export и прочие адаптеры | Установка, версия, enable/disable, update, rollback и removal |
| Third-party Extensions | Совместимые расширения Code-OSS и React Studio-specific contributions | Управляются Extension Host и React Studio trust/compatibility policy |

IDE Foundation должна оставаться работоспособной при отключении всех необязательных модулей. Пользователь должен иметь возможность оставить минимальный Code Workspace, Explorer, Terminal, Tasks, Git/SCM и поддерживаемую языковую инфраструктуру.

### 70.2. Терминология и ответственность

- **Module** — пакет с ограниченной ответственностью и собственным lifecycle.
- **Built-in Feature Module** — поставляемая часть React Studio, включение которой необязательно.
- **Adapter** — модуль интеграции с внешней технологией или системой.
- **Capability** — конкретное действие или функция, которые доступны при определённой комбинации адаптеров и версий.
- **Extension** — устанавливаемый код/пакет, работающий через Extension Host и разрешённые contribution contracts.
- **UI Contribution** — зарегистрированная команда, view, panel, editor, menu item или status contribution; она не является самостоятельным модулем.
- **Toolchain** — внешний исполняемый инструмент, библиотека или SDK, реально выполняющий операцию.

Не допускается превращать каждый React UI component, кнопку, поле Inspector или отдельную панель в независимый installable extension. Граница модуля определяется самостоятельной ответственностью, владением данными, lifecycle, зависимостями и тестированием.

### 70.3. Module manifest

Каждый модуль MUST иметь versioned manifest с полями:

- stable ID, publisher, name, version;
- module kind и entry point;
- module API и минимальный/максимальный диапазон React Studio API;
- совместимые версии Code-OSS base;
- зависимости и конфликты;
- предоставляемые capabilities;
- UI/command/editor contributions;
- permissions;
- activation conditions;
- storage/data ownership;
- operating system и architecture constraints;
- integrity/provenance/license metadata;
- update channel;
- resource expectations;
- migration и rollback metadata.

Манифест валидируется до установки/активации. Отсутствующие или неизвестные обязательные поля не могут молча трактоваться как разрешение на доступ.

### 70.4. Lifecycle

Нормативная последовательность:

`Discovered -> Validated -> Dependency Resolution -> Installed -> Enabled -> Activating -> Active -> Deactivating -> Disabled`.

Дополнительные состояния: `Update Pending`, `Updating`, `Rollback`, `Failed`, `Quarantined`, `Incompatible`, `Blocked by Policy`.

До активации система проверяет:

1. schema и signature/integrity;
2. API compatibility;
3. зависимости и конфликтующие версии;
4. требуемые capabilities;
5. permissions и trust state;
6. platform/architecture compatibility;
7. наличие внешних инструментов/SDK, если они обязательны.

Активация регистрирует сервисы, команды и UI contributions через версионированные контракты. Деактивация отменяет задачи и подписки, освобождает ресурсы и завершает принадлежащие модулю процессы. Она удаляет временные UI contributions, сохраняя пользовательские настройки и данные.

### 70.5. Dependency resolution и конфликты

Resolver MUST проверять граф зависимостей, версии, циклические зависимости, конфликты, несовместимые API и отсутствие обязательного capability. Нельзя активировать модуль с неразрешённым обязательным конфликтом.

При попытке отключить adapter/module, необходимый открытому проекту или текущей операции, система показывает причинно-следственную связь и альтернативы. Удаление не должно автоматически менять исходники проекта или удалять зависимости из package manifest.

### 70.6. Отказоустойчивость

Ошибка одного Feature Module или стороннего Extension не должна завершать Core Workbench. Предусмотреть activation timeout, cancellation, crash reporting, quarantine, restart policy, resource monitoring и возможность запуска в Recovery/Degraded Mode.

После ошибки модуль не должен бесконечно повторять активацию. Пользовательские данные, редакторские документы и layout state сохраняются. Отсутствующие contributions отображаются как недоступные; остальные области остаются работоспособными.

### 70.7. Модель хранения и ресурсов

Модуль владеет только документированными областями данных. Запрещены скрытые записи в чужие каталоги и прямое изменение внутреннего состояния другого модуля.

Каждый модуль должен декларировать ожидаемое CPU/memory/process footprint и иметь диагностируемые лимиты. Тяжёлые операции выносятся в supervised processes/workers, если это оправдано их ресурсной нагрузкой или уровнем доверия.

### 70.8. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-MOD-001-03 | Built-in Feature Module можно включить и отключить без потери его пользовательских данных. |
| AC-MOD-002-03 | Installable Extension Pack устанавливается, обновляется, отключается и удаляется отдельно от Core. |
| AC-MOD-003-02 | Зависимости, API version и permissions проверяются до активации. |
| AC-MOD-004 | Отключение удаляет все UI/command contributions и завершает принадлежащие процессы/подписки. |
| AC-MOD-005 | Ошибка модуля не блокирует IDE и приводит к диагностируемому Failed/Quarantined state. |
| AC-MOD-006 | Layout Profile восстанавливается при отсутствии модуля и сохраняет остальные панели. |
| AC-MOD-007 | Update и rollback не повреждают user data и проект. |
| AC-MOD-008 | Core Platform нельзя удалить пользовательским действием. |
| AC-MOD-009 | При удалении adapter проект остаётся открываемым и редактируемым в Code-only fallback. |

## 71. Composable Workbench & UI Contribution Model

### 71.1. Принцип

React Studio использует Workbench Code-OSS как основу и создаёт собственную продуктовую композицию. Собственный внешний вид и расположение элементов разрешены, но базовая инфраструктура вкладок, редакторских групп, команд, панелей, окон и lifecycle не должна дублироваться параллельной системой.

Продуктовый интерфейс может быть существенно отличен от интерфейса VS Code. Изменения, доступные через штатные contributions, реализуются через API; фундаментальные изменения оболочки реализуются в контролируемом fork согласно Section 69.

### 71.2. Базовые области

Workbench должен поддерживать и интегрировать:

- Activity/Workspace Navigation;
- Primary и Secondary Sidebar;
- Project Explorer и специализированные project views;
- центральную Editor Area с Editor Groups;
- Canvas, Source Editor, Diagram, Preview и Custom Editors;
- Inspector и contextual tools;
- Bottom Panel: Terminal, Problems, Output, Debug Console, Tests, Build/Tasks;
- Command Palette и глобальную навигацию;
- Status Bar;
- Notifications и progress;
- системные меню, shortcuts и command surfaces.

Список областей является логической моделью. Точная реализация может использовать существующие Workbench primitives, штатные API и контролируемые patches, но не отдельный второй docking/window manager.

### 71.3. UI Contribution Contract

Feature Module/Extension может декларировать:

- view containers/views;
- commands и keybindings;
- menus/context menus;
- editor providers;
- activity/status contributions;
- settings schema;
- walkthrough/help contributions;
- custom themes/icons;
- task/test/debug providers;
- React Studio-specific contribution points.

Каждая contribution должна иметь stable ID, owner module, visibility condition, activation dependency, disposal behavior, API version и accessibility metadata. Удалённая contribution не должна оставлять orphan references в layout.

### 71.4. Custom UI и WebViews

React применяется внутри визуальных редакторов и специальных поверхностей там, где это оправдано. Обычные настройки, списки, формы, команды и общие инструменты по возможности используют платформенные views и controls.

WebView MUST использоваться только при необходимости независимой визуальной поверхности. WebView должен иметь restrictive CSP, минимальные разрешения, typed message schema, origin/sender validation, explicit navigation policy, ограниченный доступ к файловой системе и отсутствие прямого Node/Electron privilege.

Запрещено использовать WebView как универсальную замену каждой панели Workbench. Количество одновременно активных тяжёлых WebViews контролируется; при неактивности возможна suspension/disposal с корректным восстановлением состояния.

### 71.5. Layout Profiles

Встроенные Layout Profiles:

- General Development;
- Visual React Development;
- Code Development;
- Desktop Development;
- Mobile Development;
- Component Library;
- AI Development;
- Review & Testing.

Пользователь может создавать, сохранять, переименовывать, дублировать, удалять, импортировать и экспортировать профили. Профиль может сохранять расположение панелей, видимость инструментов, группы редакторов, активные вкладки и настройки представлений. Он не должен хранить секреты.

### 71.6. Различие профилей

Workbench Layout Profile описывает только композицию Workbench. Settings Profile хранит настройки, темы, keybindings и выбранные extensions. Project Recipe задаёт технологическую композицию проекта. Launch Profile определяет запуск и отладку. Environment/Toolchain Profiles описывают окружение и версии инструментов. Эти сущности не объединяются в один общий объект.

### 71.7. Restore и отсутствие модулей

Если layout ссылается на view удалённого или отключённого модуля, Workbench восстанавливает остальные элементы и показывает недоступный view как восстановимое состояние. После повторной установки модуль может вернуть свою панель без изменения остальных настроек.

### 71.8. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-WB-001 | React Studio использует Workbench infrastructure Code-OSS, а не дублирует вкладки/docking. |
| AC-WB-002 | Product branding и shell composition отличаются от upstream там, где это предусмотрено fork. |
| AC-WB-003 | View/command/menu contributions регистрируются через versioned contracts. |
| AC-WB-004 | Пользователь может сохранять и восстанавливать Layout Profiles. |
| AC-WB-005 | Отсутствующий модуль не ломает layout и не скрывает остальные views. |
| AC-WB-006 | WebViews изолированы, ограничены CSP и не получают unrestricted Node/Electron access. |
| AC-WB-007 | Все основные области доступны с клавиатуры и имеют понятные состояния загрузки/ошибки/пустого результата. |

## 72. Multi-Editor Architecture & Resource Editor Registry

### 72.1. Назначение

React Studio MUST поддерживать несколько специализированных представлений одного файла, логического ресурса, React-компонента или точного AST/source fragment. Механизм называется **Resource Editor Registry / Editor Provider Architecture**.

Основная модель: **One Resource -> One Canonical Document Session -> Multiple Editor Views**.

### 72.2. Разделение сущностей

Нельзя смешивать:

1. Physical File — файл на диске.
2. Logical Resource — идентичность ресурса в проекте.
3. Document Session — каноническое текущее состояние документа.
4. Editor Provider — механизм представления/редактирования ресурса.
5. Editor View — конкретный экземпляр открытого представления.
6. View State — локальное состояние представления: selection, cursor, scroll, zoom, viewport, active tool.

Resource identity должна включать canonical URI, resource type/MIME, project/workspace context, provider context и стабильный resource ID, где он существует. Document Session хранит canonical revision/version, content model, dirty/conflict state, undo/redo state, save target и lifecycle.

### 72.3. Editor Provider Registry

Каждый Editor Provider объявляет:

- stable provider ID и version;
- поддерживаемые resource types, MIME types, extensions и context predicates;
- read/write capabilities;
- supported document model;
- default/priority recommendation;
- supported operations: Save, Save As, Revert, Undo, Redo, Backup, Hot Exit;
- multi-view support;
- source mapping requirements;
- platform/API compatibility;
- dependencies и permissions.

Registry выбирает доступные Providers по соответствию ресурсу, capability, совместимости и пользовательскому приоритету. Не допускается показывать редактор как writable, если он фактически умеет только preview/read-only.

### 72.4. Open With и associations

Для ресурса доступна команда `Open With`. Пользователь может:

- выбрать Source Code Editor;
- выбрать Visual Component Editor;
- открыть Props & Styles;
- открыть CSS Rule Editor;
- открыть Component Diagram;
- открыть Diff/Merge;
- открыть Runtime Preview;
- открыть Fragment Editor;
- открыть External Editor;
- установить редактор по умолчанию для типа/паттерна ресурса;
- временно открыть другим редактором;
- открыть сбоку/справа или в другом Editor Group;
- быстро переключить provider;
- повторно открыть предыдущим provider.

Настройки включают Default Editor per File Type, Editor Associations, Provider Priority, Quick Editor Switch, Preview/Pinned, Open Side by Side, Open to the Right и Reopen with Previous Editor.

### 72.5. Первоначальный каталог Providers

| Editor Provider | Ресурс / назначение |
|---|---|
| Source Code Editor | TSX, JSX, TS, JS, CSS, SCSS, HTML и прочие текстовые файлы |
| Visual Component Editor | Визуальное представление React-компонента |
| Component Fragment Editor | Точный JSX/AST/source-range fragment |
| Props & Styles Editor | Props, variants, slots, layout и styles конкретного компонента |
| CSS Rule Editor | CSS rules, declarations, cascade и source trace |
| JSON/YAML/Markdown Editor | Общий Code-OSS Text Editor + Language Services |
| SVG Editor | Исходный SVG и безопасное визуальное preview |
| Image Editor / Preview | Изображения и поддерживаемые transformations |
| Animation Editor | Анимационные resources проекта |
| Form Editor | Формы и схемы |
| Chart Editor | Конфигурации графиков |
| Diff/Merge Editor | Inline, side-by-side, three-way changes |
| Diagram Editor | Component Diagram и другие графы |
| Runtime Preview | Preview ресурса/компонента в фактическом runtime |
| External Editor Provider | Внешнее desktop-приложение |

Не каждому формату требуется отдельное редакторское ядро. JSON, YAML, Markdown, TSX, JS и CSS используют общую текстовую инфраструктуру Code-OSS и соответствующие language services. Отдельный Custom Editor provider нужен только для специализированной визуальной обработки.

### 72.6. Fragment Editor и AST identity

`Open JSX Fragment` / `Open Source Fragment` MUST открывать реальный фрагмент исходного документа, а не независимую копию JSX. Fragment descriptor должен ссылаться на canonical resource, AST node/symbol identity, source range, document revision и mapping confidence.

Операция открытия:

1. определить исходный resource;
2. идентифицировать компонент или AST node;
3. вычислить точный source range;
4. проверить current document revision;
5. открыть editor view в контексте всего документа с фокусом/выделением фрагмента;
6. сохранить ссылку для перехода к полному исходнику.

Если идентичность или mapping неоднозначны, provider обязан перейти в Read-only/Code-only режим. Система не может записывать изменения на основании эвристически выбранного узла.

### 72.7. Safe Fragment Editing

Каждое fragment-edit проходит:

1. Identification — resource, symbol, AST node и source range.
2. Revision Check — актуальная revision/hash документа и внешнего файла.
3. Edit Plan — ограниченная структура изменений.
4. Diff Preview — точный перечень изменяемых строк/узлов/файлов.
5. Validation — parsing, syntax, typecheck и adapter validation, когда применимо.
6. Apply — минимальный source patch.
7. Synchronization — обновление всех связанных views и indexes.
8. Undo/Rollback — восстановление целостного состояния.

Patch должен сохранять неизвестный синтаксис, комментарии, formatting и соседние конструкции настолько, насколько это обеспечивает parser/printer. Запрещено перегенерировать весь файл без необходимости и терять пользовательские конструкции.

### 72.8. Shared document lifecycle

Все view одного текстового ресурса используют общий канонический документный механизм Code-OSS. Для специальных нетекстовых ресурсов Document Provider реализует canonical model и синхронизацию представлений.

Каждый writable custom editor обязан поддерживать Save, Dirty State, Undo/Redo, Revert, Backup, Hot Exit, Save As (где применимо), Autosave policy и External File Changes. Несколько открытых views должны отображать одну revision и одно состояние сохранения. View state остаётся независимым.

### 72.9. External Editor Integration

Внешние редакторы поддерживают профили для code/image/SVG/Markdown и любых приложений с известным способом передачи параметров. Профиль содержит executable path, structured arguments, placeholder validation, file/line/column handoff, working directory и optional environment.

File watcher обнаруживает внешний save/change/delete/rename. Если внутренний документ чистый, допускается безопасная синхронизация; если он dirty, система предлагает `Compare`, `Reload`, `Keep Buffer` или merge. Нельзя автоматически перезаписывать несохранённый документ.

### 72.10. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-EDITOR-001-03 | Один TSX resource открывается одновременно в Source и Visual Editor. |
| AC-EDITOR-002-02 | Изменения одного представления обновляют остальные представления той же Document Session. |
| AC-EDITOR-003-02 | Open With показывает только совместимые providers и отображает их capabilities. |
| AC-EDITOR-004-02 | Один компонент открывается по подтверждённому source mapping. |
| AC-EDITOR-005 | Fragment Editor изменяет AST/source range исходного документа, а не копию кода. |
| AC-EDITOR-006 | Устаревшая revision вызывает conflict/rebase/review, а не silent overwrite. |
| AC-EDITOR-007 | Undo/Redo согласован между view одной сессии. |
| AC-EDITOR-008 | Каждый custom editor корректно реализует свои Save/Dirty/Backup/Hot Exit obligations. |
| AC-EDITOR-009 | External file changes выявляются и разрешаются явно. |
| AC-EDITOR-010 | При неуверенном mapping запись блокируется, но Code Editor остаётся доступным. |

## 73. Professional Code Workspace

### 73.1. Основа

Code Workspace MUST использовать Code-OSS Workbench, встроенный Editor/Monaco, TypeScript/JavaScript Language Service, LSP client и Debug Adapter integration. React Studio MUST NOT создавать собственный альтернативный редактор, собственные вкладки или отдельный поисковый движок поверх уже имеющихся функций без доказанной необходимости.

### 73.2. Языки и интеллектуальные функции

Базовые language modes: JSX, TSX, JS, TS, CSS, SCSS, HTML, JSON, YAML, Markdown, MDX, XML, SVG и распространённые конфигурационные форматы. Дополнительные языки подключаются через extensions и Language Server Protocol [R4, R13].

Для JavaScript/TypeScript требуется реальное понимание проекта: tsconfig, project references, imports, path aliases, JSX/TSX, types/declarations, package exports, module resolution, diagnostics и workspace boundaries.

Обязательная функциональность:

- Syntax Highlighting и Semantic Tokens;
- Completion, IntelliSense, auto-import, Signature Help, Hover;
- Go to Definition/Type Definition/Implementation/References;
- Peek Definition и Peek References;
- Go to Symbol, Go to Line, Quick Open и breadcrumbs;
- workspace/file/symbol search, regex, Replace Preview и Replace All;
- Rename Symbol, Refactoring, Code Actions и Quick Fix;
- Format Document/Selection, Format on Save, Organize Imports;
- Multi-Cursor, Column Selection, line operations, folding, bracket matching;
- CodeLens, Inlay Hints, Sticky Scroll, linked editing где поддерживается;
- Minimap, rulers, whitespace, indentation, word wrap и font options;
- Inline Diff, Side-by-side Diff и Three-way Merge;
- diagnostics в Problems и навигация по ошибкам;
- Test Gutter Actions и inline debugging, если extension/API предоставляет capability.

Наличие редакторской команды не означает, что каждая language service предоставляет все функции. Capability должна объявляться и проверяться для конкретного языка/версии.

### 73.3. Snippets и Code Templates

Используется штатная snippets infrastructure Code-OSS, расширенная React Studio templates/scaffolding. Поддержать:

- built-in snippets;
- user snippets;
- extension snippets;
- language scopes;
- workspace/project scopes;
- file-pattern scopes;
- placeholders, tabstops, choices и variables;
- component templates;
- hooks/templates;
- file/folder generators;
- custom code templates.

Примеры команд: `Create Component`, `Create Hook`, `Create Page`, `Create Test`, `Create Story`, `Create Component Package`. Generator показывает ожидаемую файловую структуру и перезаписываемые файлы до создания. Генератор не должен менять существующий файл без explicit confirmation and diff.

### 73.4. Navigation и history

Поддерживаются file/symbol navigation, breadcrumbs, navigation back/forward, local history, file timeline, open editors, recently opened, workspace search и быстрый переход между проектами, компонентами, routes и assets. История не заменяет Git и должна показывать свой scope.

### 73.5. Preferences и accessibility

Code Editor Settings включают fonts, line height, cursor, indentation, encoding, EOL, formatters, minimap, sticky scroll, inlay hints, CodeLens, semantic highlighting, suggestions, inline suggestions, bracket colorization, whitespace, rulers, autosave, Hot Exit и per-language associations.

Обязательны keyboard-only navigation, screen reader semantics, visible focus, scalable UI, high DPI support, reduced motion и настройка контраста. Функции доступны независимо от наличия React visual adapters.

### 73.6. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-CODE-001 | TypeScript/JavaScript project navigation, diagnostics и completion работают на реальном fixture project. |
| AC-CODE-002 | Search/Replace поддерживает workspace scope, regex, preview и обратимость изменений. |
| AC-CODE-003 | Refactoring сохраняет валидность проекта и предоставляет preview для multi-file changes. |
| AC-CODE-004 | Snippets и templates соблюдают language/project scopes и не перезаписывают файлы молча. |
| AC-CODE-005 | LSP integrations работают по объявленным версиям и capability matrix. |
| AC-CODE-006 | Editor остаётся полнофункциональным при отключённых Visual Modules. |
| AC-CODE-007 | Основные сценарии доступны с клавиатуры и проверены на accessibility. |

## 74. Universal Project Model & Project Recipes

### 74.1. Независимые измерения

React Studio MUST NOT сводить все технологии к одному `Project Type`. Проект описывается набором независимых измерений:

| Измерение | Примеры |
|---|---|
| Workspace Type | Single Project, Multi-root, Monorepo |
| Project Type | Web App, Desktop App, Mobile App, Component Library, Browser Extension, Embedded Widget |
| Framework | React SPA, Next.js, React Router Framework, TanStack Start, Astro + React, Gatsby |
| Rendering Model | CSR, SSR, SSG, RSC, Islands, Hybrid |
| Language | JavaScript, TypeScript |
| Build System | Vite/Rolldown, Rsbuild/Rspack, Webpack, Parcel, Metro, framework-managed build |
| Dev Server | Vite Dev Server, Next Dev, Rsbuild Dev Server и другие |
| Runtime | Browser, Node.js, Electron, Tauri, Native Runtime |
| Target Platform | Web, Windows, macOS, Linux, Android, iOS |
| Package Manager | npm, pnpm, Yarn Classic/Modern, Bun |
| Compiler/Transformer | TypeScript, Babel, SWC, Oxc и другие |
| Styling | CSS, Sass/SCSS, CSS Modules, Tailwind, UnoCSS, CSS-in-JS |
| Routing | React Router, TanStack Router, framework routing |
| State/Data | Redux Toolkit, Zustand, Jotai, MobX, XState, TanStack Query, Apollo, Relay |
| Testing | Vitest, Jest, React Testing Library, Playwright, Cypress |
| Packaging/Distribution | Electron Forge, Tauri Bundler, Capacitor tooling, Expo EAS, web deployment |

Технологические названия и роли в таблице являются примерами, а не обещанием одновременной полной поддержки всех версий.

### 74.2. Project Recipe

Project Recipe — валидированная композиция измерений и ограничений. Она содержит Project Type, Framework, Rendering Model, Target Platform, Build/Dev Server, Runtime, Package Manager, Compiler/Transformer, Styling, Router, State/Data, Test/Debug integrations, Template, required SDKs, version constraints, adapter dependencies, declared capabilities, default commands и recommended settings.

Recipe описывает допустимую конфигурацию, но не подменяет package.json, lockfile, конфигурации и исходники проекта. Project Recipe MUST иметь schema version и миграционные правила. Для существующего проекта recipe может быть inferred, но inference не должен приводить к изменению проекта.

### 74.3. Project Detector

Detector анализирует package manifests, lockfiles, workspace manifests, framework configs, build configs, scripts, React/TypeScript versions, native directories, routes, styling, testing, runtime, Python sidecars, SDK requirements и `.reactstudio` metadata.

Detector работает read-only. Он MUST NOT запускать `npm install`, `postinstall`, package scripts, build scripts или неизвестные команды автоматически. Результат — Project Profile с обнаруженными фактами, inferred elements, confidence, conflicts, missing SDKs и доступными adapters.

При конфликтующих lockfiles система показывает конфликт и не выбирает package manager наугад. При наличии неизвестных файлов/конфигураций они сохраняются.

### 74.4. Project Creation Wizard

Wizard поддерживает Recommended/Simple mode и Advanced/Expert mode. Simple mode показывает валидированные рецепты. Advanced mode позволяет собирать совместимые измерения с проверкой constraints. Не допускаются бессмысленные комбинации, например DOM-specific Canvas для Native rendering или framework-managed bundler как независимый Project Type.

Перед созданием показываются file tree, package manager, dependencies, SDK requirements, scripts, output paths, target platforms, licenses of bundled template assets и конфликтующие файлы. Создание выполняется транзакционно или с ясным recovery plan.

### 74.5. Каталог проектных направлений и приоритет

| Priority | Целевое направление | Требование |
|---|---|---|
| P0 | React + TypeScript + Vite/Rolldown, web runtime/build/preview | Первая обязательная рабочая комбинация |
| P1 | Electron + React, React Component Library, Storybook, PWA capability, Monorepo baseline | Основная продуктовая волна |
| P2 | Next.js, React Router Framework, Rsbuild/Rspack, Webpack compatibility, Parcel, Tauri, Capacitor, Browser Extensions | Расширение Web/Desktop |
| P3 | Expo, React Native, TanStack Start, Astro + React, Gatsby compatibility, Embedded React, Microfrontends | Advanced ecosystem |
| P4 | React Native Windows/macOS | Native desktop expansion |

Дополнительные правила:

- Gatsby — в первую очередь legacy/compatibility, не основной выбор для новых проектов.
- CRA — code compatibility и migration, не рекомендованный рецепт новых проектов.
- React Router Framework учитывается как современная framework integration; старые Remix-проекты обслуживаются через migration/compatibility path, а не обязательно отдельный perpetually maintained adapter.
- PWA — capability/profile Web App, не Project Type.
- Monorepo — Workspace Type.
- Tailwind — Styling Adapter.
- Vite — Build/Dev Server integration.
- Metro — инструмент React Native/Expo ecosystem.
- Storybook — component ecosystem/tooling integration.
- Microfrontend — architecture profile.
- SSR/RSC — Rendering Model.

### 74.6. Safe fallback

Неизвестный/частично поддерживаемый проект открывается в Code-only mode, если Code-OSS может открыть его файлы. Это безопасный default. React Studio не блокирует редактор только потому, что не может создать Canvas. Визуальные возможности включаются только при наличии соответствующего certified capability.

### 74.7. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-PROJ-001-03 | Project Type, Framework, Build, Runtime, Platform и Package Manager хранятся как независимые dimensions. |
| AC-PROJ-002-03 | Project Detector не исполняет проектные scripts и не меняет файлы. |
| AC-PROJ-003-02 | Конфликт lockfiles выявляется и не разрешается произвольным выбором. |
| AC-PROJ-004 | Project Recipe валидируется по совместимости и версиям. |
| AC-PROJ-005 | Unknown project открывается в Code-only fallback. |
| AC-PROJ-006 | Project Wizard показывает все dependency/file/SDK impacts до создания. |

## 75. Adapter Registry & Capability Engine

### 75.1. Назначение

Adapter Registry отвечает за регистрацию, discovery, versioning, dependency resolution, installation, activation, compatibility, health, update, rollback и removal технологических интеграций. Capability Engine вычисляет доступность конкретных функций для конкретного проекта, версии, platform target и набора adapters.

### 75.2. Категории адаптеров

1. Framework Adapters.
2. Build Adapters.
3. Dev Server Adapters.
4. Runtime Adapters.
5. Package Manager Adapters.
6. Compiler/Transformer Adapters.
7. Styling Adapters.
8. Router Adapters.
9. State/Data Adapters.
10. Testing Adapters.
11. Debug Adapters.
12. Platform/Packaging Adapters.
13. Deployment/Export Adapters.
14. Asset/Media Adapters.
15. Content/CMS Adapters.
16. Theme/Design System Adapters.
17. Import/Migration Adapters.
18. Preview/Instrumentation Adapters.
19. Language/Tooling Integrations.

Один adapter может предоставлять несколько capabilities, но не должен выдавать себя за весь технологический стек или необоснованно владеть чужими responsibilities.

### 75.3. Adapter Contract

Adapter manifest и runtime contract должны определять:

- identity, publisher, version, API range;
- category/type;
- project/framework/platform version ranges;
- detection and validation;
- capabilities;
- external requirements and tools;
- dependencies/conflicts;
- permission requests;
- commands/tasks/providers;
- diagnostics mapping;
- health check;
- activation/deactivation/disposal;
- update/rollback;
- resource expectations;
- test/certification status.

Adapter MUST have deterministic, testable inputs and structured outputs. Vendor-specific parsing and invocation остаются внутри adapter; Core использует общие contracts.

### 75.4. Capability statuses

Для каждой отдельной функции устанавливается один из статусов:

- **Full** — возможность реализована и проверена в пределах заявленной матрицы;
- **Partial** — часть сценариев поддерживается, ограничения перечислены;
- **Read-only** — доступно исследование/preview, запись запрещена;
- **Run/Build-only** — возможно выполнение/сборка без расширенного редактирования;
- **Code-only** — доступна обычная работа с кодом без визуальной интеграции;
- **Experimental** — ограниченное тестирование и явное предупреждение;
- **Unsupported** — функция не реализована или несовместима.

Не использовать неопределённое слово `Supported` без уточнения конкретных capabilities и tested versions. Статус назначается функции, а не только всему проекту.

### 75.5. Compatibility Matrix

Матрица совместимости строится по ключам:

- React Studio release / Code-OSS base;
- adapter ID/version/API;
- framework and framework version;
- React/React Native version;
- Node/runtime version;
- package manager/version;
- build/dev server;
- target OS/architecture;
- rendering model;
- SDK/toolchain version;
- tested fixture/test suite;
- support capability level.

Каждая запись должна содержать дату проверки, CI run/test result, known limitations, deprecation state и evidence link. Обнаружение `vite.config.ts` не доказывает full Vite support.

### 75.6. Conflict resolution и lifecycle

При конкурирующих адаптерах Registry использует explicit compatibility/priority rules и сообщает о неоднозначности. Автоматически переключать активную toolchain без объяснения и согласия нельзя. Adapter update допускается при совместимости с текущим Project Recipe; при breaking change предлагается migration diff.

### 75.7. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-ADAPTER-001 | Новый adapter подключается без изменения Core source при соблюдении публичного contract. |
| AC-ADAPTER-002 | Manifest и dependencies валидируются до активации. |
| AC-ADAPTER-003 | Capabilities отображаются раздельно и по фактически протестированным версиям. |
| AC-ADAPTER-004 | Registry обнаруживает конфликты и предлагает явное решение. |
| AC-ADAPTER-005 | Отключение/удаление adapter не изменяет пользовательские файлы проекта. |
| AC-ADAPTER-006 | Compatibility Matrix имеет воспроизводимые fixture/CI evidence. |

## 76. Framework, Build & Toolchain Ecosystem

### 76.1. Главный принцип

**Build Tools are External Project Toolchains. React Studio Build Adapters are Independent, Installable Integration Modules.**

Build Adapter — отдельный модуль React Studio. Vite, Webpack, Rspack, Parcel, Metro, Rollup, compiler, SDK и package manager остаются внешними инструментами либо зависимостями проекта. React Studio владеет orchestration и integration, но не переписывает toolchain.

### 76.2. Build architecture

```text
React Studio / Code-OSS Workbench
             |
             v
      Build Orchestrator
             |
             v
     Build Adapter Registry
             |
             v
       Selected Adapter
             |
             v
      Process Supervisor
             |
             v
 Project-local Toolchain / Framework CLI / SDK
             |
             v
 Build Artifacts + Logs + Exit Status
             |
             v
     Build Report / Diagnostics
```

Build Adapter, Adapter Registry, Build Orchestrator, Process Supervisor, Build Tool и Build Report — независимые сущности с отдельной ответственностью.

### 76.3. Build Adapter responsibilities

Адаптер конкретного инструмента должен уметь:

- detect и определить версии;
- находить конфигурации и package scripts;
- проверять requirements и dependencies;
- объявлять dev/build/preview/package tasks;
- создавать typed BuildPlan;
- разрешать local tool paths;
- передавать options/environment;
- получать stdout/stderr/exit code;
- преобразовывать output в Diagnostics;
- обнаруживать output artifacts;
- сообщать о HMR/preview/debug capabilities;
- запускать/останавливать/перезапускать процессы через Process Supervisor;
- формировать нормализованный Build Report.

Адаптер MUST предпочитать существующие пользовательские scripts (`dev`, `build`, `preview`, `test` и т. п.), если они соответствуют выбранной операции. Он не должен самовольно подменять user scripts или переписывать конфигурацию сборщика.

### 76.4. Build Orchestrator

Orchestrator получает Project Descriptor, Project Recipe, requested task и launch/build profile, выбирает совместимый adapter, строит execution plan, проверяет permissions, запускает process, обрабатывает output, сохраняет logs, diagnostics, artifacts и history.

Единый Build Report должен включать operation ID, project/resource context, adapter/version, command descriptor, start/end time, duration, status, exit code, logs/diagnostics, output artifacts, cancellation/failure reason и relevant environment summary без секретов.

### 76.5. Process Supervisor

Внешние процессы запускаются только через Process Supervisor либо эквивалентный строго контролируемый host service. Требования:

- executable и `args[]` раздельно;
- validated working directory;
- environment allowlist и secret redaction;
- безопасное разрешение tool path;
- workspace trust и permission checks;
- stdout/stderr streaming;
- exit code и process tree tracking;
- cancellation/timeout/restart;
- process tree termination для дочерних процессов;
- crash recovery и health status;
- resource monitoring;
- correlation IDs и logs;
- Windows/macOS/Linux compatibility.

Structured ProcessExecution предпочтительнее произвольных shell strings. Shell semantics разрешаются только там, где необходимы script/package-manager workflows, и проходят Workspace Trust policy. Task Provider integration Code-OSS используется как интерфейс регистрации задач, но Process Supervisor остаётся контролирующим слоем [R6].

### 76.6. Package Manager Adapters

Обязательные package managers: npm, pnpm, Yarn Classic/Modern, Bun. Project Detector смотрит lockfile, packageManager field, workspace config и scripts. При конфликте нескольких lockfiles сообщает о конфликте. Запуск установки/изменения зависимостей — явная операция с preview и confirmation. Не делать silent global install/upgrade.

Tool versions могут различаться между проектами. Предпочтение — project-local dependency и package manager, определённый проектом. Глобально настроенные toolchains используются только при явном выборе/отсутствии локальной версии.

### 76.7. Build and framework integrations

| Tool / ecosystem | Роль | Требование |
|---|---|---|
| Vite / Rolldown | Основной Web build/dev workflow P0 | Vite Adapter обнаруживает локальную версию/config/scripts, run/build/preview/HMR, diagnostics/artifacts. Не дублировать внутреннюю реализацию Rolldown отдельным product type. |
| Rsbuild / Rspack | Alternative Web build P2 | Rsbuild Adapter и прямой Rspack Adapter могут существовать отдельно, если их сценарии и compatibility отличаются. |
| Webpack 5 | Legacy/complex project compatibility P2 | Существующие config и plugin chains должны сохраняться; auto-rewrite не допускается. |
| Parcel | Alternative build P2 | Adapter управляет командами и результатами, не переписывает проект. |
| Metro | Native React/Expo build P3 | Используется в контексте React Native/Expo Platform/Framework Adapter. |
| Turbopack | Next.js-managed toolchain | Next.js Adapter управляет framework lifecycle; не требуется самостоятельный общий Turbopack Project Type. |
| Rollup | Library packaging/build | Обычно роль внутри Component Library/Build Adapter workflow. |
| esbuild | Helper/compiler tool | Используется там, где его требует toolchain; не отдельный Project Type. |

Vite официально предоставляет CLI и проектный workflow, а конкретный установленный проект определяет версию и сценарии запуска [R15]. Framework-managed toolchains должны оставаться под управлением соответствующего framework adapter.

### 76.8. Framework adapters

- **Vite + React:** P0 baseline.
- **Next.js:** учитывает App Router, Pages Router, SSR, SSG, Server Components, Client Components, runtime differences, framework-controlled build/dev. Server Components нельзя считать обычными client DOM components [R9, R10].
- **React Router Framework Mode:** отдельная Framework Adapter capability и поддержка миграций/старых проектов.
- **TanStack Start:** adapter объявляет фактически поддерживаемые build integrations и rendering modes.
- **Astro + React:** React islands, hydration directives и границы Astro/React; нельзя представлять всю страницу как React tree.
- **Gatsby:** compatibility/legacy и migration priority.
- **CRA:** compatibility/open/edit/run where possible, migration path; не рекомендуемый рецепт новых проектов.

### 76.9. Adapter disable/remove

После удаления Build Adapter пользовательский проект остаётся на диске и открывается в Code-OSS. Generic Task Runner продолжает запускать доступные пользовательские scripts, если проект доверен и процесс разрешён. Специальный preview, HMR, diagnostics mapping или artifact discovery может быть недоступен; это отображается явно.

### 76.10. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-BUILD-001-03 | Build/Run command вызывает Build Orchestrator, а не прямой tool-specific код Workbench. |
| AC-BUILD-002-02 | Build Adapter является отдельно устанавливаемой интеграцией; реальный toolchain остаётся внешним. |
| AC-BUILD-003-02 | Локальная версия инструмента и project scripts имеют приоритет при корректной совместимости. |
| AC-BUILD-004 | Structured process invocation, cancellation, timeout и process-tree cleanup проверены. |
| AC-BUILD-005 | Diagnostics и artifacts преобразуются в единый Build Report. |
| AC-BUILD-006 | Удаление adapter не изменяет исходники, package manifest или lockfile. |
| AC-BUILD-007 | Конфликт package managers и tool versions отображается до выполнения. |
| AC-BUILD-008 | Untrusted workspace не запускает scripts/build автоматически. |

## 77. Desktop, Mobile & Native Platforms

### 77.1. Platform matrix

React Studio является desktop-first IDE для Windows, macOS и Linux. Создаваемые проекты могут иметь targets Web, Windows, macOS, Linux, Android и iOS при наличии соответствующих runtime, SDK и certified adapter.

### 77.2. Web DOM vs Native model

Web React и Electron/Tauri/Capacitor webviews используют DOM-based rendering model и могут использовать web Canvas/DOM instrumentation при наличии точного source mapping.

React Native использует отдельный Native Component Model и Native Renderer/Preview. React Studio MUST NOT маскировать native components как HTML DOM nodes и MUST NOT применять DOM CSS inspector к native tree.

Поддержка React Native требует отдельных adapters для:

- Native project discovery;
- Metro/build/dev server;
- device/emulator discovery;
- native component tree/inspector;
- native style/layout model;
- native preview/runtime instrumentation;
- platform-specific debug/build/package tasks.

### 77.3. Desktop targets

**Electron + React** — основной Desktop Type P1. Используются внешние Electron toolchains и packaging adapters, включая поддерживаемый проектом Electron Forge/other packagers. React Studio предоставляет source editing, run/debug, build/package/signing/installer capabilities по сертифицированным adapters.

**Tauri + React** — дополнительный Desktop Type P2. Rust toolchain, Tauri CLI, bundling/signing и платформенные requirements управляются отдельными Platform/Packaging adapters. Нельзя предполагать, что Electron и Tauri используют одинаковую конфигурацию процессов.

**React Native Windows/macOS** — P4, отдельные native targets, не DOM Canvas.

### 77.4. Mobile targets

**Capacitor + React** — web-first hybrid native app. Существующее web приложение интегрируется с native project и plugin APIs через Capacitor Adapter. Native packaging и SDK остаются внешними [R12].

**Expo + React Native** — основной Native Mobile direction P3. Интеграция с Expo CLI, Metro, devices, dev client, EAS и native project modes по мере сертификации.

**React Native CLI/Bare** — поддержка существующих native projects, native modules и самостоятельных build profiles.

### 77.5. iOS/Android build constraints

Нельзя показывать обещание локальной iOS native build на Windows. Локальная сборка iOS требует совместимой macOS/Xcode environment; cloud build может предоставляться соответствующим service adapter. Android local build требует Android SDK/toolchain. Реальные поддерживаемые ограничения должны быть видны в Project Compatibility Center и release docs [R11].

### 77.6. Python-assisted applications

Python Sidecar/Hybrid Application model из v2.0 сохраняется. Python runtime — отдельный supervised process с собственным Environment Profile, package/environment adapter (venv, uv, Poetry и другие), typed API contract, health checks, startup/shutdown, logs, debugging и packaging. Python dependencies не должны автоматически записываться в React package manifests.

### 77.7. Packaging и distribution

Каждая платформа требует отдельной Packaging Adapter capability: artifact structure, signing/notarization, installer, app metadata, update channel, entitlements/permissions, architecture and OS compatibility. Нельзя заявлять `Package Full`, пока не проверены реальные signed artifacts и clean-machine installation.

### 77.8. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-PLATFORM-001 | DOM Canvas используется только для DOM-capable runtime. |
| AC-PLATFORM-002 | React Native имеет отдельные Native Component Model и capability matrix. |
| AC-PLATFORM-003 | Electron/Tauri/Capacitor используют самостоятельные platform/package workflows. |
| AC-PLATFORM-004 | iOS local build restrictions корректно отображаются на неподдерживаемых ОС. |
| AC-PLATFORM-005 | Python Sidecar работает независимо и управляется Process Supervisor. |
| AC-PLATFORM-006 | Packaging/signing results тестируются на реальных target OS/architectures. |

## 78. Monorepo & Component Ecosystem

### 78.1. Workspace and Monorepo

Monorepo является Workspace Type, а не Project Type приложения. React Studio MUST поддерживать Multi-root Workspace с несколькими Project Descriptors, общим Explorer, раздельными Runtime Sessions, Build Configurations, package manager contexts, Project Recipes и Launch Profiles.

Поддерживаемые workspace systems по capability roadmap:

- npm workspaces;
- pnpm workspaces;
- Yarn workspaces;
- Bun workspaces;
- Nx;
- Turborepo.

Project Graph должен отображать applications, libraries, packages, dependencies, references и build relationships там, где они могут быть достоверно получены. Система не должна самостоятельно переписывать workspace manifests для построения графа.

### 78.2. Component Library Project Type

React Component Library является самостоятельным Project Type и имеет Build/Package Recipe, который поддерживает:

- ESM/CJS или другой declared output;
- TypeScript declarations;
- `package.json` exports/conditions;
- peerDependencies и dependencies;
- styles/assets;
- tree-shaking constraints;
- package metadata;
- component documentation;
- tests;
- stories;
- build artifacts;
- versioning, changelog и publishing workflow.

Поддержка конкретного output format объявляется adapter capability. Нельзя автоматически объявлять package ready to publish при отсутствии typings, required files, license metadata или проверки exports.

### 78.3. Storybook и Component Documentation

Storybook — внешний компонентный инструмент. React Studio подключает его через adapter, открывает stories, связывает component selection с Source/Visual Editor, отображает args/controls и запускает test/build tasks по реальной версии проекта. React Studio не переписывает Storybook и не требует его для каждого Component Library Project.

### 78.4. Design Systems

Design System является Component Library + Tooling Profile, включающий tokens, themes, component variants, documentation, examples, visual regression/testing integrations и package publishing. Design token files остаются реальными ресурсами проекта и не заменяются проприетарной базой данных React Studio.

### 78.5. Embedded React и Microfrontends

Embedded React Widget и Microfrontend — recipes/architecture profiles. Возможны Host/Remote applications, Module Federation, Web Components wrappers и federated component packages. Adapter объявляет ограничения routing, build, deployment и runtime isolation.

### 78.6. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-MONO-001 | Multi-root workspace различает корни, проекты, пакеты и repositories. |
| AC-MONO-002 | Для каждого проекта могут быть отдельные recipe/runtime/build contexts. |
| AC-MONO-003 | Dependency graph отражает только подтверждённые отношения и источник данных. |
| AC-MONO-004 | Component Library build генерирует declared artifacts, typings и exports. |
| AC-MONO-005 | Storybook подключается как внешний инструмент через adapter. |
| AC-MONO-006 | Microfrontend support является profile/capability, а не обязательным поведением всех проектов. |

## 79. Profiles, Settings & Configuration Management

### 79.1. Scope model

React Studio сохраняет settings infrastructure Code-OSS и расширяет её продуктовые области. Управляемая Policy является обязательным верхним ограничением и не переопределяется пользовательскими scopes.

Нормативный порядок вычисления эффективного значения для обычного ключа:

`Default < User < Settings Profile < Workspace < Folder/Project < Language-specific overlay < Session override`.

Policy действует отдельно: запрещённое значение или действие не становится допустимым из-за более специфичного scope. Session override разрешён только для ключей, явно поддерживающих временное переопределение.

Для каждого ключа отображаются Effective Setting, значение, scope/source, применённое переопределение и заблокированная policy с причиной. Конфликты должны быть объяснимыми.

### 79.2. Settings categories

- Application Settings: language, startup, restore, updates, windows, multi-monitor;
- Workbench Settings: Activity, Sidebars, Panels, tabs, docking, density, layout profiles;
- Code Editor Settings: fonts, cursor, formatting, autosave, hints, minimap, language associations;
- Project & Workspace Settings: multi-root, exclusions, search, detection, trust, recipe;
- Toolchain Settings: Node, package managers, SDK paths, runtimes, build profiles;
- Development Settings: tasks, tests, debugger, Git, diagnostics, dependencies;
- Module & Extension Settings: modules, registry sources, permissions, activation, updates, version pins;
- Visual Development Settings: Canvas, Inspector, selection, breakpoints, CSS Rule Trace, animation;
- AI Settings: providers, models, context, tools, permissions, budgets, privacy;
- Privacy & Security: workspace/extension trust, secrets, telemetry, network/process permissions;
- Localization and Accessibility;
- External Editors;
- Backup & Recovery;
- Update & Diagnostics.

### 79.3. Profile entities

| Entity | Содержимое |
|---|---|
| Workbench Layout Profile | Положение панелей, views, Editor Groups, active tabs, view state, window layout |
| Settings Profile | Настройки, темы, keybindings и выбранные extensions |
| Project Recipe | Совместимая технологическая конфигурация проекта |
| Launch Profile | Run/debug target, args, tasks, debugger and runtime settings |
| Environment Profile | Environment variables, SDK references, secret vault references |
| Toolchain Profile | Tool versions/paths, constraints, environment and adapter selections |

Secrets MUST NOT экспортироваться в обычные JSON/workspace/profile files. Export содержит references to OS Secret Vault, но не значения credentials.

### 79.4. Environment and toolchain profiles

Профили могут выбирать Node.js/runtime version, Python environment, Android SDK, Rust toolchain, package manager, compiler и project-specific variables. Разрешение secrets выполняется отдельно через OS credential store/Secret Vault. Не записывать приватные переменные в logs, `settings.json`, `.reactstudio` и exported profile.

### 79.5. Configuration files

Рекомендуемые области:

- `.code-workspace` — workspace roots и совместимые workspace settings;
- `.vscode/` — совместимые editor/tasks/launch settings;
- `.reactstudio/` — versioned product metadata: recipe references, source/visual metadata, component graph caches, project-specific editor associations и related state;
- user data — Settings Profiles, Layout Profiles и private preferences;
- OS Secret Vault — credentials.

`.reactstudio` не должен содержать единственную копию исходного кода или обязательные для runtime assets. Удаление metadata не должно ломать обычный проект.

### 79.6. Migration/import/export

Settings schema и profile formats версионируются. Импорт профиля показывает конфликтующие значения, неизвестные настройки, extensions, secrets references и compatibility. Migration выполняется транзакционно с backup. Export по умолчанию исключает secrets, private paths и machine-specific values.

### 79.7. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-SET-001 | Scope precedence детерминирован и отображается через Effective Settings. |
| AC-SET-002 | Security Policy не может быть отменена project/session setting. |
| AC-SET-003 | Workbench Layout, Settings, Recipe, Launch, Environment и Toolchain profiles разделены. |
| AC-SET-004 | Secrets отсутствуют в exported profiles, logs и project metadata. |
| AC-SET-005 | Profile migration имеет backup, validation и rollback. |
| AC-SET-006 | Удаление `.reactstudio` не делает пользовательский проект неработоспособным. |

## 80. Extension Ecosystem, Trust & Compatibility

### 80.1. Единая основа расширений

React Studio использует Code-OSS Extension Host и совместимую модель расширений как основу. Создавать две независимые полноценные extension ecosystems запрещено. Обычные IDE extensions используют поддерживаемую API Code-OSS. Продуктовые возможности React Studio подключаются через namespaced typed contribution points.

React Studio MUST документировать точную поддерживаемую версию/поверхность VS Code Extension API. Факт, что расширение устанавливается в VSIX, не доказывает, что оно совместимо со всеми API, runtime или внутренними особенностями React Studio.

### 80.2. RSXS — схема и API, не отдельный package universe

RSXS сохраняется как React Studio Extension Schema / API / manifest / permission / contribution contract. RSXS описывает специфические поля и contributions для React Studio. Обязательная отдельная `.rsx` archive ecosystem больше не является целевой системой установочного пакета.

Устанавливаемые расширения используют Code-OSS-compatible VSIX packaging с проверкой RSXS manifest extensions. Legacy `.rsx` MAY временно поддерживаться import/migration tool для уже существующих пакетов, но не должен создавать отдельный package runtime.

### 80.3. Namespaced contribution points

Минимальный набор:

- `reactStudio.projectTypes`;
- `reactStudio.projectRecipes`;
- `reactStudio.frameworkAdapters`;
- `reactStudio.buildAdapters`;
- `reactStudio.devServerAdapters`;
- `reactStudio.runtimeAdapters`;
- `reactStudio.packageManagerAdapters`;
- `reactStudio.platformAdapters`;
- `reactStudio.visualEditors`;
- `reactStudio.inspectorEditors`;
- `reactStudio.componentProviders`;
- `reactStudio.componentCatalogSources`;
- `reactStudio.aiTools`;
- `reactStudio.auditRules`;
- `reactStudio.assetProcessors`;
- `reactStudio.importConverters`;
- `reactStudio.exportProfiles`;
- `reactStudio.exportHooks`;
- `reactStudio.workbenchViews`;
- `reactStudio.themes`.

Each contribution point has a schema version, validation, compatibility policy and lifecycle/disposal semantics.

### 80.4. Registries

Allowed sources:

1. Built-in Extensions.
2. Open VSX Registry for compatible general VS Code/Code-OSS extensions.
3. React Studio Registry for curated and certified product-specific modules/adapters.
4. Private/self-hosted registries.
5. Manual local VSIX installation.

React Studio MUST NOT depend on Microsoft Visual Studio Marketplace for its alternative Code-OSS fork [R1]. Open VSX is a vendor-neutral extension registry [R2, R3]. The presence of a package in a registry does not prove that it is compatible or safe.

### 80.5. Trust and permission review

Extension metadata must include publisher, source, version, API compatibility, license, integrity/signature data where available, dependencies, requested permissions, activation events, platform constraints and provenance.

Node Extension Host is process separation, not a guaranteed OS-level sandbox. Local Node extensions may execute with the user's OS privileges. React Studio must communicate this clearly and not claim absolute isolation. More restrictive execution requires explicit supported runtime/OS sandboxing verified in testing.

Potentially untrusted content/visual components may be limited to WebView/Worker models only where their APIs and capabilities actually permit. File, process, network, credential and workspace access require capability permissions and Permission Broker enforcement. No privilege must be granted merely because a module lists it in a manifest.

### 80.6. API compatibility and certification

React Studio publishes extension compatibility levels and tested Code-OSS/API ranges. An extension may be:

- compatible and certified;
- compatible but unverified;
- partially compatible;
- incompatible;
- deprecated/blocked by policy.

Unknown or unsupported API use must be reported. The product must not promise full marketplace compatibility. Built-in extensions receive the same contract, security and regression tests as third-party integrations, with additional internal review.

### 80.7. Lifecycle and rollback

Install/update workflow: inspect package -> validate manifest/schema -> resolve dependencies -> license and permission review -> compatibility check -> explicit confirmation -> install -> activation health test -> record package hash/version. Update must preserve previous compatible package for rollback subject to storage policy. Uninstall disposes contributions and leaves user project untouched.

### 80.8. Developer Experience

Provide RSXS SDK/types, extension samples, manifest validation CLI, test harness, Extension Development Host, debugging workflow, compatibility report, packaging/signing guidance, registry publishing validation and migration docs.

### 80.9. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-EXT-001-02 | React Studio uses Code-OSS Extension Host as the single general extension runtime. |
| AC-EXT-002-02 | RSXS is versioned schema/API and custom contributions, not a parallel mandatory package host. |
| AC-EXT-003 | Registry install does not bypass manifest, trust, permission and compatibility checks. |
| AC-EXT-004 | Microsoft Marketplace is not configured as a source for the fork. |
| AC-EXT-005 | Extension failure cannot crash Core Workbench. |
| AC-EXT-006 | Extension API compatibility is declared and tested, not assumed. |
| AC-EXT-007 | Permission review accurately states that local Node extensions are not automatically OS-sandboxed. |
| AC-EXT-008 | Update/rollback and uninstall preserve user projects and data. |

## 81. Testing, Debugging & Development Workflow

### 81.1. Test Explorer

Test Explorer is a first-class development workspace integrated with Code-OSS test infrastructure and React Studio Test Adapters. It must support discovery of suites/cases, test tree, run single/group/all/changed tests where supported, cancel, rerun, filter, status, failure details, source navigation, history, coverage and debug test.

Initial web adapter priority: Vitest and Jest; React Testing Library as component/testing integration; Playwright and Cypress as E2E tools; Storybook testing where configured; React Native test adapters later. Test Adapter declares versions, discovery/run/debug/coverage/result parsing and source mapping capabilities.

### 81.2. Debugger Workspace

Use Code-OSS debugger UI and Debug Adapter Protocol [R5]. Support launch, attach, compound configurations, pre-launch tasks, environment profiles, breakpoints, conditional breakpoints, logpoints, exception breakpoints, call stack, variables, watch, debug console, step controls, restart/pause/continue, source maps and inline values where backend supports them.

Framework-specific debug capabilities require corresponding Debug Adapter. Target families include Browser, Node.js, Electron Main/Renderer, React Native and Tauri where validated. Debug profile must declare target, adapter, runtime, program/URL, args, cwd, env, tasks and source-map behavior.

### 81.3. Run & Task Workspace

Task Runner aggregates:

- package scripts;
- build/dev/preview;
- test/lint/format/typecheck;
- package/export/deploy;
- migration/audit;
- custom tasks and adapter-provided tasks.

Tasks support dependency graphs, serial/parallel execution, cancellation, pre/post tasks, problem matchers, profile binding, task history and project/root scope. User-defined tasks remain first-class. Tasks can be presented visually and exposed in Command Palette/Workbench, but external execution remains supervised.

### 81.4. Terminal Workspace

Use Code-OSS terminal infrastructure: multiple terminals, splits, shell profiles, working directory context, rename/color labels, restore where supported, notifications, task/process linkage and terminal history. Shell profiles respect OS and workspace trust. Terminal state restoration must not silently replay commands.

### 81.5. Source Control Workspace

Use Code-OSS SCM/Git infrastructure; do not create a second Git engine. Support multiple repositories, working tree, staged/unstaged changes, file/hunk stage/unstage, inline/side-by-side diff, commit/amend, branch/checkout, fetch/pull/push, stash, merge/rebase, three-way conflict resolution, history/graph, blame, timeline, worktrees and repository diagnostics.

React Studio may add component-aware mapping of Git changes: show affected source symbols/components/routes/styles when mapping is confirmed. This is an additional layer, not a replacement for Git truth.

### 81.6. Dependency Explorer

Dependency Explorer must show direct/transitive dependencies, dependencies/devDependencies/peerDependencies/optionalDependencies, workspace packages, versions, available updates, vulnerabilities/advisories, licenses, deprecated packages, dependency tree and provenance where available.

Mutation workflow is mandatory:

`Review -> Impact Preview -> Diff -> Confirmation -> Install -> Validation`.

No silent package.json/lockfile edits, no hidden transitive changes, no automatic dependency upgrade without user approval. If package manager is not trusted or project has conflicting lockfiles, installation is blocked or requires explicit resolution.

### 81.7. Project Health & Diagnostics Center

A unified Project Health Center aggregates TypeScript, ESLint/Biome, build, runtime, tests, dependencies, security, accessibility, performance, adapter compatibility, project detection, source mapping confidence and missing SDK/toolchain diagnostics.

Every diagnostic should contain stable ID/rule, severity, confidence, source/tool/adapter, resource and location, explanation, evidence, suggested action, auto-fix capability, related capability and suppression policy. Distinguish Confirmed, Probable and Heuristic; heuristic is never labeled as proven. Auto-fixes use Safe Source Editing, diff and undo.

### 81.8. Workspace and Project Explorer

Explorer combines physical file tree with logical views for projects, packages, components, routes, assets, tests, tasks, launch configurations, dependencies and toolchain state. The actual file tree always reflects real project structure. Logical projections must identify their data source and confidence.

### 81.9. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| AC-DEV-001 | Vitest/Jest test discovery and run results integrate with source navigation. |
| AC-DEV-002 | Test failure can be navigated and debugged where adapter declares support. |
| AC-DEV-003 | Debug configurations support launch/attach and pre-launch tasks. |
| AC-DEV-004 | All tasks execute through trusted Process Supervisor workflows. |
| AC-DEV-005 | Git operations use SCM infrastructure and preserve Git semantics. |
| AC-DEV-006 | Dependency changes require preview, confirmation and validation. |
| AC-DEV-007 | Diagnostics from different tools are normalized without losing source provenance. |
| AC-DEV-008 | Project Health distinguishes evidence-backed issues from heuristics. |
| AC-DEV-009 | Multi-root Explorer preserves independent project contexts. |

## 82. Compatibility Certification & Release Gates

**Расширение v3.1:** Release Gates дополнены remote, browser-protocol, migration, deployment, visual regression, profiler, extension governance, UX/accessibility и distribution requirements в §§ 83–113. Новые проверки имеют отдельный namespace `AC-31-*`.

### 82.1. Назначение

Совместимость React Studio существенно зависит от сочетаний Code-OSS base, extensions, adapters, frameworks, runtimes, package managers, SDK и target platforms. Поэтому release readiness не может основываться на ручном smoke test одного пустого template project.

Каждый поддерживаемый adapter/capability должен иметь Compatibility Certification evidence.

### 82.2. Compatibility states

Общий lifecycle статусов:

- **Certified** — прошёл полный обязательный suite для указанной матрицы;
- **Supported** — проверен основной workflow и regression tests, ограничения известны;
- **Partial** — доступны только явно перечисленные capabilities;
- **Experimental** — функция ограничена/нестабильна и помечена;
- **Not Tested** — обнаруживается, но нет достаточного подтверждения совместимости;
- **Deprecated** — поддержка заканчивается, предложен migration path;
- **Unsupported** — не поддерживается или несовместим.

Нельзя заменять эти состояния общим ярлыком `Supported`.

### 82.3. Fixture Projects

Обязательные fixture classes:

- minimal React + TypeScript + Vite;
- React JS без TypeScript;
- CSS Modules;
- Sass/SCSS;
- Tailwind;
- React Router;
- Next.js App Router и Pages Router;
- SSR/SSG/RSC boundaries;
- Astro + React islands;
- Gatsby legacy;
- Electron;
- Tauri;
- Capacitor;
- Expo/React Native;
- React Native bare;
- Component Library ESM package;
- Storybook project;
- npm/pnpm/Yarn/Bun workspaces;
- Nx/Turborepo monorepo;
- Browser Extension;
- Embedded React/Microfrontend;
- Python sidecar hybrid project;
- large workspace;
- unsupported/unknown syntax and configs;
- malicious/untrusted workspace fixtures.

Fixtures содержат known expected outcomes, adapters, toolchain versions, supported capability set и golden diagnostics. Они должны быть минимальными, воспроизводимыми и безопасными.

### 82.4. Test layers

1. Unit tests: pure domain/application logic.
2. Architecture tests: import/dependency boundaries, no cycles, no forbidden APIs.
3. Contract tests: Module, Adapter, Editor Provider, Document Session, Build, Process, Diagnostics, AI Tools and Permissions.
4. Integration tests: real external toolchain and project fixtures.
5. End-to-end tests: complete user workflows.
6. Compatibility tests: matrix of versions/platforms/adapters.
7. Security tests: malicious projects, packages, archives, SVG/HTML, URLs, extension permissions, shell arguments, secrets.
8. Performance tests: cold startup, workspace load, indexing, large monorepo, Canvas rendering, document synchronization and memory pressure.
9. Recovery tests: crash/restart, update rollback, dirty document restore, interrupted multi-file transaction.

### 82.5. Core release gates

A React Studio release MUST NOT ship unless:

- Code-OSS build is reproducible and upstream revision pinned;
- license/SBOM/notices review is complete;
- product identity and marketplace configuration are verified;
- architecture tests and module/adapter contracts pass;
- core Code Workspace smoke tests pass on supported OSes;
- workspace/project opening is non-destructive;
- Workspace Trust prevents auto-run of untrusted project commands;
- at least one P0 React + TS + Vite recipe can be detected, created, opened, run, previewed and built;
- Build Orchestrator and Process Supervisor cancellation/recovery tests pass;
- Visual Canvas and Safe Editing preserve source; uncertain mappings fall back safely;
- Multi-Editor shares one canonical document session;
- extension/adapter failure is isolated;
- secrets are not present in logs/exports/project metadata;
- update and rollback test passes;
- accessibility/performance baselines are met;
- all declared release capabilities have reproducible test evidence.

### 82.6. Compatibility Certification workflow

`Discover -> Validate Manifest -> Resolve Dependencies -> Build Fixture -> Run Contracts -> Integration Tests -> E2E Tests -> Security Review -> Platform Matrix -> Publish Certification`.

Certification record includes adapter/extension version, React Studio and Code-OSS base version, frameworks/tool versions, OS/architecture, test suite version, evidence links, limitations, expiration/retest policy, support status and owner.

Changes to framework major versions, Code-OSS upstream, extension API, runtime/SDK or process model may invalidate previous certification and trigger retesting.

### 82.7. Roadmap R0–R9

| Phase | Scope | Gate |
|---|---|---|
| R0 — Architecture & Code-OSS Foundation | Fork, branding, license/SBOM audit, repeatable build, upstream policy, product integration, Core contracts, Extension Host skeleton, Permission Broker, CI, ADRs | Clean build, architecture contracts and upstream workflow validated |
| R1 — Professional Code Workspace | Code Editor, Explorer, Search, Editor Groups, Command Palette, Terminal, Git/SCM, Debugger base, Tasks, Tests, Settings, Multi-root | Professional daily coding workflow works without visual modules |
| R2 — Universal Project Platform | Project Detector, Recipes, Template Engine, package managers, Vite/Rolldown, runtime, preview, Build Orchestrator | P0 project detects, creates, runs, previews and builds safely |
| R3 — Visual React Workspace | Component Model, Canvas, Inspector, source mapping, Safe Editing, Component Diagram, Resource Editor Registry, Fragment Editor | Code/visual round-trip and source safety passes fixtures |
| R4 — Modular Workbench | Module lifecycle, built-in modules, UI contributions, Adapter Registry, Capability Engine, profiles, extension integration | Add/disable/remove modules without core or project damage |
| R5 — Project Ecosystem | Electron, Component Libraries, Storybook, Monorepo, PWA profile, Dependency Explorer, audit/assets/theme/export capabilities | P1 ecosystem workflows certified |
| R6 — AI Development Platform | Ask/Explain/Plan/Agent, context, tools, Visual AI, diff review, approvals, rollback, test validation | AI operates only through permissions and safe patches |
| R7 — Framework & Desktop Ecosystem | Next.js, React Router Framework, Rsbuild/Rspack, Webpack, Parcel, Tauri, Browser Extensions | Per-adapter certification and documented limitations |
| R8 — Mobile Ecosystem | Capacitor, Expo, React Native, Metro, device preview, native inspector/debug/build | Native-specific capabilities certified on supported toolchains |
| R9 — Additional Native Platforms | React Native Windows/macOS and other justified native targets | Platform-specific certification and release gates |

Contracts for Project Model, Editor Providers, Source Mapping, Safe Editing, Adapter API and Permission Broker must be designed in R0/R1 even when complete user surfaces ship later. R1 precedes complex Canvas work so that source editing and project access are stable before visual workflows depend on them.

### 82.8. Architecture Decision Records

Before full-scale implementation, create and approve the following ADRs:

| ADR | Decision |
|---|---|
| ADR-01 | Code-OSS vs standalone IDE built around Monaco |
| ADR-02 | Fork Strategy and Upstream Maintenance |
| ADR-03 | React Studio Registry, Open VSX and Marketplace policy |
| ADR-04 | Module / Feature / Adapter / Extension boundaries |
| ADR-05 | Module Lifecycle and Dependency Resolver |
| ADR-06 | Adapter API and Capability Model |
| ADR-07 | Build Orchestrator and Process Supervisor |
| ADR-08 | Universal Project Model and Project Recipes |
| ADR-09 | Document Session and Editor Provider Architecture |
| ADR-10 | Source Mapping and Safe Fragment Editing |
| ADR-11 | DOM / SSR / RSC and Native Rendering Models |
| ADR-12 | Security, Trust and Permission Broker |
| ADR-13 | Settings Scopes and Profile Model |
| ADR-14 | Compatibility Certification and Release Gates |
| ADR-15 | AI Context, AI Tools and Visual Agent Integration |
| ADR-16 | Remote Development Execution, Agent, Transport and Trust Model |
| ADR-17 | Browser DevTools Protocol Adapter Strategy and Browser Compatibility |
| ADR-18 | React DevTools Integration and Version Compatibility |
| ADR-19 | Project Migration Transactions, Backups, Dry Run and Rollback |
| ADR-20 | Deployment Provider Abstraction, Environments and Secret Handling |
| ADR-21 | Visual Regression Infrastructure and Baseline Governance |
| ADR-22 | Runtime Performance Data Model and Profiling Correlation |
| ADR-23 | Extension Governance, Package Integrity and Emergency Revocation |
| ADR-24 | Multi-Window, Workspace Session and Shared Document Semantics |
| ADR-25 | React Studio Design System, Token Format and Theme Bridge |
| ADR-26 | UI Component Library and Controlled UI Contribution API |
| ADR-27 | WCAG/Platform Accessibility Target and Validation Matrix |
| ADR-28 | Companion UI/UX Design Specification Governance and Traceability |
| ADR-29 | Product Telemetry, UX Metrics and Privacy Boundaries |

Каждый ADR содержит Context, Problem, Options, Decision, Consequences, Risks, Security/License impact, Validation plan, Acceptance and Revisit trigger. ADR-15 дополнительно фиксирует границы AI Context Engine, Tool Registry, Visual Agent, работу с Component Model и Source Mapping, а также недопустимость обхода Permission Broker. Утверждённый ADR не заменяет обновление нормативного ТЗ и его traceability matrix.

### 82.9. Key architecture risks and mandatory validation

| Риск | Контроль |
|---|---|
| Cost of maintaining Code-OSS fork | Prototype update cycle, minimize patches, automated patch tests, upstream cadence |
| Extension API compatibility | Documented API range, fixtures, certification; no universal compatibility claims |
| Marketplace policy | Open VSX + own Registry + local VSIX; legal/policy verification |
| Module lifecycle leaks | Disposable ownership, process tracking, resource tests |
| Multi-editor synchronization | One canonical Document Session, revision checks, concurrent-edit tests |
| Incomplete source mapping | Confidence-based state and Code-only/read-only fallback |
| SSR/RSC semantics | Explicit server/client boundaries and framework adapters |
| Native rendering | Separate Native Component Model and renderer |
| Build orchestration security | Workspace Trust, structured arguments, Process Supervisor, secret redaction |
| Dependency collisions | Project-local toolchains and compatibility matrices |
| WebView overhead | Minimize custom WebViews, lazy activation, resource budget |
| Feature expansion | Priorities and release gates; no feature-breadth promise before certification |
| Update/recovery failures | Snapshot, rollback, clean-machine and crash-recovery tests |

Code-OSS choice is the target architecture, but R0 MUST prove that the selected fork can be built, branded, changed where required, updated and tested with acceptable maintenance cost. If a critical blocker appears, it is documented as an ADR and presented as a decision; it must not be hidden by implementation shortcuts.

### 82.10. Prohibited architecture shortcuts

1. Creating a second Workbench over Monaco instead of using Code-OSS.
2. Rewriting Vite/Webpack/Rspack/Metro/package managers/SDKs in React Studio Core.
3. Coupling Core directly to every framework/bundler with ad hoc conditional code.
4. Treating Project Type, Framework, Build Tool, Styling, Runtime and Package Manager as one dimension.
5. Turning each Feature Module into a microservice by default.
6. Using WebView as a replacement for every normal Workbench view.
7. Treating module disable as merely hiding a panel.
8. Creating detached copies of source fragments.
9. Writing source when mapping is uncertain.
10. Merging DOM and Native Component Models.
11. Running project code with privileged IDE renderer privileges.
12. Running untrusted scripts/hooks/Agent actions without trust and permission rules.
13. Editing lockfiles or dependencies silently.
14. Claiming compatibility without fixtures and evidence.
15. Attempting to release all planned platforms at once instead of honoring roadmap gates.

### 82.11. Product invariants v3.0

1. Source Code Is the Source of Truth.
2. Code-OSS Is the IDE Foundation.
3. Own the Product, Not the Entire Toolchain.
4. Modular Monolith is the default internal architecture.
5. Core Cannot Be Removed.
6. Feature Modules Have Independent Lifecycles.
7. Adapters Are Replaceable.
8. Project Type Is Not Framework.
9. Project Recipe Is a Validated Composition.
10. Capabilities Are Explicit.
11. Code-only Is Always a Safe Fallback.
12. One Resource, One Canonical Document Session.
13. Source Fragments Are Not Copies.
14. Safe Editing Is Mandatory.
15. DOM and Native Are Separate Models.
16. External Toolchains Remain External.
17. Builds and process operations are supervised.
18. No Hidden Dependency Changes.
19. No Hidden Destructive Changes.
20. Module Isolation Protects Core.
21. Extensions Are Not Automatically Trusted.
22. AI Cannot Escalate Permissions.
23. Security Policy Has Priority.
24. Code-OSS Upstream Is Maintained.
25. Marketplace Independence.
26. No Mandatory React Studio Runtime for ordinary user projects.
27. Compatibility Is Proven.
28. Performance Is Measured.
29. Recovery Is Designed In.
30. Every Feature Has Acceptance Criteria.

### 82.12. Acceptance criteria and certification IDs

| ID | Проверяемое требование |
|---|---|
| AC-CERT-001 | Каждая заявленная capability имеет конкретный tested version/platform matrix. |
| AC-CERT-002 | Каждый adapter проходит contract tests. |
| AC-CERT-003 | Каждый P0/P1 Project Recipe имеет fixture project и automated regression. |
| AC-CERT-004 | Unknown configurations remain safe and do not trigger automatic execution. |
| AC-CERT-005 | Release gates include license, SBOM, security, compatibility, performance and recovery checks. |
| AC-CERT-006 | Code-OSS upstream update is tested against fork patches and extension compatibility. |
| AC-CERT-007 | A release cannot advertise Experimental/Not Tested capabilities as Certified. |
| AC-CERT-008 | Certification includes evidence, owner, tested versions, limitations and retest triggers. |

---

# ПРИЛОЖЕНИЯ G–J. ТРАССИРОВКА И КОНТРАКТЫ

## Приложение G. Матрица переноса требований v2.0 в v3.0

Данная матрица подтверждает, что переход на Code-OSS меняет платформенный способ реализации, а не отменяет продуктовые требования.

| Исходная область Master v2.0 | Решение v3.0 | Целевые разделы |
|---|---|---|
| Sections 1–5: product vision, roles, workspace, application model | Сохранить и расширить | 1–5, 69–71, 74 |
| Sections 6–8: Project Wizard, templates, project explorer | Сохранить; перенести на Project Recipes и Workbench | 6–8, 74, 75, 78 |
| Sections 9–15: component library/tree/diagram, Canvas, Inspector, CSS, state/events/data binding, source editing | Сохранить как уникальную продуктовую систему | 9–15, 71, 72, 74 |
| Sections 16–20: assets/routes/terminal/Git/diagnostics/adapters/mobile/Python/extensions/AI | Сохранить; интегрировать с платформой и адаптерами | 16–20, 76–81 |
| Sections 21–29: architecture/process/storage/plugin foundations | Перестроить на Code-OSS + Modular Monolith + Extension Host + Process Supervisor | 21–29, 69–72, 75, 80 |
| Sections 30–40: engineering standards, testing, performance, security, CI/CD | Сохранить и ужесточить для fork/adapters/extensions | 30–40, 69, 70, 76, 80, 82 |
| Sections 41–46: implementation protocol, LLM and Definition of Done | Сохранить, дополнить Code-OSS/adapter/agent controls | 41–46, 53, 80, 82 |
| Sections 47–51: acceptance, NFR, risks, roadmap, invariants | Сохранить; расширить новыми release gates/ADRs | 47–51, 82 |
| Sections 52–66: localization, AI, RSXS, IDE completeness, Code Editor, debugger, Git, updates, architecture, security and appendices | Сохранить и связать с новой platform architecture | 52–66, 69–82 |
| Section 67: Framework Theme Manager & Project Theme Import | Сохранить; подключить как Feature Module + Theme Adapter | 67, 70, 75, 79 |
| Section 68: Visual Production Capabilities and AC-068-001..027 | Сохранить все 27 acceptance cases; реализовать как Core capabilities, Feature Modules и adapters | 68, 70–76, 81–82 |

### G.1. Что меняется принципиально

- Прежняя самостоятельная Electron + React Workbench заменяется собственной дистрибуцией Code-OSS.
- Monaco перестаёт быть самостоятельным фундаментом IDE и используется через платформу Code-OSS.
- Workbench вкладки, редакторские группы, command system, settings, terminal, SCM, task/debug infrastructure не реализуются повторно.
- React Studio сохраняет собственные Domain/Application/Core и визуальные продуктовые сервисы.
- RSXS сохраняется как schema/API/contribution model, но не как параллельная обязательная package ecosystem.
- Внешние toolchains остаются внешними; React Studio предоставляет интеграции и orchestration.
- Вводятся Resource Editor Registry, Project Recipes, Capability Engine, Build Orchestrator, Process Supervisor и Compatibility Certification.

### G.2. Что не может быть удалено при консолидации

Нельзя удалять только по причине смены IDE foundation: Component Model, Component Library, Canvas, Inspector, CSS/Responsive Editing, State/Events/Data Binding, AST/Safe Editing, Component Diagram, Framework Theme Manager, Python Sidecar, AI Platform, Audit Center, HTML Importer, Asset Manager, Animation Editor, Multi-Selection, External Editor, Live/Device Preview, Component Catalog, Annotations, Form Builder, Chart Builder, Interactive Media, Content Studio/Local CMS, Template Gallery, Custom Export Profiles, Export Hooks, SEO Toolkit, Backup Manager и CSS Rule Trace.

Каждой функции должна быть назначена одна из категорий: использовать платформенную реализацию; расширить платформенную реализацию; built-in module; installable adapter/extension; deprecated только при наличии утверждённого replacement path. Молчаливое исчезновение функции запрещено.

## Приложение H. Обязательные versioned contracts

Следующие контракты должны быть формализованы как typed schemas/API до соответствующей реализации:

1. Module Contract и Module Lifecycle.
2. Adapter Contract и Adapter Health.
3. Capability Contract и Compatibility Record.
4. Project Descriptor и Project Profile.
5. Project Recipe Schema.
6. Project Detection Evidence.
7. Editor Provider Contract.
8. Resource Identity и Document Session Contract.
9. Custom Document Provider Contract.
10. Source Mapping Contract.
11. Safe Edit Plan/Patch Contract.
12. Build Task и Build Plan Contract.
13. Process Execution/Result Contract.
14. Diagnostics Contract.
15. Test Adapter Contract.
16. Debug Configuration/Adapter Contract.
17. Permission Request/Decision Contract.
18. AI Tool Contract.
19. UI Contribution Contract.
20. Extension Manifest/RSXS Contract.
21. Settings/Profile Schema.
22. Recovery/Backup Manifest.

Каждый contract MUST задавать schema version, validation, error semantics, cancellation, timeout, ownership, permissions, compatibility, serialization и migration policy. Любые breaking changes сопровождаются новой major API version или согласованной migration strategy.

## Приложение I. Дополнительные acceptance groups

В дополнение к базовым AC-001..AC-068 и новым IDs из Sections 69–82 обязательны следующие сквозные сценарии.

| ID | Сквозной сценарий | Условие завершения |
|---|---|---|
| AC-E2E-001 | Открыть существующий React + TS + Vite проект | Project Profile обнаружен read-only; toolchain и lockfile не изменены |
| AC-E2E-002 | Run/Preview | Vite Adapter выбран, команда запускается через Supervisor, HMR/Preview и logs доступны |
| AC-E2E-003 | Визуальное редактирование | Выбор Canvas node связан с точным source mapping; patch проходит validation и Undo |
| AC-E2E-004 | Multi-Editor | Тот же файл открыт в Source/Visual/Diff; все views согласованы с Document Session |
| AC-E2E-005 | Отключить Visual Editor | IDE остаётся полноценной Code Workspace; проект не меняется |
| AC-E2E-006 | Удалить Build Adapter | Generic tasks доступны, файлы проекта не изменены, потерянные capabilities явно указаны |
| AC-E2E-007 | Установить extension | Package validation, publisher/permissions/API compatibility review и install confirmation выполнены |
| AC-E2E-008 | Untrusted workspace | Scripts, hooks, tasks и Agent write actions не запускаются без trust/permission workflow |
| AC-E2E-009 | Dependency update | Impact Preview, diff, explicit confirmation, install result и validation report видны |
| AC-E2E-010 | Recover after crash | Несохранённые документы и workspace state восстановлены или пользователь получил понятный recovery report |
| AC-E2E-011 | Upstream update | Обновление Code-OSS fork проходит patch/extension/adapter regression suite и rollback |
| AC-E2E-012 | Clean-machine build | Проект собирается без скрытого React Studio cache/runtime и с declared dependencies |

## Приложение J. Правило актуализации технических источников

Нормативные архитектурные решения в этом документе стабильны до принятия ADR. Точные версии библиотек, SDK, framework, compiler, package manager, Code-OSS API, registry policy, security advisories и platform requirements являются изменяемыми внешними фактами.

Перед реализацией и каждым релизом команда MUST:

1. открыть официальную документацию вендора;
2. проверить актуальную stable version и lifecycle;
3. проверить release notes и breaking changes;
4. проверить license, trademark и distribution terms;
5. проверить security advisories и known limitations;
6. обновить Compatibility Matrix и tested fixture;
7. обновить external references и release manifest.

Ссылка на документ не заменяет проверку версии на момент реализации. Значения версий и платформенных требований из старой редакции ТЗ не должны автоматически считаться актуальными.

---




# ЧАСТЬ X. ДОПОЛНИТЕЛЬНЫЕ ПЛАТФОРМЕННЫЕ ПОДСИСТЕМЫ v3.1

Эта часть расширяет существующие §§ 5, 15, 21–29, 38–40, 53–61, 63, 75–82. Новые подсистемы не заменяют Core, Adapter Registry, Capability Engine, Build Orchestrator, Process Supervisor, Permission Broker, Document Session или Recovery. Они используют эти контракты. Если соответствующая capability ещё не реализована, интерфейс должен показывать `Planned`, `Experimental` или `Not Tested`, а не обещать готовую интеграцию.

## 83. Remote Development Architecture

### 83.1. Цель

React Studio должна поддерживать не только проекты, расположенные на локальном диске, но и проекты, инструментальная среда которых находится в WSL, на удалённой машине или в контейнере.

Remote Development особенно важен для проектов, где:

- целевая среда отличается от локальной ОС;
- нужен Linux toolchain на Windows;
- проект имеет тяжёлые зависимости;
- команда использует единые контейнерные development environments;
- проект выполняется на удалённой машине или сервере;
- SDK или runtime недоступен на локальном компьютере.

### 83.2. Поддерживаемые режимы

| Режим | Назначение | Планируемая поддержка |
|---|---|---|
| Local | Проект и toolchain на локальной машине | P0 |
| WSL | Linux-среда в Windows Subsystem for Linux | P1 |
| SSH Remote | Удалённая машина или VM через SSH | P2 |
| Dev Container | Проект в контейнерной среде | P2 |
| Docker-based Environment | Контейнерная среда с пользовательской конфигурацией | P2 |
| Remote Tunnel / Managed Workspace | Подключение через контролируемый удалённый канал | Future |

Наличие этих режимов в экосистеме VS Code не означает автоматическую готовность соответствующих функций в конкретной сборке Code-OSS. Каждая интеграция должна быть проверена на закреплённой версии Code-OSS, Extension API и выбранной стратегии remote host. Официальная документация Microsoft описывает модель разработки в контейнерах, на удалённых машинах и в WSL, включая перенос выполнения расширений и команд в удалённую среду [R31-01].

### 83.3. Архитектура

Разделить:

- **Local IDE Shell** — окно React Studio, UI, локальные настройки и локальные системные диалоги;
- **Remote Workspace Agent** — агент среды проекта, обнаружение файлов, выполнение команд и доступ к удалённому toolchain;
- **Remote Extension Host** — выполнение совместимых расширений на стороне удалённой среды, если это поддерживается выбранной архитектурой;
- **Remote Process Supervisor** — запуск и завершение сборщиков, тестов, dev servers и других процессов на удалённой стороне;
- **Transport Layer** — защищённый транспорт, сессии, reconnect и контроль идентичности удалённого узла;
- **Port Forwarding Service** — публикация dev server и preview-портов в локальное окно;
- **Environment Descriptor** — ОС, архитектура, версии runtime, package manager, SDK и toolchain.

Локальный UI не должен предполагать, что путь файла, процесс, переменная окружения или порт находятся на той же машине, где запущена IDE.

### 83.4. Требования

1. Подключение должно явно показывать host, user, workspace, способ подключения и состояние доверия.
2. До открытия проекта пользователь должен видеть, что часть команд будет выполняться на удалённой машине.
3. Процессы запускаются в правильном remote working directory.
4. Секреты передаются через защищённый канал и не попадают в логи.
5. Переадресация портов должна иметь список активных портов, владельца процесса и действие остановки.
6. При разрыве соединения IDE сохраняет локальное состояние редакторов и не объявляет remote процессы завершёнными без подтверждения.
7. Reconnect восстанавливает сессию настолько, насколько это возможно, и явно сообщает о потерянном состоянии.
8. Remote Workspace Agent должен иметь версию и API compatibility, совместимые с локальной IDE.
9. Remote runtime и remote extension execution должны подчиняться Workspace Trust и Permission Broker.
10. Пользователь должен иметь возможность отключить remote execution и открыть workspace в Code-only режиме, если транспорт недоступен.

### 83.5. UX-сценарии

- Connect to Remote Host.
- Reopen Workspace in WSL.
- Reopen in Dev Container.
- Select Remote Environment.
- Show Remote Environment Details.
- Forward / Stop Forwarded Port.
- Reconnect.
- Close Remote Connection.
- Switch to Local Workspace.

Интерфейс должен явно отличать локальные и удалённые файлы, процессы и терминалы. Нельзя полагаться только на небольшую иконку статуса: удалённый контекст должен быть заметен в заголовке workspace и в терминале.

### 83.6. Приёмка

- Подключение к удалённому проекту не копирует и не изменяет исходники без отдельного действия.
- Команда Build выполняется в выбранной среде.
- Диагностика содержит remote source path и корректно открывает соответствующий документ.
- После разрыва сети IDE не теряет unsaved buffers.
- Секреты не появляются в Output, Terminal history или Diagnostic payload.

## 84. Browser DevTools & Runtime Inspection

### 84.1. Цель

React Studio должна иметь единое рабочее пространство для диагностики работающего приложения. Runtime Inspection не должен быть простым окном с текстом Console. Он должен связывать runtime, React Component Tree, DOM, CSS, Network, Canvas и Source Mapping.

### 84.2. Состав подсистемы

| Инструмент | Назначение |
|---|---|
| Elements / DOM | Дерево DOM, атрибуты, box model, computed styles |
| React Components | React component tree, props, state/context там, где это безопасно и поддерживается |
| Console | Логи, ошибки, warnings, stack traces |
| Network | HTTP(S), fetch/XHR, WebSocket, timing, response metadata |
| Application | Cookies, Storage, Cache, Service Workers, Manifest |
| Performance | Main thread, rendering, long tasks, layout shifts и profiling events |
| Memory | Доступные heap/memory snapshots и показатели |
| Accessibility Inspection | Сведения о доступности выбранного DOM-элемента и страницы |
| Source Mapping | Переход от runtime node/component к исходному коду |

Chrome DevTools Protocol содержит отдельные домены DOM, Network, Runtime, Performance и Overlay; их можно рассматривать как основу адаптера браузерной диагностики, но доступность конкретных методов зависит от версии браузера и окружения [R31-02][R31-03][R31-04][R31-05].

### 84.3. Runtime Inspection Provider Architecture

Добавить:

- `Runtime Inspection Provider Registry`;
- `Browser Debugging Transport`;
- `DevTools Protocol Adapter`;
- `React DevTools Bridge`;
- `DOM Inspection Provider`;
- `Native Runtime Inspection Provider`;
- `Runtime Event Normalizer`;
- `Source Correlation Service`.

Не связывать ядро React Studio напрямую с нестабильными внутренними структурами React Fiber. Для React inspection следует использовать поддерживаемые инструменты и bridge-механизмы, а внутренние детали считать version-sensitive implementation detail.

Официальные React Developer Tools предоставляют Components и Profiler panels для изучения компонентного дерева, props/state и проблем производительности; в React Native применяется отдельный DevTools путь [R31-06].

### 84.4. Связь Runtime -> Canvas -> Source

Пользовательский сценарий:

1. Пользователь нажимает Inspect Element.
2. Наводит курсор на элемент работающего приложения.
3. React Studio подсвечивает область в Preview.
4. Определяет DOM node и, при наличии корректной runtime-интеграции, связанный React Component.
5. Пытается сопоставить компонент с Component Model и Source Mapping.
6. Пользователь может открыть компонент в Canvas, Inspector, Source Editor или JSX Fragment Editor.
7. Если mapping недостаточно надёжен, интерфейс показывает причину и предлагает только просмотр или переход к исходному файлу.

Отображаемая связь должна иметь provenance и confidence. Нельзя утверждать, что DOM node однозначно соответствует одному исходному React component, если это не доказано.

### 84.5. Режимы доступа

- **Observe** — безопасный режим чтения runtime-информации.
- **Inspect** — интерактивное выделение элементов и просмотр свойств.
- **Edit with Preview** — изменение source-linked CSS/props через Safe Source Editing.
- **Runtime Override** — временное изменение runtime для диагностики; оно не записывается в проект автоматически.

Любое действие, изменяющее исходники, должно возвращаться в общий Safe Source Editing pipeline. Runtime override не должен незаметно становиться сохранённым исходным кодом.

### 84.6. Browser Compatibility

Нужна матрица поддержки по браузеру, версии, transport protocol и способу запуска. Chromium DevTools Protocol нельзя объявлять универсальным стандартом всех браузеров. Для Firefox, Safari и других браузеров следует применять доступные официальные интерфейсы и соответствующие отдельные адаптеры.

### 84.7. Приёмка

- Inspect Element подсвечивает тот же элемент в Browser Preview.
- Network requests можно фильтровать и открывать детали.
- Runtime errors открывают правильный source location при наличии source maps.
- React Component и DOM node не смешиваются в одну сущность.
- Неподдерживаемые browser capabilities отображаются явно.
- Runtime inspection не отключает CSP, sandboxing или другие меры безопасности preview.

## 85. Project Migration Engine

### 85.1. Цель

Project Migration Engine должен безопасно переводить существующие проекты между версиями и технологическими конфигурациями. Это единый механизм для миграций framework, bundler, package manager, структуры проекта, кода и зависимостей.

### 85.2. Типы миграций

- Framework Migration: CRA -> Vite, старые маршрутизаторы -> текущие поддерживаемые схемы и т. п.;
- Build Tool Migration: Webpack -> Vite/Rsbuild и другие поддерживаемые переходы;
- Package Manager Migration: npm <-> pnpm <-> Yarn <-> Bun;
- React / TypeScript Migration;
- Dependency Upgrade Migration;
- Configuration Migration;
- Project Structure Migration;
- Styling Migration, если преобразование возможно с проверяемой семантикой;
- Native Platform Migration;
- React Studio Metadata Schema Migration.

Поддерживаемые направления должны объявляться адаптерами. Не следует обещать автоматическую миграцию для любого проекта.

### 85.3. Migration Contract

Каждая миграция содержит:

- Migration ID и version;
- source compatibility range;
- target compatibility range;
- preconditions;
- analyzers;
- transform steps;
- files and resources affected;
- external commands required;
- known limitations;
- post-migration validators;
- rollback strategy;
- fixtures and tests.

### 85.4. Обязательный workflow

`Analyze -> Compatibility Check -> Migration Plan -> Backup -> Dry Run -> Diff Review -> User Approval -> Apply -> Validate -> Commit or Rollback`.

Система должна сначала построить план и показать затрагиваемые файлы. Применение миграции без предварительного анализа и возможности восстановления запрещено.

### 85.5. Безопасность и данные

- Существующие файлы не перезаписываются без учёта конфликтов.
- Команды install/build/codemod не запускаются в недоверенном проекте без разрешения.
- Lockfile не заменяется автоматически без подтверждения выбранного package manager.
- Неизвестные пользовательские настройки сохраняются.
- Секреты и `.env` не включаются в отчёты миграции.
- Для частично поддерживаемых файлов миграция должна завершаться безопасным отказом, а не частичным разрушительным преобразованием.

### 85.6. Приёмка

- Dry Run показывает ожидаемые изменения без изменения файлов.
- Backup создаётся до записи.
- Diff содержит все изменяемые файлы.
- Ошибка на середине миграции не оставляет проект в неописанном состоянии.
- Rollback возвращает исходное состояние или документирует точные исключения.

## 86. Deployment & Publishing Platform

### 86.1. Цель и границы

React Studio должна помогать готовить и публиковать приложения, но не обязана становиться хостинг-платформой. Deployment выполняется через внешние provider adapters, CLI или официальные API поставщиков.

### 86.2. Основные сущности

- Deployment Provider;
- Deployment Adapter;
- Deployment Profile;
- Environment Profile;
- Build Artifact;
- Deployment Target;
- Release Record;
- Deployment History;
- Rollback Plan.

### 86.3. Возможности

- Preview Deployment;
- Production Deployment;
- provider authentication;
- environment mapping;
- secret references;
- build artifact validation;
- deployment logs;
- release history;
- rollback, если поддерживается провайдером;
- domain/status metadata, если API провайдера это предоставляет;
- staged/canary rollout, если он поддерживается;
- deployment health checks.

### 86.4. Безопасный workflow

`Select Provider -> Authenticate -> Select Target -> Validate Build -> Map Environment -> Review Changes -> Confirm -> Deploy -> Verify -> Record Release`.

Секреты хранятся в Credential Vault или во внешнем secret manager. В интерфейсе показываются имя секрета и факт наличия значения, а не его содержимое. Изменение production environment требует отдельного подтверждения.

### 86.5. Ограничения

- Отсутствие provider adapter не блокирует ручной deployment.
- React Studio не хранит секреты в project metadata.
- Удаление интеграции не должно удалять deployment из аккаунта пользователя.
- Возможность rollback не показывается, если провайдер её не предоставляет.
- Статус deployment не выводится как успешный до получения достоверного результата.

## 87. Visual Regression & UI Testing

### 87.1. Цель

Visual Regression Testing должен защищать не только пользовательские проекты, но и саму React Studio: Canvas, Inspector, Component Library, Theme Manager, Custom Editors, responsive previews и главную оболочку.

### 87.2. Виды тестов

- Screenshot Regression;
- Component Visual Tests;
- Page / Route Visual Tests;
- Responsive Viewport Tests;
- Theme Regression (Light/Dark/High Contrast);
- Interaction State Snapshots;
- Accessibility Assertions;
- Visual Tests for Component Library and Storybook;
- Desktop Workbench Screenshot Tests.

Playwright предоставляет сравнение screenshot snapshots и параметры допустимого пиксельного различия. При этом официальная документация предупреждает, что результат зависит от ОС, браузера, версии, настроек и аппаратного окружения; поэтому baseline должен быть привязан к контролируемой тестовой среде [R31-07].

### 87.3. Baseline Management

Каждый baseline должен иметь:

- test ID;
- route/component;
- viewport;
- browser and OS version;
- theme;
- locale;
- scale/DPI;
- test data fixture;
- image hash;
- approval record.

Изменение baseline требует diff review и подтверждения. Автоматически обновлять все baseline после падения теста запрещено.

### 87.4. Diff & Review

Нужны:

- side-by-side comparison;
- overlay;
- pixel diff;
- region-based diff;
- threshold configuration;
- ignore masks только с обоснованием;
- expected/actual artifacts;
- approved baseline update.

### 87.5. Приёмка

- Каждый визуальный тест имеет стабильную тестовую среду.
- Изменение screenshot baseline требует явного одобрения.
- Система отличает случайный render noise от значимого layout regression настолько, насколько позволяют выбранные методы.
- Accessibility tests не заменяются pixel comparison.

## 88. Runtime & Performance Profiler

### 88.1. Цель

React Studio должна давать разработчику возможность анализировать производительность приложения и видеть взаимосвязь между React-компонентами, браузерным рендерингом, сетью и ресурсами.

### 88.2. Состав

- React Profiler;
- component render frequency;
- commit duration;
- browser main-thread activity;
- long tasks;
- layout and style recalculation;
- layout shifts;
- network waterfall;
- asset loading;
- bundle analysis;
- memory and heap diagnostics, если доступны;
- route-level performance;
- profiling session comparison.

React Developer Tools предоставляет компонентный инспектор и Profiler, а DevTools Protocol exposes browser runtime and performance data through protocol domains [R31-06][R31-02][R31-03][R31-04]. React Studio должна агрегировать эти источники, но не выдавать корреляцию за причинно-следственную связь без достаточных данных.

### 88.3. Performance Findings

Каждая рекомендация должна содержать:

- измеренный сигнал;
- источник и способ измерения;
- затронутую область;
- confidence;
- предполагаемую причину;
- возможное действие;
- риск предлагаемого изменения.

AI Performance Advisor может объяснять и предлагать оптимизации, но применяет их только через Patch Review и Safe Source Editing.

## 89. Extension Governance & Supply Chain Security

### 89.1. Цель

Каталог расширений должен иметь жизненный цикл доверия и качества, а не просто список пакетов для установки.

### 89.2. Обязательные данные пакета

- publisher identity;
- package ID and version;
- package hash;
- signature information, если применяется;
- source/repository provenance;
- license metadata;
- declared permissions;
- API compatibility;
- supported platforms;
- dependencies;
- support status;
- known advisories;
- publication and update history.

### 89.3. Governance lifecycle

- Publisher Verification;
- Package Validation;
- Signature/Integrity Validation;
- Vulnerability and Malware Scanning;
- Compatibility Certification;
- Install/Update Review;
- Security Advisory;
- Quarantine;
- Revocation;
- Emergency Disable;
- Rollback.

Наличие расширения в Open VSX или другом каталоге само по себе не должно считаться доказательством безопасности. Node.js Extension Host нельзя описывать как полноценную OS sandbox: в описанной Microsoft модели VS Code extension host обладает правами самого приложения и может читать/изменять файлы, обращаться к сети и запускать внешние процессы. Для React Studio это означает необходимость отдельной модели доверия, дополнительных ограничений и process isolation [R31-15].

### 89.4. UX требований безопасности

Перед установкой пользователь видит:

- кто издатель;
- источник пакета;
- совместимость с текущей версией React Studio;
- разрешения;
- необходимые зависимости;
- уровень доверия и известные риски;
- последствия обновления или удаления.

В UI должны быть доступны Trust, Disable, Quarantine и Report. Статус угрозы должен отличаться визуально и текстом, а не только цветом.

## 90. Multi-Window & Workspace Session Architecture

### 90.1. Цель

Полноценная многоконная среда нужна для нескольких мониторов, параллельных проектов и отдельных review/debugging workflows.

### 90.2. Сущности

- Application Instance;
- Window Session;
- Workspace Session;
- Editor Group State;
- Resource/Document Session;
- Layout Profile;
- Runtime Session;
- Remote Connection Session.

### 90.3. Требования

- Открытие нескольких окон IDE.
- Перенос Editor Groups между окнами в рамках поддерживаемой архитектуры.
- Независимое расположение панелей.
- Несколько workspace в разных окнах.
- Общие Document Sessions там, где один и тот же ресурс открыт в нескольких представлениях.
- Исключение конфликтующего параллельного редактирования.
- Восстановление окон и layout после перезапуска.
- Предупреждение о несохранённых изменениях перед закрытием.
- Безопасное поведение при закрытии remote или crashed window.

### 90.4. Приёмка

- Восстановление окна не создаёт дубликат документа с расходящимися состояниями.
- Закрытие одного окна не завершает процессы другого workspace без явной связи.
- Перенос панели не теряет пользовательские layout preferences.

## 91. Distribution, Updates & Support Lifecycle

### 91.1. Каналы выпуска

Предусмотреть каналы:

- Stable;
- Beta;
- Preview / Insiders;
- Emergency Security Update.

Конкретные названия могут измениться, но правила каналов должны быть определены до публичного распространения.

### 91.2. Обязательные функции

- signed application packages;
- update manifest;
- release notes;
- staged rollout;
- update verification;
- rollback/recovery;
- version compatibility checks;
- migration of user settings and metadata;
- offline/enterprise distribution mode;
- support matrix;
- end-of-support notifications;
- extension compatibility policy.

### 91.3. Hardware & OS Matrix

Должны быть определены минимальные и рекомендуемые требования для Windows, macOS и Linux, архитектур x64/ARM64, объёмов RAM, дискового пространства и размеров workspace. Значения должны утверждаться по результатам измерений и тестов, а не задаваться предположительно.

Необходимо определить эталонные тестовые профили:

- **Baseline workstation** — типовой небольшой React-проект;
- **Standard workstation** — средний проект с Canvas, TypeScript, тестами и dev server;
- **Large workspace** — monorepo с несколькими проектами, большим dependency graph и несколькими runtime sessions;
- **Remote workspace** — проект в SSH/WSL/container среде с измерением latency и reconnect behavior.

Для каждого профиля измеряются startup time, idle memory, indexing time, editor responsiveness, Canvas interaction latency, build orchestration overhead и recovery time. Целевые числовые значения утверждаются после воспроизводимых измерений.

### 91.4. Versioning & Compatibility Policy

Нужно определить совместимость не только для внешних библиотек, но и для внутренних контрактов React Studio:

- Code-OSS Base Version / upstream commit;
- React Studio Product Version;
- React Studio Core API;
- Module API;
- Adapter API;
- RSXS API;
- Extension API compatibility range;
- Project Metadata Schema;
- Migration Schema;
- UI System / Design Tokens API;
- Remote Agent Protocol;
- Runtime Inspection Provider API.

Для каждой версии публикуются compatibility matrix, deprecation policy и migration notes. Breaking changes требуют major API version или versioned migration. Несовместимый модуль/адаптер не должен активироваться молча.

### 91.5. Feature Flags & Progressive Availability

Feature Flags управляют состоянием разработки и поставки функций:

- Internal / Developer Preview;
- Experimental;
- Public Preview;
- Stable;
- Deprecated;
- Disabled / Killed.

Flag может иметь scope продукта, пользователя, workspace или экспериментальной группы, но не должен скрыто менять исходники проекта. Каждая функция должна иметь owner, описание, rollout rule, dependencies, fallback, telemetry policy (если применимо), kill switch и срок пересмотра. Отключение экспериментальной функции не должно портить project data, React Studio metadata или сохранённый layout.

Feature Flags не заменяют Adapter Capability Engine: flag управляет выпуском функции в продукте, capability описывает фактическую поддержку конкретной операции для конкретного проекта и toolchain.

### 91.6. Support Lifecycle

Каждый поддерживаемый компонент имеет статус Stable, Preview, Experimental, Deprecated, Unsupported. Для deprecated технологии требуется срок поддержки, предупреждение и migration path. Снятие поддержки требует change record и тестов миграции.

### 91.7. Product Licensing Boundary

Лицензирование, активация и коммерческие тарифы должны быть отделены от архитектуры проектов и runtime toolchains. До утверждения бизнес-модели лицензирование не должно блокировать проектные файлы, экспорт исходников, локальное восстановление или доступ к пользовательским данным.

Если будет принято решение о коммерческой активации, нужно отдельно определить:

- license entitlement model;
- online/offline activation;
- privacy and identity boundaries;
- device transfer and recovery;
- grace period for temporary network outage;
- behavior when subscription/license expires;
- enterprise deployment mode;
- support and billing integration.

Ни одна из этих функций не должна реализовываться как скрытая зависимость пользовательского проекта от сервиса лицензирования React Studio.

---

# ЧАСТЬ XI. UI/UX ARCHITECTURE, DESIGN SYSTEM И UX ENGINEERING

Эта часть делает UI/UX нормативной частью Master Technical Specification. Она не использует ранее подготовленную UI/UX-спецификацию v2.0. Требования основаны на самом Master TS v3.0, переданном дополнительном докладе и проверенных официальных первичных источниках. Подробный screen-by-screen design handoff может оформляться в отдельной companion UI/UX Design Specification по правилам § 104; его отсутствие не отменяет обязательные поведенческие и accessibility requirements данной части.

## 92. Что означает добавить UI и UX в React Studio

UI и UX тесно связаны, но это разные области.

**UI (User Interface)** определяет, как интерфейс выглядит и из каких элементов состоит: окна, панели, навигация, редакторы, кнопки, поля, таблицы, деревья, цвета, типографика, иконки, визуальные состояния и анимации.

**UX (User Experience)** определяет, как пользователь решает задачи: куда он идёт, как понимает возможности, что происходит после действия, как система сообщает об ошибках, как предотвращаются потери данных, насколько легко изучить и выполнить рабочий процесс.

Для React Studio недостаточно добавить в техническое задание перечень экранов или набор цветовых токенов. При этом Master Technical Specification v3.1 уже задаёт основу собственной оболочки и UI System в §5, §55, §69, §71 и Приложении K, включая Main Toolbar, Workbench composition и правила React Studio UI System. Поэтому новые положения этого доклада должны расширять и детализировать существующую основу, а не создавать вторую конкурирующую спецификацию интерфейса. Настоящий доклад опирается на Master TS v3.1 и согласованные архитектурные решения; отдельные ранее подготовленные UI/UX-документы в качестве источника не использовались.

Нужны три взаимосвязанных уровня:

1. **UI/UX requirements в Master TS** — обязательные технические, поведенческие и проверяемые требования к интерфейсу.
2. **React Studio Design System** — токены, компоненты, паттерны, темы, правила адаптации и интерфейсный API.
3. **UI/UX Design Specification** — отдельный сопутствующий документ с экранными спецификациями, сценариями, wireframes, mockups, состояниями и handoff-материалами.

Master TS должен определять, что система обязана делать и как это проверяется. Companion UI/UX Specification должна определять конкретную экранную композицию и визуальные решения. Отдельная спецификация не должна становиться заменой архитектурных контрактов Master TS.

## 93. UI-архитектура: собственная оболочка поверх Code-OSS

### 93.1. Общий подход

React Studio должна иметь собственную визуальную идентичность, но не должна отбрасывать сильные стороны Code-OSS Workbench.

Нужно совместить:

- знакомую IDE-модель: Activity Bar, Explorer, Editor Groups, Terminal, Problems, Search, SCM и Status Bar;
- собственные React Studio workspaces и основные workflows;
- собственные визуальные рабочие области: Canvas, Component Tree, Inspector, Component Diagram, Asset Manager, Animation Editor и Runtime Inspection;
- собственную UI System и дизайн-токены;
- platform-aware поведение окон и системных меню.

Официальный Extension API описывает contribution points для view containers, views, Webviews и status bar contributions. Их следует использовать там, где они покрывают нужный сценарий [R31-08][R31-09]. Если требуется изменить глобальное поведение или структуру самого Workbench, это должно выполняться контролируемым fork Code-OSS, а не хаками через произвольный DOM/CSS расширений.

### 93.2. Три уровня UI customization

| Уровень | Где применяется | Правило |
|---|---|---|
| Native Workbench Contributions | Views, commands, menus, status, themes, editors | Приоритетный способ |
| React Studio Custom Editors / Webviews | Canvas, Inspector surfaces, Diagram, Form/Chart/Animation editors | Использовать для самостоятельных специализированных интерфейсов |
| Controlled Code-OSS Fork | Глобальная Shell, top-level layout, глубокие изменения Workbench | Ограниченные патчи с upstream policy |

### 93.3. Запрет на параллельную IDE

Нельзя строить весь интерфейс React Studio как одну большую React Webview, внутри которой заново реализуются вкладки, панели, дерево файлов, терминал, поиск, настройки и редактор кода.

Нельзя поддерживать две конкурирующие системы:

- Code-OSS Workbench;
- отдельный самописный Workbench React Studio.

React Studio добавляет продуктовые поверхности и workflows к Workbench, а не заменяет базовую IDE второй независимой IDE.

## 94. UX-архитектура и пользовательские задачи

### 94.1. Пользовательские профили

UX должен учитывать не только должность, но и тип выполняемой работы.

| Профиль | Главные задачи | Основной фокус |
|---|---|---|
| Code-first React Developer | Код, refactoring, debug, test, Git | Code Workspace |
| Visual React Developer | Canvas, Component Tree, Inspector, source mapping | Visual Workspace |
| Hybrid Developer | Переключение Code <-> Canvas <-> Runtime | Синхронные представления |
| Component Library Author | Components, stories, tokens, docs, publish | Component Workspace |
| QA / Reviewer | Diff, tests, visual regression, diagnostics | Review & Testing |
| Platform / Tooling Engineer | Adapters, builds, profiles, migrations | Toolchain Workspace |
| Extension Author | Extension API, manifest, test host, compatibility | Extension Development |

Профили не должны быть закрытыми ролями. Любой пользователь может переключаться между рабочими сценариями и настраивать Workbench.

### 94.2. UX-принципы

1. **Task-oriented navigation.** Навигация строится вокруг задач, а не внутренних названий пакетов.
2. **Progressive disclosure.** Простые действия видимы сразу; редко используемые и рискованные настройки раскрываются по запросу.
3. **Keyboard-first, pointer-friendly.** Все частые операции доступны через клавиатуру, но мышь остаётся полноценным способом работы.
4. **Consistent command model.** Команда имеет одинаковое название и результат независимо от места вызова.
5. **Visible system state.** Пользователь всегда понимает, открыт ли проект, идёт ли сборка, активен ли remote connection, есть ли unsaved changes.
6. **Safe by default.** Разрушительные и внешние операции требуют предварительного просмотра и понятного подтверждения.
7. **Undo and recovery.** Где операция допускает обратимость, должен быть понятный путь отмены.
8. **Explainable limitations.** Disabled/Partial/Read-only capabilities должны иметь конкретное объяснение.
9. **No hidden automation.** Система не выполняет установку зависимостей, миграцию, deployment или shell command скрытно.
10. **Consistent information density.** Интерфейс профессиональной IDE может быть плотным, но иерархия, группировка и визуальный ритм должны оставаться предсказуемыми.

### 94.3. Информационная архитектура

Предлагаемая верхнеуровневая модель рабочих областей:

- **Start / Projects** — открытие, создание и недавние проекты;
- **Code** — Explorer, Source Editor, Search, Terminal;
- **Visual** — Canvas, Component Tree, DOM/Native Tree, Inspector;
- **Runtime** — Preview, Browser DevTools, Network, Console, Performance;
- **Build & Run** — Build, Task Runner, Runtime Sessions, Artifacts;
- **Test & Debug** — Test Explorer, Debugger, Coverage;
- **Source Control** — Git, Diff, Merge, History;
- **Assets & Content** — Asset Manager, Content Studio, Templates;
- **Platform** — Framework, Native, Remote, SDK/Toolchain status;
- **AI** — Assistant, Agent, Plan, Patch Review;
- **Extensions** — Modules, Adapters, Registry, Governance;
- **Settings** — Preferences, Profiles, Keybindings, Accessibility.

Это логическая карта. Она не требует размещать все разделы одновременно на экране. Workbench Layout Profiles позволяют включать нужные рабочие области без дублирования функциональности.

## 95. React Studio Design System

### 95.1. Назначение

React Studio должна иметь собственную Design System, которая задаёт единый визуальный и поведенческий язык для:

- основной Workbench оболочки;
- React Studio Custom Editors;
- Canvas и Inspector;
- панелей модулей;
- Settings Workspace;
- wizard и dialogs;
- onboarding и empty states;
- встроенных и сторонних UI contributions.

Design System не должна превращаться в альтернативный набор компонентов для текстового редактора. Code Editor остаётся в рамках Code-OSS editor platform и её механизмов theming/configuration.

### 95.2. Слои Design System

1. **Design Tokens** — цвета, типографика, размеры, spacing, elevation, motion, focus, density.
2. **Primitives** — Button, IconButton, Input, Select, Checkbox, Toggle, Tooltip, Badge, Divider, Surface.
3. **Composite Components** — Toolbar, Search Field, Tree Item, Tabs, Data Table, Inspector Field, Property Row, Dialog, Menu.
4. **Interaction Patterns** — command execution, selection, bulk edit, drag/drop, async operation, conflict resolution.
5. **Product Patterns** — Project Wizard, Adapter Setup, Build Report, AI Patch Review, Migration Review, Deployment Review.
6. **Workbench Integration** — tokens and component styles mapped to host theme APIs and Custom Editor surfaces.

### 95.3. Token categories

Токены должны быть семантическими, а не привязанными только к конкретной палитре:

- color: canvas, surface, elevated surface, text, muted text, border, focus, accent, success, warning, danger, info;
- typography: family, size, weight, line height, letter spacing, code font;
- spacing: base unit and scale;
- sizing: control heights, icon sizes, hit areas, panel minimums;
- radius: control, card, popup, dialog;
- elevation: layers, popovers, dialogs;
- motion: duration, easing, reduced-motion fallback;
- focus: outline, offset, contrast;
- density: comfortable, compact, touch;
- z-index/layering: menu, tooltip, popover, modal, overlay.

Финальные числовые значения и цвета утверждаются в UI/UX Design System после прототипирования и accessibility review. В этом докладе не закрепляется конкретная цветовая палитра как окончательное бренд-решение.

### 95.4. Формат токенов

Рекомендуется хранить design tokens в машиночитаемом формате с именованными группами, алиасами и темами, обеспечив экспорт в CSS variables и формат, пригодный для дизайнерских инструментов.

Design Tokens Format Module 2025.10 опубликован Design Tokens Community Group при W3C; сам документ прямо указывает, что это отчёт Community Group, а не W3C Standard и не документ W3C Standards Track. Его можно использовать как межинструментальный формат обмена, не объявляя обязательным веб-стандартом [R31-10].

Пример логической структуры:

```text
packages/
  design-tokens/
    src/
      core/
      semantic/
      themes/
        light/
        dark/
        high-contrast/
      density/
      platform/
    schema/
    generated/
  ui/
    primitives/
    composites/
    patterns/
    docs/
    tests/
  icons/
  theme-bridge/
  workbench-contributions/
```

Названия и границы пакетов должны быть согласованы с существующим repository structure v3.0; это логическая схема, а не требование создать именно эти директории без архитектурного review.

### 95.5. Theme Bridge

Theme Bridge отвечает за согласование:

- React Studio tokens;
- Code-OSS theme colors;
- editor semantic colors;
- Custom Editor CSS variables;
- component states;
- system light/dark preferences;
- high contrast.

Изменение темы должно обновлять все React Studio поверхности последовательно, без смешивания старых и новых токенов в разных вкладках.

## 96. UI Component Library и Contribution API

### 96.1. Базовые компоненты

Библиотека должна описывать единые варианты, размеры, состояния, keyboard behavior, accessibility semantics и loading/error states для следующих семейств:

- buttons and toolbars;
- text inputs and code-like inputs;
- select / combobox / autocomplete;
- checkbox / radio / toggle;
- tabs and segmented controls;
- menus and context menus;
- dialogs and confirmation surfaces;
- popovers and tooltips;
- trees and outlines;
- tables and data grids;
- property inspectors;
- splitters and docking controls;
- notifications and progress;
- badges and status indicators;
- empty states and skeletons;
- diff and review controls;
- color, spacing and asset controls;
- accessible chart and timeline surfaces.

### 96.2. Component Contract

Каждый компонент должен иметь:

- stable component ID;
- typed props;
- variants and sizes;
- enabled/disabled/loading/read-only states;
- focus and keyboard rules;
- accessible name/description;
- validation behavior;
- error handling;
- theme tokens;
- responsive/density behavior;
- unit and interaction tests;
- documentation and usage examples.

### 96.3. Contribution API для модулей

Модуль может регистрировать UI contribution, например:

- View Container;
- Tree View;
- Panel View;
- Editor Provider;
- Custom Editor;
- Command;
- Menu Item;
- Context Menu Action;
- Status Item;
- Settings Contribution;
- Wizard Step;
- Inspector Section;
- Dashboard Card;
- Runtime Tool Panel.

Каждый contribution объявляет placement, visibility condition, required capability, accessibility metadata, activation rule, permission needs и graceful fallback.

Модуль не должен напрямую менять внутренний DOM другого модуля, обходить layout manager или регистрировать глобальные стили с непредсказуемым влиянием на приложение.

## 97. UX Workflow Design

### 97.1. Основные пользовательские потоки

UI/UX Design Specification должна детально описать как минимум следующие workflows:

1. First Launch -> Welcome -> Create/Open Project.
2. Project Detection -> Recipe/Compatibility Summary -> Workspace Ready.
3. Select Component -> Canvas -> Inspector -> Safe Source Patch -> Validation.
4. Open Resource -> Open With -> Change Editor Provider -> Shared Document Session.
5. Run -> Preview -> Inspect Element -> React Component -> Source.
6. Build -> Build Report -> Open Diagnostic -> Fix -> Rebuild.
7. Test -> Test Explorer -> Failed Test -> Debug Test -> Result.
8. Add Dependency -> Impact Preview -> Confirm -> Install -> Validate.
9. Install Adapter/Extension -> Trust Review -> Capability Activation -> Health Check.
10. Migrate Project -> Dry Run -> Diff -> Backup -> Apply -> Validate.
11. Deploy -> Environment Review -> Secret Reference -> Approval -> Deployment Result.
12. Remote Connect -> Trust Remote -> Open Workspace -> Forward Port -> Disconnect.
13. AI Ask -> Plan -> Context Review -> Tool Permission -> Patch Review -> Apply -> Test.
14. Recover Session -> Restore Workspace -> Resolve External File Conflict.

### 97.2. UX Contract для любой команды

Каждая команда, которая доступна пользователю, должна иметь:

- понятное название и описание;
- источник вызова: menu, toolbar, context menu, shortcut, command palette;
- preconditions;
- required capability;
- permission requirements;
- confirmation rule;
- progress state;
- success result;
- actionable error state;
- cancellation behavior;
- undo/rollback, если возможно;
- audit/log event, если операция чувствительная.

Кнопка или команда не должна существовать в состоянии, когда действие гарантированно невозможно, без объяснения причины и альтернативы.

## 98. Состояния интерфейса и обратная связь

### 98.1. Общая матрица состояний

Каждый ключевой UI-компонент и workflow должен определить релевантные состояния:

- Initial;
- Loading;
- Skeleton;
- Ready;
- Empty;
- Empty Search Results;
- Partial Data;
- Read-only;
- Disabled;
- Unsupported;
- Experimental;
- Permission Required;
- Waiting for Approval;
- Running;
- Cancelling;
- Success;
- Warning;
- Error;
- Offline;
- Reconnecting;
- Conflict;
- Stale Data;
- Dirty / Unsaved;
- Recovering;
- Failed Recovery.

Не требуется визуально реализовывать каждое состояние для каждого контрола, если оно не имеет смысла. Но каждый бизнес-workflow должен перечислить все возможные состояния и переходы.

### 98.2. Ошибки

Ошибка должна сообщать:

1. Что произошло.
2. Какой ресурс или действие затронуты.
3. Что пользователь может сделать дальше.
4. Что уже было изменено.
5. Можно ли безопасно повторить действие.
6. Есть ли rollback или recovery.

Технический stack trace доступен для диагностики, но не заменяет понятного пользовательского сообщения.

### 98.3. Confirmation Policy

Подтверждение необходимо для действий, которые:

- удаляют или массово перезаписывают файлы;
- меняют зависимости или lockfile;
- запускают непроверенный код;
- выполняют deployment в production;
- отправляют данные внешнему сервису;
- удаляют данные/backup;
- изменяют права и trust settings;
- выполняют AI patch с существенным воздействием.

Нельзя запрашивать подтверждение для каждого безопасного действия: чрезмерные диалоги формируют fatigue и ухудшают безопасность. Для обратимых низкорисковых операций следует предпочитать Undo/Preview вместо модального подтверждения.

## 99. Экранные области и требования к UX

Это перечень областей, которые должны иметь отдельные UX flows и состояние в UI/UX Design Specification. Он не является требованием одновременно показывать все панели.

| Область | UX-задача | Ключевые состояния |
|---|---|---|
| Welcome / Start | Быстро открыть или создать проект | No recent projects, loading, missing path |
| Project Wizard | Выбрать совместимый recipe | validation, tool missing, conflicts |
| Explorer | Найти файлы и структуры | empty, filtered, loading, permission denied |
| Source Editor | Эффективное редактирование | dirty, readonly, diagnostics, conflict |
| Canvas | Понять и изменить визуальную структуру | rendering, selecting, stale mapping, unsupported |
| Inspector | Изменить свойства осознанно | mixed values, inherited, invalid, readonly |
| Component Tree | Навигация и выбор | large tree, lazy load, no mapping |
| Multi-Editor | Переключить представление ресурса | provider unavailable, shared dirty state |
| Runtime Inspection | Диагностировать приложение | not connected, target lost, no source map |
| Build & Run | Запустить и собрать проект | queued, running, failed, cancelled |
| Test Explorer | Найти и запустить тесты | undiscovered, running, failed, flaky |
| Debugger | Понять runtime state | disconnected, paused, exception, terminated |
| Git / Review | Понять изменения | clean, staged, conflict, detached head |
| Assets | Найти и преобразовать медиа | unsupported format, missing file, import conflict |
| Migration | Безопасно изменить структуру проекта | dry run, conflict, failed, rollback |
| Deployment | Опубликовать артефакт | unauthorized, review, deploying, failed |
| Extensions | Установить безопасную интеграцию | unverified, incompatible, quarantined |
| AI | Делегировать задачу с контролем | planning, tool approval, patch review, blocked |
| Settings | Найти и изменить опцию | inherited, locked, overridden, invalid |
| Remote | Управлять remote environment | connecting, trust required, disconnected |

## 100. Responsive и platform-aware UI

### 100.1. Desktop-first, но не fixed-size

React Studio остаётся desktop-first IDE. Это не означает, что окно должно быть жёстко привязано к одному размеру. Workbench должен перестраиваться при изменении доступной ширины, высоты, масштаба дисплея и состава панелей.

### 100.2. Принципы адаптации

- Основной Editor Group не должен терять рабочее пространство из-за множества открытых панелей.
- Inspector и второстепенные views могут переходить в скрываемую/перемещаемую область.
- При малой ширине должны включаться компактные подписи и сокращённые toolbars.
- Для плотных таблиц должен применяться горизонтальный scroll или альтернативная карточная проекция, если она сохраняет информацию.
- Диалог не должен выходить за пределы доступной рабочей области.
- Drag-and-drop должен иметь клавиатурную альтернативу.
- При переносе окна между мониторами должно сохраняться корректное масштабирование.
- Layout Profiles могут иметь compact/comfortable density.

### 100.3. OS integration

Для Windows, macOS и Linux определить platform-specific behavior:

- title bar and window controls;
- application menu conventions;
- keyboard shortcuts;
- native file dialogs;
- drag-and-drop;
- notifications;
- high-DPI scaling;
- full-screen behavior;
- multi-monitor restore;
- native accessibility tree;
- theme preference integration.

Необходимо следовать системным конвенциям там, где они повышают предсказуемость. Apple Human Interface Guidelines подчёркивают работу с большими дисплеями, несколькими окнами, меню, shortcut и настройкой пространства; Windows Fluent guidance включает навигацию, layout, typography, motion, usability и accessibility [R31-11][R31-12].

### 100.4. Touch и pen

Touch не является основным способом работы IDE, однако основные операции на совместимых устройствах должны иметь разумные target sizes и не зависеть от hover. Pen support для Canvas и selection можно вынести в отдельный capability.

## 101. Accessibility & Inclusive UX

### 101.1. Нормативная база

Для веб-поверхностей React Studio, Custom Editors и Webviews рекомендуется базовый уровень WCAG 2.2 AA. WCAG 2.2 является W3C Recommendation от 12 декабря 2024 года [R31-13].

Для сложных интерактивных widgets нужно применять проверенные keyboard interaction patterns WAI-ARIA Authoring Practices Guide; WAI отмечает, что ARIA сама по себе не добавляет поведение клавиатуры, поэтому focus management и keyboard support должны реализовываться явно [R31-14].

Для native shell дополнительно проверяются accessibility APIs соответствующей ОС и взаимодействие с системными screen readers. Для Webviews и Custom Editors также обязательны CSP, изоляция контекста и ограниченный bridge к привилегированным API; рекомендации Electron по безопасности отдельно подчёркивают необходимость sandboxing и запрет на раскрытие необработанных privileged APIs недоверенному web content [R31-16]. Разделение main и renderer processes должно соответствовать фактической модели Electron, а не только абстракциям React Studio [R31-17].

### 101.2. Обязательные требования

- Полное управление основными функциями с клавиатуры.
- Видимый и предсказуемый focus indicator.
- Никаких keyboard traps.
- Правильные accessible names/roles/states.
- Screen reader announcements для важных состояний и прогресса.
- Контраст текста и интерактивных элементов в соответствии с WCAG 2.2 AA.
- Цвет не является единственным способом передачи статуса.
- Поддержка zoom/text scaling.
- Reduced Motion.
- High Contrast Theme.
- Альтернативы drag-only операциям.
- Корректная семантика tree, tabs, dialog, menu, grid и toolbar.
- Accessibility validation для Canvas selection и визуальных overlay.
- Accessible descriptions для графиков и timeline.

### 101.3. IDE-specific accessibility

Особое внимание:

- Editor Groups и tabs;
- Tree Views и Component Tree;
- Canvas selection outlines;
- Inspector fields;
- Diff/merge panels;
- dialogs and notifications;
- terminal and debug controls;
- visual drag-and-drop editors;
- color pickers and timeline controls.

Визуальный Canvas не должен быть единственным способом выбрать компонент. Те же действия должны быть доступны через Component Tree, keyboard commands и source navigation.

### 101.4. Accessibility acceptance

- Smoke test с keyboard-only для основных workflows.
- Проверка screen readers на поддерживаемых ОС.
- Автоматические accessibility tests там, где применимо.
- Ручной review сложных widgets.
- Проверка темы High Contrast и zoom.
- Проверка reduced motion.

## 102. UI/UX Quality Engineering и Design QA

### 102.1. Качество UI нельзя проверять только screenshot-ами

Нужны четыре независимые линии контроля:

1. **Visual QA** — визуальное совпадение с утверждённой системой и макетами.
2. **Interaction QA** — правильное поведение, состояния и переходы.
3. **Accessibility QA** — клавиатура, semantics, screen readers, contrast.
4. **Usability QA** — понятность и эффективность реальных сценариев.

Visual Regression не заменяет UX testing. Автоматический тест может подтвердить пиксельное совпадение, но не доказывает, что пользователь понимает, как решить задачу.

### 102.2. Обязательные тесты

- Component unit tests;
- interaction tests;
- keyboard navigation tests;
- accessibility automation;
- visual regression;
- cross-platform render checks;
- viewport/density tests;
- usability task tests;
- error/recovery scenarios;
- module disable/uninstall layout recovery;
- theme consistency tests.

### 102.3. Design QA workflow

`Design Spec -> Implementation -> Component Tests -> Interaction Tests -> Accessibility Audit -> Visual Regression -> Usability Review -> Release Gate`.

Каждое значимое UI изменение должно содержать ссылки на требование, design artifact, changed components, test results и известные ограничения.

## 103. User Research, Usability Testing и UX Metrics

### 103.1. Пользовательское тестирование

Перед принятием крупных навигационных или workflow решений необходимо проверять реальные пользовательские задачи на прототипах или работающей сборке.

Типы исследований:

- moderated usability tests;
- unmoderated task tests;
- expert review;
- keyboard-only walkthroughs;
- accessibility testing;
- onboarding comprehension tests;
- workflow timing and error analysis.

### 103.2. Метрики

Разрешено измерять агрегированные и privacy-preserving показатели, например:

- task completion rate;
- time-on-task;
- error rate;
- recovery success;
- repeated navigation loops;
- feature discoverability;
- onboarding completion;
- crash-free sessions;
- extension activation failures.

Телеметрия должна быть документирована, прозрачна, минимизирована и управляться политикой Privacy & Security. Содержимое исходников, пути к приватным проектам, секреты и prompts не должны передаваться как продуктовая аналитика по умолчанию.

### 103.3. Definition of UX Done

UX считается готовым, если:

- сценарий имеет определённого пользователя и цель;
- пользователь понимает текущий контекст;
- все ключевые состояния и ошибки описаны;
- есть keyboard alternative;
- опасные действия защищены;
- доступность проверена;
- usability review не выявил блокирующих проблем;
- есть критерии приёмки и regression coverage.

## 104. UI/UX Design Specification как сопутствующий документ

### 104.1. Почему нужен отдельный документ

Master Technical Specification не должен содержать сотни страниц конкретных макетов, пиксельных размеров каждого компонента, вариантов экранов и анимационных раскадровок. Это превратит технический документ в трудно поддерживаемый UI-каталог.

Рекомендуется вести отдельный companion document: **React Studio UI/UX Design Specification**.

Он должен быть подчинён Master TS и ссылаться на его requirement IDs.

### 104.2. Предлагаемая структура Companion UI/UX Specification

1. Document Governance & Traceability.
2. Product UX Principles and User Profiles.
3. Information Architecture.
4. Navigation Model and Workbench Areas.
5. Visual Identity and Design Direction.
6. Design Tokens and Themes.
7. Base Components.
8. Composite Components and Patterns.
9. Application Shell and Main Toolbar.
10. Welcome, Project Creation and Project Opening.
11. Explorer, Search and Navigation.
12. Source Editor and Multi-Editor.
13. Canvas and Component Tree.
14. Inspector and Property Editing.
15. Runtime Inspection and Preview.
16. Build, Run and Diagnostics.
17. Testing, Debugging and Git.
18. Assets, Content and Visual Production Tools.
19. AI Assistant and Patch Review.
20. Extensions, Adapters and Module Management.
21. Remote Development, Migration and Deployment.
22. Settings, Profiles and Personalization.
23. Errors, Recovery and Notifications.
24. Accessibility and Keyboard Interaction.
25. Responsive, Multi-window and Platform Adaptation.
26. Motion and Microinteractions.
27. Component State Matrix.
28. User Flow Catalogue.
29. Visual QA and Usability Test Plan.
30. Master TS Traceability Register.

### 104.3. Связь документов

- Master TS задаёт обязательное поведение и технические контракты.
- UI/UX Specification задаёт конкретное экранное представление и interaction detail.
- Design System source package является реализацией токенов и UI компонентов.
- Figma или другой дизайн-инструмент хранит визуальные артефакты и прототипы, но не заменяет нормативные тексты.
- Любое расхождение между макетом и Master TS должно проходить Change Request.

## 105. Интеграция UI/UX с новыми платформенными подсистемами

Новые подсистемы должны иметь полноценный интерфейсный сценарий, а не только backend contract.

| Подсистема | Обязательные UX поверхности |
|---|---|
| Remote Development | Connect wizard, trust prompt, remote status, forwarded ports, reconnect |
| Browser DevTools | Inspect mode, elements, React tree, Console, Network, Performance |
| Project Migration | Analysis report, plan, dry run, diff, backup, progress, rollback |
| Deployment | Provider selection, environment mapping, secret references, release history |
| Visual Regression | Baseline manager, diff viewer, approval, test report |
| Performance Profiler | Recording controls, flame/timeline view, component attribution, findings |
| Extension Governance | Publisher details, permissions, trust state, quarantine, advisories |
| Multi-window | Window/workspace switcher, restore, move editor/view, unsaved state |
| Distribution | Update state, release notes, channel, rollback/recovery |

Для каждой поверхности определить initial/loading/empty/working/success/warning/error/permission/conflict/recovery states, если они применимы.



# ЧАСТЬ XII. ИНТЕГРАЦИЯ, ПРИЁМКА И УПРАВЛЕНИЕ v3.1

## 106. Критерии приёмки новых подсистем и UI/UX v3.1

Дополнительные критерии используют отдельный глобально уникальный namespace `AC-31-*`. Все определения включены в реестр критериев приёмки v3.1; повторное упоминание идентификатора допускается только как ссылка на единственное определение.

### 106.1. Remote Development

- **AC-31-REMOTE-001** — система различает local и remote workspace.
- **AC-31-REMOTE-002** — remote build/test commands выполняются в remote environment.
- **AC-31-REMOTE-003** — потеря соединения не удаляет unsaved buffers.
- **AC-31-REMOTE-004** — port forwarding показывает процесс, порт и действие остановки.
- **AC-31-REMOTE-005** — trust и permissions применяются к удалённому окружению.

### 106.2. Runtime Inspection

- **AC-31-RUNTIME-001** — Inspect Element выделяет выбранный DOM node.
- **AC-31-RUNTIME-002** — Network panel показывает request lifecycle и ошибки.
- **AC-31-RUNTIME-003** — runtime errors переходят к source location при корректных source maps.
- **AC-31-RUNTIME-004** — DOM node, React Component и AST node остаются разными сущностями.
- **AC-31-RUNTIME-005** — отсутствие надёжного mapping отображается как limitation, а не как точная связь.

### 106.3. Migration

- **AC-31-MIGRATION-001** — Dry Run не изменяет проект.
- **AC-31-MIGRATION-002** — перед применением создаётся restore point/backup.
- **AC-31-MIGRATION-003** — все изменяемые файлы показываются в Diff Review.
- **AC-31-MIGRATION-004** — failed migration имеет rollback или документированный recovery path.
- **AC-31-MIGRATION-005** — unknown constructs не уничтожаются автоматически.

### 106.4. Deployment

- **AC-31-DEPLOY-001** — deployment profile валидируется до запуска.
- **AC-31-DEPLOY-002** — production deployment требует явного подтверждения.
- **AC-31-DEPLOY-003** — secrets не раскрываются в UI, logs и metadata.
- **AC-31-DEPLOY-004** — deployment history хранит статус, артефакт и provider reference.
- **AC-31-DEPLOY-005** — rollback показывается только при поддержке провайдера.

### 106.5. Visual Regression

- **AC-31-VISUAL-001** — baseline закреплён за тестовой средой.
- **AC-31-VISUAL-002** — failed comparison показывает expected/actual/diff.
- **AC-31-VISUAL-003** — baseline update требует approval.
- **AC-31-VISUAL-004** — theme и viewport matrix включены в visual tests.
- **AC-31-VISUAL-005** — visual tests не считаются заменой accessibility tests.

### 106.6. Performance

- **AC-31-PERF-001** — profiling session имеет источник измерений и runtime target.
- **AC-31-PERF-002** — React commits и browser events не смешиваются без явной корреляции.
- **AC-31-PERF-003** — рекомендации показывают измеренные сигналы и confidence.
- **AC-31-PERF-004** — AI optimization проходит Patch Review.

### 106.7. Extension Governance

- **AC-31-EXTGOV-001** — пакет показывает publisher, version, hash/provenance и permissions.
- **AC-31-EXTGOV-002** — несовместимый пакет не активируется молча.
- **AC-31-EXTGOV-003** — package quarantine отключает вклад пакета без удаления project source.
- **AC-31-EXTGOV-004** — emergency disable и rollback доступны уполномоченному пользователю.
- **AC-31-EXTGOV-005** — наличие пакета в registry не обозначается как гарантия безопасности.

### 106.8. Multi-window и Updates

- **AC-31-WINDOW-001** — несколько окон могут работать с разными workspace.
- **AC-31-WINDOW-002** — общая Document Session не расходится между views/windows.
- **AC-31-WINDOW-003** — восстановление сохраняет dirty state или явно предупреждает о потерях.
- **AC-31-UPDATE-001** — update package проверяется до установки.
- **AC-31-UPDATE-002** — failed update имеет recovery/rollback strategy.
- **AC-31-UPDATE-003** — release channel и support status видимы пользователю.

### 106.9. UI/UX

- **AC-31-UI-001** — все ключевые пользовательские workflows имеют описанные flows, preconditions, success и error states.
- **AC-31-UI-002** — основная оболочка и Custom Editors используют общую semantic token system.
- **AC-31-UI-003** — UI components имеют описанные variants, states и keyboard rules.
- **AC-31-UI-004** — пользователь может выполнить ключевые действия без мыши.
- **AC-31-UI-005** — disabled/partial capabilities имеют видимое объяснение.
- **AC-31-UI-006** — для destructive и external actions определены confirmation/undo rules.
- **AC-31-UI-007** — основные интерфейсы проходят WCAG 2.2 AA-oriented review.
- **AC-31-UI-008** — High Contrast и Reduced Motion support проверены.
- **AC-31-UI-009** — screen reader проверка выполнена на поддерживаемых ОС.
- **AC-31-UI-010** — изменения ключевых экранов проходят visual regression.
- **AC-31-UI-011** — критические workflows проходят usability test.
- **AC-31-UI-012** — изменения UI имеют traceability к Master TS requirements.
- **AC-31-UI-013** — интерфейс адаптируется к resizing, DPI и нескольким мониторам.
- **AC-31-UI-014** — пользователь видит состояния loading, error, conflict, recovery и offline, где они применимы.
- **AC-31-UI-015** — React Studio Webviews не имеют произвольного доступа к privileged APIs.

## 107. Roadmap дополнительных направлений

Предлагаемый порядок учитывает зависимости и не означает, что все функции выпускаются одновременно.

| Этап | Объём | Зависимости |
|---|---|---|
| A0 | UX architecture, Design System contracts, accessibility baseline | Сразу, параллельно с core foundation |
| A1 | UI component primitives, interaction contracts, design QA pipeline | A0 |
| A2 | Runtime Inspection MVP, visual regression for React Studio | A0, existing Preview and source mapping |
| A3 | Project Migration Engine MVP | Project Detector, AST, backup/recovery, adapters |
| A4 | Remote Development MVP (WSL first, then SSH/containers) | Process Supervisor, workspace abstractions, trust |
| A5 | Deployment MVP | Build Orchestrator, artifacts, Credential Vault |
| A6 | Extension Governance | Registry, signing/integrity, permissions |
| A7 | Performance Profiler | Runtime Inspection, browser adapter, React DevTools integration |
| A8 | Multi-window/session expansion | Document Session, lifecycle, recovery |
| A9 | Enterprise, Cloud, Collaboration and extended integrations | Security model, distribution, policy management |

**Рекомендация:** UI/UX architecture и design tokens проектировать на раннем этапе, а не откладывать до конца разработки. Иначе каждый новый модуль создаст собственный визуальный стиль и interaction model. Полная UI/UX Design Specification может разрабатываться итеративно, начиная с критических экранов и workflows.

## 108. Дополнительные направления второго этапа

Следующие функции полезны, но не должны блокировать основной React Studio roadmap.

### 108.1. Collaboration

- shared sessions;
- presence indicators;
- comments and review annotations;
- collaborative review;
- controlled session sharing;
- conflict-aware collaboration.

Обязательное требование: доступ к проекту и удалённое совместное управление должны иметь явную модель identity, permissions, audit и privacy.

### 108.2. API Workspace

- REST client;
- OpenAPI inspection;
- GraphQL explorer;
- WebSocket client;
- request collections;
- environment variables and secret references;
- typed API client generation.

### 108.3. Database Integrations

Подключение к базам данных следует реализовывать отдельными расширениями и адаптерами. Полноценный database IDE не является обязательной частью React Studio Core.

### 108.4. Cloud Workspace

Облачная среда разработки должна строиться поверх Remote Development contracts. Это отдельный hosting/service project и не должно автоматически включаться в локальный desktop продукт.

### 108.5. Enterprise Policies

- централизованные policies;
- approved extension lists;
- locked settings;
- managed updates;
- audit export;
- identity provider integration;
- controlled AI providers and data policies.

### 108.6. Offline Mode

- открытие локальных проектов;
- локальная документация и registry cache;
- локальный build/test/debug;
- отложенное обновление metadata;
- ясная маркировка функций, которым нужен network access.

### 108.7. Git Hosting Integrations

GitHub, GitLab и другие хостинги подключаются отдельными provider adapters и не заменяют Git core.

## 109. Что не следует делать обязательным scope ранних релизов

Чтобы не распылять ресурсы, рекомендуется отложить:

- поддержку всех UI frameworks и CSS systems с полноценным визуальным редактированием;
- все экзотические React frameworks и legacy build systems как полноценные first-class adapters;
- Smart TV, VR/AR и редкие native платформы;
- универсальную поддержку всех edge/serverless runtime;
- собственную cloud hosting platform;
- полноценную замену Postman, Docker Desktop или database IDE;
- обязательную real-time collaboration;
- сложную enterprise identity federation до определения целевого сегмента;
- автоматическое визуальное редактирование произвольного кода без надёжного source mapping.

Для таких направлений допустимы extension points и exploratory prototypes, но не обещания product parity.

## 110. Сквозные риски и меры контроля

| Риск | Последствие | Мера контроля |
|---|---|---|
| Разрастание UI в параллельную IDE | Дублирование Workbench и высокая стоимость поддержки | Использовать Code-OSS Workbench и ограниченные Custom Editors |
| Несовместимые UI patterns | Модули выглядят и работают по-разному | Единый Design System и contribution contracts |
| Design System без UX сценариев | Красивые компоненты, но неудобные workflows | UX flows и usability tests как release gate |
| Browser protocol version drift | Runtime Inspector ломается при обновлении браузера | Protocol adapters, compatibility matrix, fixtures |
| Утечка секретов в deployment UI | Компрометация окружений | Credential Vault, masked values, redaction |
| Remote trust confusion | Запуск неизвестного кода на удалённой машине | Remote identity, Workspace Trust, permission prompts |
| Migration partial failure | Повреждение проекта | Backup, Dry Run, transaction/rollback strategy |
| Visual test flakiness | Ложные regressions | Фиксированные runners, version pinning, baseline governance |
| Accessibility regressions | Исключение части пользователей | Keyboard/screen reader checks, accessibility gates |
| Excessive notifications | Alert fatigue | Severity model, batching, actionable notifications |
| Enterprise scope creep | Задержка core roadmap | Отдельная P9+/future roadmap и explicit out-of-scope |
| UI customization fork drift | Рост стоимости upstream merge | Ограниченные patch set и automated fork maintenance |

## 111. Решения, которые следует закрепить отдельными ADR

Рекомендуется оформить отдельные Architecture Decision Records:

- **ADR-16:** Remote Development execution and connection model.
- **ADR-17:** Browser DevTools Protocol adapter strategy and supported browsers.
- **ADR-18:** React DevTools integration and version compatibility.
- **ADR-19:** Migration transaction, backup and rollback model.
- **ADR-20:** Deployment provider abstraction and secret handling.
- **ADR-21:** Visual regression infrastructure and baseline governance.
- **ADR-22:** Runtime performance data model and profiling correlation.
- **ADR-23:** Extension governance, package integrity and emergency revocation.
- **ADR-24:** Multi-window document/workspace session semantics.
- **ADR-25:** React Studio Design System package and token format.
- **ADR-26:** UI Contribution API and custom editor design rules.
- **ADR-27:** WCAG/accessibility target and platform accessibility matrix.
- **ADR-28:** Companion UI/UX Design Specification governance.
- **ADR-29:** Product telemetry and privacy boundaries.
- **ADR-30:** Packaged, offline-capable documentation bundle and in-application Help Center architecture.
- **ADR-31:** Documentation source-of-truth, release binding, bilingual localization and feature-status publication model.

Каждый ADR должен включать context, decision, alternatives, consequences, risks, affected sections, acceptance IDs и migration/compatibility impact.

## 112. Трассировка к Master Technical Specification v3.1 и дополнениям v3.2

Предлагаемые дополнения связаны с текущей спецификацией следующим образом:

| Текущая область v3.0 | Дополнение этого доклада |
|---|---|
| §5 Workbench / Product Shell | §§14–15, 17, 21 |
| §11 Canvas / Preview / Runtime | §§5, 8, 9, 18, 20 |
| §13 CSS / Design Tokens / Responsive | §§16, 17, 21, 22 |
| §15 AST / Source Intelligence | §§5–6, 18 |
| §22 Code-OSS Process Model / Trust | §§4, 10–11 |
| §27 Runtime / Build / Process Orchestration | §§4, 6–9 |
| §28 Storage / Recovery | §§6, 11–12 |
| §53 AI Agent Platform | §§18, 19, 26 |
| §54 Extension Platform | §10, §17 |
| §55 Settings / Workbench Completeness | §§15–17, 21 |
| §59 Updates / Desktop Diagnostics | §§11–12, 21 |
| §61 Security / Privacy / Trust | §§4, 6–7, 10, 12, 22, 30 |
| §63 Roadmap | §29 |
| §67 Theme Manager | §§16–17 |
| §68 Visual Production Capabilities | §§5, 8, 16–20, 23 |
| §§69–82 Architecture Modernization | Все части этого доклада |
| §§ 52, 54, 55, 59, 91 Internationalization / Extensions / Workbench / Support | §§ 114–119 Product Documentation & In-Application Help |
| § 61 Security / Privacy / Trust | § 115.5, § 116.4, § 117.4 Documentation privacy, content safety and release controls |
| § 101 Accessibility & Inclusive UX | § 115.5, § 117.3 Accessibility of Help Center and documentation QA |

При интеграции в Master TS требования должны быть перенесены в подходящие существующие разделы или новые разделы 83–100. Добавление новой главы не должно создавать дублирующий набор требований без единого owner и Acceptance IDs.

### 112.1. Уточнение внешних протоколов и границ совместимости

1. Chrome DevTools Protocol (CDP) используется как один из browser-specific transport/API вариантов, а не объявляется универсальным протоколом всех браузеров.
2. Browser Runtime Inspection Provider обязан декларировать браузер, диапазон версий, transport, доступные домены/методы, ограничения, permission scope и тестовые fixtures.
3. React Developer Tools/React Native DevTools интегрируются по отдельным adapter contracts. Нельзя предполагать, что API React DevTools и возможности browser DevTools полностью идентичны между Web и Native.
4. Browser Preview, Runtime Inspection и Remote Development не получают обходных привилегий над проектом или ОС. Любая операция записи проходит через Safe Source Editing, а любая команда — через Process Supervisor и Permission Broker.
5. Официальная документация VS Code/Code-OSS является техническим reference, но не доказательством права React Studio распространять закрытые компоненты, remote servers или marketplace services. Каждая поставка проверяет лицензии и terms отдельно.
6. Design Tokens Format Module 2025.10 может использоваться как interoperability format. Он является Final Community Group Report, а не W3C Recommendation; документирование этого статуса обязательно.
7. WCAG 2.2 AA применяется как целевой baseline прежде всего к веб-поверхностям, Webviews и Custom Editors. Для native shell проверяются accessibility APIs и conventions каждой поддерживаемой ОС дополнительно; одной автоматической WCAG-проверки недостаточно.

### 112.2. Правило уникальности Acceptance ID

Критерии дополнений v3.1 используют namespace `AC-31-*`, а требования к документации и Help Center v3.2 — `AC-32-*`. Acceptance ID не может быть переиспользован для другого смысла. Повторное упоминание идентификатора допустимо только как ссылка на одно определение. Архивная копия v2.0 не участвует в глобальной проверке активных реестров v3.1/v3.2 и маркируется как историческая.

### 112.3. Правило статуса требований

Каждая capability в release manifest имеет один из статусов: `Required`, `Planned`, `Experimental`, `Preview`, `Stable`, `Deprecated`, `Unsupported` или `Not Tested`. Наличие главы в ТЗ устанавливает целевое требование, но не означает, что функция уже реализована. Фактическая готовность отражается в release manifest и Compatibility Certification.

## 113. Итоговая модель и нормативные принципы v3.2

### 113.1. Реестр интегрированных новых разделов v3.1

Следующий перечень является итоговым реестром интеграции. В отличие от первоначального предложения в `add_report.md`, нумерация ниже является окончательной и обязательной для настоящего Master TS.

- **§ 83 — Remote Development Architecture.** Local/WSL/SSH/Dev Containers, remote agent, transport, ports, trust
- **§ 84 — Browser DevTools & Runtime Inspection.** DOM, React, Console, Network, Application, Performance, source mapping
- **§ 85 — Project Migration Engine.** Analyze, dry run, diff, backup, apply, validate, rollback
- **§ 86 — Deployment & Publishing Platform.** Providers, profiles, artifacts, secrets, release history
- **§ 87 — Visual Regression & UI Testing.** Baselines, screenshot diff, component/page visual tests
- **§ 88 — Runtime & Performance Profiler.** React/browser/network/memory profiling and findings
- **§ 89 — Extension Governance & Supply Chain Security.** Publisher, integrity, trust, quarantine, revocation
- **§ 90 — Multi-Window & Workspace Sessions.** Window sessions, shared documents, restore
- **§ 91 — Distribution, Updates & Support Lifecycle.** Channels, signing, staged updates, hardware/OS matrix, support
- **§ 92 — UI/UX Foundations.** UI and UX distinction, UX principles, product boundaries
- **§ 93 — UI Architecture & Workbench Integration.** Shell, Code-OSS contributions, controlled fork, no parallel IDE
- **§ 94 — UX Architecture & Information Architecture.** User profiles, tasks, workspaces, discoverability
- **§ 95 — React Studio Design System.** Semantic tokens, themes, density, motion and theme bridge
- **§ 96 — UI Component Library & Contribution API.** Component families, component contract, contribution points
- **§ 97 — UX Workflow Contracts.** End-to-end tasks and command contracts
- **§ 98 — Interface States, Feedback & Confirmation.** State matrix, errors, progress, confirmations, undo
- **§ 99 — Screen Areas & UX State Coverage.** Workbench, editor, runtime, migration, deploy, AI, remote
- **§ 100 — Responsive & Platform-aware UI.** Resizing, DPI, OS conventions, multi-monitor, touch/pen
- **§ 101 — Accessibility & Inclusive UX.** WCAG 2.2 AA surfaces, native accessibility, keyboard, screen readers
- **§ 102 — UI/UX Quality Engineering & Design QA.** Visual, interaction, accessibility and usability QA
- **§ 103 — User Research, Usability Testing & UX Metrics.** Research, task tests, privacy-preserving metrics
- **§ 104 — Companion UI/UX Design Specification Governance.** Screen-level design artefacts, links and change control
- **§ 105 — UI/UX Integration with Platform Subsystems.** UX surfaces/states for remote, runtime, migration, deploy, etc.
- **§ 106 — v3.1 Acceptance Criteria.** Additional acceptance criteria namespace `AC-31-*`
- **§ 107 — Additional Roadmap A0–A9.** UX foundations, runtime, migration, remote, deployment, governance, profiler, windows, distribution
- **§ 108 — Future Expansion Directions.** Collaboration, API, database, cloud, enterprise, offline, Git hosting
- **§ 109 — Early-release Scope Exclusions.** Explicit boundaries to prevent uncontrolled scope growth
- **§ 110 — Cross-cutting Risks and Controls.** Technical, security, UX, delivery risks and mitigations
- **§ 111 — Additional ADR Register.** ADR-16…ADR-29
- **§ 112 — Traceability to Master TS v3.0 baseline and add_report.** Source-to-destination mapping and completion rules
- **§ 113 — Consolidation Decision and Normative Summary.** Principles and priority rules for v3.1

### 113.2. Цель интеграции

React Studio развивается как **Universal Modular React Development Environment**. v3.1 расширяет продукт от профессиональной локальной React IDE с визуальным редактированием до платформы, в которой код, Canvas, runtime inspection, remote environments, migration, deployment, testing, profiling и UX работают на согласованных контрактах.

Модернизация не означает переписывание всего продукта с нуля, отказ от визуального редактора, удаление v2.0, создание универсального редактора всех языков, разработку собственных сборщиков и package managers, обязательную поддержку всех фреймворков, превращение каждого модуля в микросервис или создание второй IDE поверх Monaco.

### 113.3. Принципы расширения без разрушения архитектуры

1. Code-OSS остаётся фундаментом IDE; второй Workbench поверх Monaco не создаётся.
2. React Studio владеет собственными Domain/Application contracts, визуальной моделью, migration, deployment, design system и UX workflows, но не внедряет продуктовую логику в приватные механизмы Code-OSS.
3. Новые функции подключаются через версионируемые Module, Adapter, Provider и UI Contribution contracts.
4. Внешние браузеры, сборщики, тестовые системы, SDK, package managers, deployment providers и remote environments остаются внешними инструментами.
5. Исходный код проекта остаётся источником истины; runtime override, визуальная проекция и AI plan не заменяют исходники.
6. Безопасность выражается в UX: пользователь видит контекст, target, разрешения, ход операции, результат и возможность восстановления.
7. Частичная поддержка обозначается явно; UI не предлагает невозможное действие без объяснения.
8. Visual QA, Interaction QA, Accessibility QA и Usability QA являются отдельными обязательными линиями качества.
9. Новый функционал включается через Feature Flags и roadmap gates, а не просто потому, что он добавлен в список требований.
10. Remote support, browser protocols, extension governance и platform integrations проходят compatibility certification на конкретных версиях.

### 113.4. Приоритет внедрения

Наивысший архитектурный приоритет получают UI/UX foundations, Design System contracts, Accessibility baseline, Runtime Inspection, Migration Engine, Visual Regression и Extension Governance. Remote Development начинается с WSL, затем расширяется на SSH и Dev Containers. Deployment и Performance Profiler развиваются после надёжного Build/Runtime/Secret infrastructure. Multi-window и расширенные distribution workflows вводятся по мере готовности Document Session, Recovery и release pipeline.

### 113.5. Итоговое решение

Все требования настоящей части сохраняют нормативный статус в действующей редакции Master Technical Specification v3.2. Их интеграция выполнена в рамках обновления v3.1; дополнительный доклад `add_report.md` считается включённым исходным материалом и не требуется для чтения или исполнения спецификации. Отдельная companion UI/UX Design Specification должна детализировать визуальные решения и экранные макеты, сохраняя traceability к §§ 92–105 и Acceptance IDs `AC-31-UI-*`.




**Итоговая архитектурная формула:** Code-OSS Foundation + React Studio Core + Modular Workbench + Universal Project Model + Resource Editor Registry + Visual React Development + External Toolchain Adapters + AI Agent Platform + Compatibility Certification.

React Studio — самостоятельная модульная IDE для профессиональной разработки React-проектов и связанных приложений. Она наследует качественную IDE-инфраструктуру Code-OSS, но владеет собственной продуктовой архитектурой, визуальной React-системой, проектной моделью, безопасными механизмами редактирования и подключаемой экосистемой технологических адаптеров.


# ЧАСТЬ XIII. PRODUCT DOCUMENTATION & IN-APPLICATION HELP

## 114. Documentation Package & User Documentation

React Studio MUST поставляться не только с исполняемой программой, но и с полноценным, версионно согласованным комплектом документации на **английском и русском языках**. Документация является частью продукта и release deliverable, а не необязательным внешним материалом.

Основное правило: документация конкретной сборки описывает **фактически доступную функциональность именно этой сборки**. Master Technical Specification определяет целевую архитектуру и будущие требования; пользовательское руководство не должно представлять запланированные или не реализованные возможности как существующие.

### 114.1. Обязательный состав поставки

Каждый публичный desktop release MUST содержать следующие материалы:

1. **User Guide (EN + RU)** — полное руководство конечного пользователя по всем стабильным возможностям, доступным в данной сборке.
2. **In-App Help Content (EN + RU)** — локальные статьи, справочные разделы, контекстные подсказки и поисковый индекс для Help Center внутри программы.
3. **Keyboard Shortcuts Reference (EN + RU)** — актуальные сочетания клавиш, команды, платформенные различия и способ переназначения, если он поддерживается.
4. **Troubleshooting & Recovery Guide (EN + RU)** — диагностика проблем установки, запуска, проектов, toolchains, adapters, extensions, обновлений и восстановления.
5. **Release Notes / What's New (EN + RU)** — изменения текущей версии, новые функции, изменения поведения, исправления, известные проблемы и breaking changes.
6. **Supported Features & Compatibility Reference (EN + RU)** — таблица реально подтверждённых возможностей, платформ, версий инструментов, ограничений и статусов.
7. **Developer / Extension Author Documentation (EN + RU)** — документация публичных Module, Adapter, Provider и Extension API, если такие API доступны сторонним разработчикам в данном релизе. Не опубликованные или экспериментальные API должны быть явно помечены и не обещают стабильность.
8. **Licenses, Notices and Third-Party Attribution** — обязательные лицензионные уведомления и указания на сторонние компоненты; юридические тексты предоставляются в требуемых лицензией формулировках и не заменяются переводом, если это запрещено лицензией.

Комплект MUST включать локальную копию материалов, необходимых для работы Help Center без сетевого соединения. Сайт документации MAY предоставлять ту же версионную документацию и дополнительные удобства, но не может быть единственным каналом доступа к руководству.

### 114.2. Минимальная структура User Guide

Руководство MUST формироваться с учётом фактического состава release manifest и, как минимум, охватывать следующие темы там, где соответствующие функции доступны:

- установка, системные требования, первый запуск, выбор языка, обновления и удаление программы;
- обзор Workbench, навигация, панели, окна, рабочие области, профили и настройки;
- создание, открытие, импорт, доверие и структура проектов;
- работа с исходным кодом, редактором, поиском, навигацией и refactoring;
- визуальная React-разработка: Canvas, Component Tree, Inspector, Preview и ограничения безопасного source mapping;
- CSS, Design Tokens, темы, responsive layout и доступные visual tools;
- запуск, остановка, build, task runner, terminal, tests, debugger и runtime inspection;
- Git, Source Control, история изменений, diff и recovery;
- adapters, extensions, templates, component catalog и управление совместимостью;
- AI Assistant / Agents, права, подтверждения, ограничения и обработка данных — только если функции доступны;
- remote development, migration, deployment, visual regression, performance profiling и multi-window — только для фактически выпущенных функций;
- безопасность, Workspace Trust, разрешения, секреты, privacy, backup, restore и crash recovery;
- клавиатурная работа, accessibility, часто задаваемые вопросы и устранение неисправностей.

Структура не должна содержать пустые главы, созданные под запланированные функции. Функция, отсутствующая в релизе, не описывается как доступная операция. Ограничения и недоступность могут быть отражены в разделе совместимости или release notes, если это помогает пользователю избежать ложных ожиданий.

### 114.3. Developer & Extension Author Documentation

Если release предоставляет публичные точки расширения, отдельная документация для разработчиков MUST описывать:

- архитектуру расширений и различия Module, Adapter, Provider, Capability и UI Contribution;
- manifests, schemas, lifecycle, activation, dependencies и version compatibility;
- Extension API / RSXS contracts, permissions, trust model и ограничения sandbox;
- contribution points, commands, views, editors, adapters и локализацию;
- создание, сборку, подпись, тестирование, упаковку и публикацию расширения;
- compatibility fixtures, diagnostics, migration и deprecation policy;
- runnable examples, minimal templates и troubleshooting.

Документация MUST указывать стабильность каждой API поверхности. Экспериментальный API не может позиционироваться как backward-compatible. Публичные API и sample code должны соответствовать реально доступному SDK и тестироваться против версии, указанной в документации.

### 114.4. Truthful Feature Status & Actual Functionality

Документация MUST получать статус функции из release manifest и Compatibility Certification, а не определять его только по наличию текста в Master TS. Для пользовательского интерфейса и документации применяются следующие понятные статусы:

- **Stable / Available** — функция реализована, включена в релиз и прошла обязательные проверки для указанной комбинации ОС, версии и проекта.
- **Partially Supported** — функция доступна только в перечисленных сценариях, платформах или версиях; ограничения MUST быть показаны рядом с инструкцией.
- **Preview** — предварительная функция, доступная пользователю с явно обозначенными ограничениями и возможной несовместимостью.
- **Experimental** — экспериментальная возможность, которая может быть неполной, изменяться или быть отключена; MUST NOT рекламироваться как стабильная.
- **Deprecated** — функция ещё присутствует, но объявлена устаревающей; документация MUST указывать рекомендуемую замену и план прекращения поддержки, если он утверждён.
- **Unsupported** — функция или сценарий не поддерживается; запрещено создавать впечатление, что он проверен или гарантирован.
- **Not Tested / Unknown** — нет достаточных доказательств совместимости. Такой статус MUST NOT отображаться как поддержка.

Статус `Planned` является статусом roadmap, а не доступной функцией. Planned-функции MUST NOT включаться в инструкции «как выполнить задачу» и MUST NOT отображаться как активная команда или доступный инструмент. Статус `Required` из нормативной спецификации означает требование к целевому продукту и сам по себе не подтверждает реализацию.

Для каждой описываемой функции руководство MUST указывать применимые prerequisites, разрешения, поддерживаемые платформы/версии, входной контекст, ожидаемый результат, ограничения, способы отмены/восстановления и диагностические шаги.

### 114.5. Documentation Coverage & Capability Boundaries

Каждая пользовательская функция, видимая в release UI, MUST иметь документационный маршрут: статью User Guide, статью Help Center или короткую командную справку с переходом к полной статье. Для основных сценариев требуется сквозная инструкция с prerequisites, последовательностью шагов, ожидаемым результатом и recovery path.

Документация MUST объяснять различие между общей поддержкой технологии и конкретной capability: наличие React, Vite, framework или adapter в проекте не означает, что все visual editing, debugging, testing, build и deployment operations поддерживаются одинаково.

---

## 115. In-Application Help Center & Contextual Assistance

React Studio MUST иметь встроенный Help Center — полноценную часть приложения, доступную без браузера и без обязательного интернет-соединения. Help Center использует тот же версионированный комплект локальных документов, который поставляется с программой.

### 115.1. Entry Points & Help Commands

Help Center MUST быть доступен из следующих точек:

- отдельный раздел меню **Help**;
- команда **Help: Open Help Center** в Command Palette;
- команда **Help: Search Documentation**;
- команда **Help: Open Contextual Help**;
- контекстная кнопка/иконка Help в ключевых сложных инструментах;
- клавиша **F1** по умолчанию для открытия контекстной справки, если сочетание не занято обязательной системной функцией; пользователь MUST иметь возможность изменить shortcut;
- ссылки **Learn more / Documentation** из состояний Empty, Error, Warning, Permission, Recovery и отдельных настроек, если соответствующая статья существует.

Help Center MUST иметь fallback на главную страницу справки, если точный контекст не определён или статья отсутствует. Недоступная статья не должна приводить к пустому окну или ошибке приложения.

### 115.2. Help Center Information Architecture

Help Center MUST предоставлять:

1. Главную страницу с навигацией по разделам документации.
2. Полнотекстовый локальный поиск с подсветкой совпадений и поиском по заголовкам, терминам, командам и синонимам.
3. Фильтрацию результатов по языку, версии документации, категории и статусу функции.
4. Навигацию по статьям, breadcrumb, оглавление длинной статьи, якорные ссылки и ссылки на связанные темы.
5. Контекстные статьи «что это», «как использовать», «ограничения», «устранение ошибки» и «восстановление», когда они применимы.
6. Копирование команд и code snippets с сохранением форматирования и понятным обозначением ОС/оболочки.
7. Переход к Release Notes, Keyboard Shortcuts, Supported Features и Troubleshooting.
8. Отображение версии приложения и версии документации, а также метки актуальности контента.

Статьи MUST быть пригодны для чтения в узкой панели и в отдельной вкладке/рабочей области. Help Center MUST поддерживать возврат к исходной рабочей области без потери открытых редакторов, фокуса проекта или несохранённых изменений.

### 115.3. Context Resolver & Contextual Help

Контекстная справка MUST использовать явные, стабильные идентификаторы контекста:

- Workbench view / panel / editor type;
- command ID;
- Module, Adapter, Provider или Extension ID;
- тип выбранного элемента/ресурса, если он имеет определённую семантику;
- capability ID и release status;
- диагностический error code или warning code.

`Help Context Resolver` MUST выдавать статью по точному совпадению context ID либо по явно заданному fallback mapping. Сопоставление по случайному тексту интерфейса допускается только как дополнительный поисковый сигнал, но не как единственный надёжный механизм маршрутизации.

F1 MUST открывать конкретную справку для активного контекста, если mapping определён. Например, в Project Explorer — описание проекта и файловой модели; в Canvas — работа с визуальным редактором; в Inspector — редактирование свойств и происхождение значений; в Migration Review — этапы проверки, backup и rollback. При отсутствии mapping открывается Help Center Home или результаты поиска по названию текущего инструмента.

Модуль или extension MAY регистрировать собственные статьи и context mappings через поддерживаемый API. Регистрация MUST включать стабильные IDs, локализованные заголовки, языковые ресурсы, минимальную версию приложения, совместимый диапазон API, категорию и безопасную ссылку на содержимое. Удалённое расширение не должно оставлять битые ссылки в Help Center.

### 115.4. Offline Operation, Links & Search

Help Center MUST работать полностью offline для материалов, включённых в установленный пакет. Поиск и навигация по локальной документации не должны требовать авторизации, сетевого доступа, облачного сервиса или внешнего telemetry endpoint.

Внешние ссылки на документацию браузеров, фреймворков, SDK и сторонних сервисов MAY присутствовать. При открытии они должны явно идентифицироваться как внешние и передаваться внешнему браузеру по пользовательскому действию. Встроенный Help Center не должен бесконтрольно загружать remote scripts, сторонние страницы или активный контент.

Поиск документации MUST использовать отдельный индекс. Он не должен по умолчанию индексировать пользовательские исходники, содержимое файлов, секреты, историю терминала или данные проекта.

### 115.5. Security, Privacy & Accessibility

Контент Help Center MUST обрабатываться как недоверенный отображаемый контент, особенно если он предоставлен сторонним extension. Разрешённый формат Markdown/structured content должен проходить sanitization; произвольный JavaScript, непроверенный HTML, inline event handlers и привилегированные API в help content запрещены.

Help Center MUST NOT запускать shell commands, скрипты, миграции, deployment или destructive actions только потому, что они описаны в статье. Команды, которые пользователь может скопировать, должны отображаться как текст; запуск производится только через стандартные команды приложения с их Permission Broker, confirmation и Trust rules.

Контекстная справка не должна отправлять содержимое проекта, редакторские буферы, секреты, пути к пользовательским файлам или диагностические логи во внешние сервисы. Любая телеметрия использования справки, поиск по внешнему сервису или отправка feedback требует отдельной privacy notice, минимизации данных и подходящего user consent.

Help Center MUST соблюдать требования Accessibility, совместимые с целевым уровнем WCAG 2.2 AA для Webview/custom surfaces и платформенными accessibility APIs для native shell. Обязательны keyboard navigation, видимый focus, screen-reader names, масштабирование текста и корректная работа High Contrast/Reduced Motion themes.

---

## 116. Documentation Content Model, Localization & Versioning

### 116.1. Documentation as Code

Документация MUST храниться в контролируемом source repository и проходить code review. Исходные материалы, навигация, metadata, локализации, изображения, searchable index и generated artifacts должны иметь воспроизводимый pipeline.

Рекомендуемая структура репозитория:

- `docs/en/user/` — английское руководство пользователя;
- `docs/ru/user/` — русское руководство пользователя;
- `docs/en/help/` и `docs/ru/help/` — статьи Help Center;
- `docs/en/developer/` и `docs/ru/developer/` — материалы для разработчиков и авторов расширений;
- `docs/en/release-notes/` и `docs/ru/release-notes/` — release notes;
- `docs/shared/` — общие схемы, screenshots с language-neutral labels и metadata, если они действительно независимы от языка;
- `docs/schema/` — Article Manifest, link schema, context mapping и validation schema.

Фактическая файловая структура может быть иной, если pipeline обеспечивает те же свойства: локализацию, версионирование, стабильные ссылки, аудит и воспроизводимую упаковку.

### 116.2. Binding to the Release Manifest

Каждая сборка MUST иметь `Documentation Manifest`, связанный с точной версией приложения и release manifest. Он MUST включать:

- `appVersion`, `buildId` и release channel;
- `documentationVersion` и schema version;
- список доступных языков и language fallback policy;
- article IDs, категории, версии и compatibility ranges;
- mapping `featureId/capabilityId/commandId/contextId -> articleId`;
- hash/integrity information для bundled docs и поисковых индексов;
- build timestamp и источник документационного commit/revision.

Приложение MUST предупреждать или блокировать использование явно несовместимого documentation bundle. Молчаливое использование заведомо устаревшей справки для другой версии запрещено. При неполном обновлении приложение должно сохранять последний валидный bundled Help Center и отображать соответствующий статус.

### 116.3. English & Russian Localization Parity

Английская и русская версии MUST покрывать один и тот же набор релизных функций, инструкций, ограничений и предупреждений. Отсутствие русской статьи нельзя маскировать показом английской статьи без указания языка.

При недоступности перевода допускается fallback на английскую версию только с видимой меткой **English article / Статья на английском** и возможностью вернуться к русской навигации. Для security warnings, data loss warnings, destructive operations, permissions, migration, deployment и recovery перевод на оба языка является release blocker.

Приложение MUST позволять переключать язык справки независимо от языка интерфейса. По умолчанию язык справки следует за UI locale, но пользовательский выбор должен сохраняться в user settings. Термины, названия команд и UI labels должны соответствовать фактическим строкам выбранной версии интерфейса.

### 116.4. Article Metadata & Stable Linking

Каждая статья MUST иметь structured metadata:

- уникальный immutable `articleId` и canonical slug;
- title, summary, category и language;
- owning feature/module и related capability IDs;
- min/max supported app version или release range;
- feature status, если статья описывает конкретную функцию;
- `lastReviewed`, `contentRevision` и owner/reviewer;
- related articles, context IDs и command IDs;
- accessibility description для значимых изображений/диаграмм.

Внутренние deep links MUST использовать стабильные article IDs, а не номера страниц. Изменение заголовка или перемещение статьи не должно ломать сохранённые ссылки без redirect/alias mapping.

### 116.5. Versioned Screenshots, UI Labels & Examples

Screenshots, diagrams, code snippets и CLI examples MUST соответствовать версии, для которой написана статья. Устаревшее изображение интерфейса не допускается в инструкции текущего релиза, если оно может привести пользователя к неправильному действию.

Каждый image asset должен иметь источник, version/tag, language scope, alt text и дату review. Пример команды MUST проверяться в указанной ОС и оболочке, если он заявлен как runnable. Пример кода MUST быть минимальным, воспроизводимым и совместимым с версией API, которую он иллюстрирует.

---

## 117. Documentation Production, QA & Release Governance

### 117.1. Ownership & Responsibility

У каждой функциональной области должен быть назначенный documentation owner. Автор функции отвечает за техническую точность, prerequisites, status, limits, errors и screenshots; technical writer/editor отвечает за ясность, структуру и последовательность; localization reviewer отвечает за полноту и корректность второго языка.

Изменения UI, commands, settings, capability, permissions, APIs, workflows, failure states или compatibility MUST сопровождаться review соответствующей документации в том же change set либо отдельной связанной задачей, закрываемой до релиза.

### 117.2. Documentation Definition of Done

Функция не считается готовой к Stable release, пока:

1. описаны назначение, prerequisites, поддерживаемые сценарии и ограничения;
2. документированы все пользовательские entry points, команды и параметры, если они есть;
3. есть шаги выполнения, ожидаемый результат и recovery/error guidance для значимых сценариев;
4. указана совместимость по платформам, версии и capability status;
5. английская и русская версии проверены и синхронизированы;
6. встроенная статья доступна из релевантного контекста приложения;
7. local search, links и screenshots прошли проверки;
8. статья включена в пакет релиза и связана с соответствующим version range.

Документационные пункты не заменяют функциональные, security, accessibility и usability критерии. Они являются самостоятельной частью Definition of Done.

### 117.3. Automated Documentation Validation

CI MUST выполнять как минимум следующие проверки:

- schema validation всех article manifests и metadata;
- проверку уникальности article IDs, command IDs и context mappings;
- проверку всех внутренних ссылок, anchors и redirects;
- проверку соответствия EN/RU article coverage;
- проверку feature/capability IDs против release manifest;
- обнаружение статей, описывающих функции, не входящие в данный release;
- проверку срока актуальности screenshots и примеров, где применимо;
- проверку searchable index и локальной офлайн-упаковки;
- accessibility lint и автоматические тесты Help Center;
- сборку help bundle для каждой поддерживаемой архитектуры installer/package.

Для критических инструкций и ключевых пользовательских workflow MUST выполняться ручной review на release candidate. Автоматический link checker не считается доказательством правильности содержания.

### 117.4. Content Safety & Support Data

Документация MUST предупреждать о потенциальной потере данных, изменении зависимостей, запуске внешних процессов, публикации в production, использовании credentials и необратимых операциях. Инструкции должны соответствовать реальной модели permissions и confirmation, а не обходить её.

Диагностические инструкции MUST отделять безопасные действия чтения от потенциально изменяющих проект операций. Support bundle может собираться только через явно инициированное пользователем действие; перед экспортом должны быть показаны состав, список исключений и redaction summary. Секреты, environment values и приватные исходники MUST NOT включаться автоматически.

### 117.5. Release Notes & Known Issues

Каждый релиз MUST иметь EN/RU release notes. В них отдельно указываются:

- added features, действительно включённые в сборку;
- changed behavior и возможные migration impact;
- fixed issues;
- known issues и ограничения;
- removed/deprecated features;
- обновления third-party toolchain, если они влияют на совместимость;
- security notices, если они применимы.

Known issues MUST содержать workaround или ссылку на recovery, когда он существует. Известная проблема не должна скрываться только потому, что для неё ещё нет исправления.

### 117.6. Bundle Layout & Distribution

Локальная документация должна включаться в installer/package и обновляться совместно с приложением. Архитектура bundle может использовать сжатые JSON/Markdown/HTML resources или другой контролируемый формат, но обязана обеспечивать проверку integrity, доступ офлайн и безопасное отображение.

В отдельном installer component документация MAY быть отключаемой только при условии, что Help Center явно покажет её отсутствие и предложит безопасную установку подходящего language/content pack. По умолчанию EN и RU content packs должны входить в стандартную поставку.

### 117.7. Metrics & Feedback

Допускаются локальные quality metrics: доля релизных функций с документацией, EN/RU coverage, broken links, stale articles, contextual help coverage и успешность doc-build. Сбор пользовательской аналитики Help Center не обязателен.

Любой сбор телеметрии поиска, открытия статей, идентификаторов команд или feedback MUST быть описан в Privacy Notice, минимизирован и подчинён общим telemetry consent/settings правилам. Поисковые запросы, текст пользовательского проекта и содержимое редактора не собираются по умолчанию.

---

## 118. Documentation & Help Center Acceptance Criteria v3.2

Дополнительные критерии документации используют namespace `AC-32-DOC-*`. Каждый ID имеет одно нормативное определение в этом разделе.

### 118.1. Release Documentation Package

- **AC-32-DOC-001** — installer/release package содержит локальные EN и RU документационные наборы.
- **AC-32-DOC-002** — User Guide соответствует фактическому набору Stable/Partially Supported/Preview/Experimental capabilities из release manifest.
- **AC-32-DOC-003** — Planned функции не описываются как доступные команды или реализованные workflows.
- **AC-32-DOC-004** — для каждой видимой release-функции имеется статья или контекстная справка с переходом к полной статье.
- **AC-32-DOC-005** — Keyboard Shortcuts, Troubleshooting, Supported Features и Release Notes доступны на EN и RU.
- **AC-32-DOC-006** — Developer/Extension docs поставляются для каждого публичного extension API, который объявлен доступным в релизе.

### 118.2. In-App Help Center

- **AC-32-DOC-007** — Help Center открывается из меню Help и Command Palette.
- **AC-32-DOC-008** — F1 открывает релевантную контекстную статью или безопасный fallback.
- **AC-32-DOC-009** — локальный полнотекстовый поиск работает без network access и без user login.
- **AC-32-DOC-010** — search results фильтруются по языку, категории и версии документации.
- **AC-32-DOC-011** — context mapping разрешается по стабильным view/command/feature/capability IDs.
- **AC-32-DOC-012** — расширение с удалённой или отсутствующей статьёй не вызывает crash и не оставляет битую ссылку.
- **AC-32-DOC-013** — Help Center не запускает команды или scripts из статей без отдельного пользовательского действия через стандартный Permission Broker.

### 118.3. Versioning, Localization & Privacy

- **AC-32-DOC-014** — Documentation Manifest содержит appVersion, buildId, documentationVersion, languages, article IDs и integrity data.
- **AC-32-DOC-015** — заведомо несовместимый documentation bundle не подменяет актуальную справку молча.
- **AC-32-DOC-016** — EN и RU coverage parity проверяется CI; security/data-loss/recovery articles доступны на обоих языках до release.
- **AC-32-DOC-017** — пользователь может менять язык Help Center независимо от UI locale.
- **AC-32-DOC-018** — Help Center не отправляет project source, editor buffers, secrets или terminal history во внешние сервисы по умолчанию.
- **AC-32-DOC-019** — сторонний help content проходит sanitization и не имеет прямого доступа к privileged APIs.

### 118.4. Quality & Release Gates

- **AC-32-DOC-020** — CI проверяет article schemas, links, anchors, article IDs, context mappings, capability references и package build.
- **AC-32-DOC-021** — документационные страницы соответствуют accessibility requirements и проходят keyboard/screen-reader review для критичных сценариев.
- **AC-32-DOC-022** — screenshots и runnable examples привязаны к совместимой версии и проверяются перед публикацией.
- **AC-32-DOC-023** — release notes на EN и RU перечисляют реально включённые изменения, known issues и breaking changes.
- **AC-32-DOC-024** — изменение пользовательского workflow, команды, разрешений или ограничения требует связанного documentation review.
- **AC-32-DOC-025** — Stable feature не проходит release gate при отсутствии обязательной EN/RU документации и корректной context help entry.

---

## 119. Documentation Roadmap & Change Control

### 119.1. Delivery Order

Документация должна разрабатываться параллельно с функциями, а не после завершения всей IDE. Минимальный порядок внедрения:

- **D0 — Documentation Foundation:** content schema, docs-as-code repository, article IDs, EN/RU pipeline, metadata, owners и release manifest binding.
- **D1 — User Documentation MVP:** Getting Started, Workbench, project lifecycle, code editing, settings, keyboard shortcuts, security/trust, troubleshooting и release notes для первого релиза.
- **D2 — Offline In-App Help:** Help Center, локальный search index, Help menu, Command Palette, F1, article navigation и language switching.
- **D3 — Contextual Coverage:** context mappings для всех stable views, commands, modules, adapters и основных error states.
- **D4 — Developer Documentation:** публичные API references, extension/adapter guides, examples, compatibility fixtures и publishing workflow по мере открытия SDK.
- **D5 — Continuous Documentation Quality:** localization parity gates, screenshot validation, analytics/privacy review, link and content freshness checks.

D0 и D1 являются обязательными до первого публичного Stable release. D2 является обязательным для первой публичной поставки, которая позиционируется как полноценная IDE. D3 расширяется совместно с каждым новым модулем. D4 обязателен только для тех релизов, где внешний extension/developer API объявлен публичным.

### 119.2. Ownership & Traceability

Новые функции MUST иметь traceability от Feature ID / Capability ID до:

1. нормативного требования Master TS;
2. реализации и release status;
3. Acceptance IDs и тестовых доказательств;
4. EN и RU User Guide / Help Article;
5. in-app context mapping;
6. release notes и known issues, если изменение влияет на пользователя.

Если функция не готова к публикации, документация должна указывать её фактический статус и ограничение, а не маскировать отсутствие через пустую страницу или общую маркетинговую формулировку.

### 119.3. Change Control

Изменение функциональности, навигации, command ID, UI labels, permissions, capability status, поддерживаемых версий, API или error handling требует проверки следующих артефактов: Master TS, ADR (если меняется архитектурное решение), Acceptance Registry, Release Manifest, Compatibility Matrix, EN/RU Documentation Manifest, Help Context Mapping, Release Notes и tests. Непрослеживаемые изменения документации или UI не считаются завершёнными.

Новая версия документации MUST быть связана с конкретной версией приложения. Исправления документации для уже выпущенной версии могут поставляться отдельным signed documentation update только при сохранении version compatibility, integrity verification и возможности rollback.

# ПРИЛОЖЕНИЕ K. СОБСТВЕННАЯ ОБОЛОЧКА REACT STUDIO И UI SYSTEM

Это приложение определяет техническую архитектуру собственной продуктовой оболочки. Оно не является отдельной визуальной спецификацией и не задаёт макеты экранов. Его задача — зафиксировать, какие части Workbench React Studio вправе менять, какие платформенные механизмы обязана переиспользовать и какие собственные программные компоненты должна поддерживать.

## K.1. Собственная продуктовая идентичность

React Studio MUST быть самостоятельным продуктом на базе собственного поддерживаемого Code-OSS fork. Внешний вид, навигация, брендинг, композиция рабочих областей и набор встроенных функций могут существенно отличаться от upstream Visual Studio Code. При этом внутренние механизмы Code-OSS сохраняются там, где они обеспечивают стабильную работу IDE и не мешают продуктовой модели.

Запрещено трактовать выбор Code-OSS как обязательство копировать визуальный стиль VS Code. Также запрещено трактовать возможность собственного fork как разрешение без необходимости переписывать весь Workbench.

## K.2. Три уровня изменения Workbench

| Уровень | Механизм | Допустимое применение |
|---|---|---|
| A. Публичные расширения | Code-OSS Extension API | Views, commands, menus, keybindings, Tree Views, Activity contributions, themes, settings, task/test/debug providers |
| B. Специализированные поверхности | Custom Editors, Webviews и React Studio editor providers | Canvas, Visual Component Editor, Inspector, Diagram, Animation Editor, Asset/Media Editor и другие специальные инструменты |
| C. Собственный fork | Контролируемые изменения исходников Code-OSS Workbench | Application Shell, собственная навигация, Main Toolbar, фундаментальная компоновка, интеграция React Studio UI System и поведение, отсутствующее в публичных APIs |

Расширение, использующее стандартный Extension API, MUST NOT изменять приватный DOM или внутренние CSS-классы Workbench. Эти детали не являются стабильным API. Если изменение действительно требуется продукту, оно выполняется в собственном fork и включается в Upstream Patch Register [R5].

## K.3. Продуктовая композиция Workbench

React Studio MUST поддерживать следующую логическую композицию; физическое размещение элементов определяется собственной реализацией Workbench:

- **Application Shell** — системная рамка продукта, главное меню, заголовок, окна и глобальные команды;
- **Main Toolbar** — глобальные и контекстные действия: проект, запуск, остановка, сборка, preview, режим работы и другие действия, доступные в текущем контексте;
- **Primary Navigation** — вход в проект, файлы, компоненты, маршруты, ресурсы, тесты, зависимости и инструменты;
- **Project Explorer** — дерево файлов и семантические представления проекта;
- **Central Workspace** — стандартные Source Editors и специализированные Canvas, Diagram, Preview, Diff/Merge и Custom Editors;
- **Inspector Workspace** — контекстные свойства выбранного файла, компонента, runtime-узла, ресурса или диагностической записи;
- **Bottom Workspace** — Terminal, Problems, Output, Build, Tasks, Tests, Debug Console и Process Status;
- **Activity/Module Navigation** — активируемые пользователем рабочие инструменты и feature modules;
- **Status Bar** — состояние workspace, Git, runtime, build, toolchain, adapter health и доступные действия;
- **Notification Center** — события IDE, задач, процессов, расширений и обновлений.

Система не должна реализовывать собственные вторые Tabs, Editor Groups, Terminal, Git core, Task engine или Debugger framework, если эквивалент уже предоставлен Code-OSS и может быть расширен через поддерживаемые точки интеграции.

## K.4. React Studio UI System

React Studio MUST иметь собственную программную UI System для своих shell contributions, встроенных модулей и custom editors. UI System — это инженерный набор компонентов и тем, а не отдельная визуальная спецификация.

Она должна включать:

- versioned design tokens: semantic colors, typography, spacing, density, elevation, radii, borders, focus, motion и z-order;
- базовые компоненты: buttons, inputs, selects, menus, toolbars, tabs where appropriate, dialogs, popovers, tree/list items, tables, badges/status indicators, splitters, tooltips и notifications;
- специализированные IDE-компоненты: editor status, diagnostic item, property field, value provenance, capability state, adapter status, permission prompt и process state;
- темы Light, Dark и High Contrast;
- icon registry и правила использования иконок;
- keyboard/focus contract, screen-reader semantics и accessible names;
- версионирование API компонентов, документацию, unit/visual regression fixtures;
- правила совместимости между UI System и Code-OSS release.

UI System не должна подменять DOM Workbench через неподдерживаемые CSS-инъекции. Для элементов, размещённых внутри обычного Workbench, используются штатные contributions или контролируемые fork patches. Для автономных визуальных редакторов допускается React UI внутри Custom Editor/Webview с изоляцией и CSP.

## K.5. Разделение стандартных и React Studio-поверхностей

Стандартные системные инструменты (Source Editor, Search, Terminal, SCM, Tasks, базовый Debugger, Settings и Command Palette) SHOULD использовать платформенные реализации. React Studio-specific интерфейсы (Canvas, Inspector, Project/Component Explorer, Theme Manager, Asset Manager, Visual Form/Chart/Animation Editors, Audit Center и AI workspace) реализуются как собственные contributions или custom editors.

Пользователь должен иметь возможность настраивать состав рабочей области, но изменение layout не должно менять исходники или технологические настройки проекта.

## K.6. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| ACV3-UI-001 | React Studio имеет собственный product branding и собственную композицию Workbench на Code-OSS Foundation. |
| ACV3-UI-002 | Main Toolbar и контекстные команды используют общий Command Registry и не дублируют Task/Build execution logic. |
| ACV3-UI-003 | React Studio UI System версионируется, тестируется и используется согласованно встроенными модулями. |
| ACV3-UI-004 | Обычные extensions не получают произвольный доступ к DOM/CSS Workbench. |
| ACV3-UI-005 | Изменения базового Workbench выполняются через контролируемый fork и покрываются regression tests. |
| ACV3-UI-006 | Webview/Custom Editor имеют минимальные privileges, CSP и ограниченные resource roots. |
| ACV3-UI-007 | Отключение визуального модуля не нарушает работу стандартных IDE инструментов. |

# ПРИЛОЖЕНИЕ L. CUSTOM CODE И JSX-ФРАГМЕНТЫ

## L.1. Назначение

React Studio MUST поддерживать понятие **Custom Code Block** — участка пользовательского HTML/JSX/TSX или другого поддерживаемого фрагмента, который может быть сохранён как управляемый ресурс и использоваться внутри страницы или компонента без требования представить каждую его конструкцию в Component Model.

Эта функция дополняет Component Model и Fragment Editor. Она не создаёт второй источник истины и не отменяет Safe Source Editing.

## L.2. Операции пользователя

Должны быть доступны следующие операции, если текущий проект и адаптер подтверждают их поддержку:

- Convert Component to Custom Code — представить компонент как редактируемый пользовательский кодовый блок;
- Open Custom Code — открыть блок в Source/Fragment Editor;
- Convert Recognized Code to Components — преобразовать распознаваемую структуру кода в Component Model;
- Revert to Custom Code — вернуть компонентное представление в исходный пользовательский кодовый блок;
- Open Source — перейти к полному исходному файлу;
- Open With — выбрать source, visual, fragment или external editor.

Операции конвертации являются транзакционными и всегда имеют Diff/Preview, валидацию и Undo/Rollback.

## L.3. Правила безопасного преобразования

Преобразование кода в компоненты разрешено только для конструкций, которые parser и source-intelligence слой могут однозначно идентифицировать и представить без потери значимой семантики. Перед конвертацией система проверяет:

1. исходный файл, AST и точные source ranges;
2. imports, identifiers, props, children, event handlers и dependencies;
3. runtime/framework context;
4. динамические выражения и условный рендеринг;
5. стили и CSS references;
6. comments, formatting, directives и неизвестные конструкции;
7. наличие обратимого mapping для изменяемых узлов.

Если часть HTML/JSX не может быть безопасно представлена Component Model, она сохраняется как opaque Custom Code node или остаётся в Code-only режиме. Запрещено молча удалять атрибуты, скрипты, event handlers, комментарии, data attributes, нестандартные элементы, custom elements или неизвестный синтаксис.

## L.4. Обратимость и сохранность

Custom Code Block MUST ссылаться на canonical resource/document session и хранить source mapping, revision и confidence. Внутренняя сериализация Component Model не заменяет проектный JSX/TSX. Конвертация должна быть loss-aware: система сообщает, какие сведения сохранены, какие представлены opaque nodes, какие преобразования потребовали подтверждения и какие возможности пока недоступны.

При повторном преобразовании Component Model в код предпочтительно сохранять исходную структуру и минимально изменять только подтверждённые узлы. Полная генерация нового файла допустима только при явном создании нового файла/ресурса и предварительном preview.

## L.5. Интеграция с HTML Importer

HTML Importer может предложить извлечение повторяющихся областей в компоненты, но не должен автоматически преобразовывать произвольный сайт в React-приложение. Импорт проходит через анализ ресурсов, план файлов/зависимостей, предупреждения о неизвестных конструкциях, diff и транзакционное применение. Импортируемый JavaScript не исполняется на этапе анализа.

## L.6. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| ACV3-CODE-001 | Пользователь может открыть выделенный JSX/TSX fragment как Custom Code без создания независимой копии источника. |
| ACV3-CODE-002 | Распознаваемый фрагмент может быть преобразован в Component Model после preview и подтверждения. |
| ACV3-CODE-003 | Нераспознаваемые или неоднозначные конструкции сохраняются как opaque/read-only code. |
| ACV3-CODE-004 | Обратное преобразование не теряет неизвестные атрибуты, comments, directives и соседний код. |
| ACV3-CODE-005 | Любая операция конвертации допускает Diff, Validation и Undo/Rollback. |
| ACV3-CODE-006 | При изменении revision или потере source mapping запись отклоняется до явного разрешения конфликта. |

# ПРИЛОЖЕНИЕ M. ПОЛНАЯ ОПЕРАЦИОННАЯ МОДЕЛЬ IDE И НАСТРОЕК

## M.1. Command History

React Studio MUST предоставлять Command History для команд пользователя, задач, сборок и поддерживаемых действий IDE. История включает timestamp, workspace/project, command ID, source (user/module/adapter/agent), process/task reference, outcome, duration и ссылку на logs/diagnostics. Секреты и полные значения чувствительных аргументов не сохраняются.

Пользователь может повторить безопасную команду, открыть её описание, просмотреть результат, закрепить часто используемое действие или очистить историю. Повтор опасной команды требует нового подтверждения и повторной проверки trust/permissions; историческое разрешение не является бессрочным.

## M.2. Project Search

Поиск MUST поддерживать несколько типов объектов:

- файлы и пути;
- текст и регулярные выражения;
- символы и определения;
- компоненты и component instances;
- routes и route definitions;
- assets и их usages;
- зависимости и workspace packages;
- tasks, tests и launch configurations;
- diagnostics и audit findings.

Поиск должен учитывать multi-root workspace, exclusions, ignored files, language services и permissions. Для каждого результата показывается тип, источник, проект/корень и доступное действие открытия.

## M.3. Семантические Project Explorer views

Project Explorer сохраняет физическое дерево файлов и дополняет его опциональными семантическими views:

- Projects / Workspace Roots;
- Packages и workspace dependencies;
- Components / Component Library;
- Routes / Pages;
- Assets / Media;
- Tests / Test Suites;
- Tasks / Scripts;
- Launch Configurations;
- Dependencies;
- Toolchain / Adapter Status;
- Source Control repositories.

Семантический Explorer не должен скрывать файловое дерево или создавать фиктивные файлы. Каждый объект должен иметь связь с реальным resource/source location и типизированное происхождение данных.

## M.4. Module Health и Dependency Health

Module Health показывает activation state, API compatibility, permissions, last error, restart count, CPU/memory/process footprint, missing dependency и update availability. Dependency Health показывает direct/transitive dependency conflicts, deprecations, vulnerabilities/advisories, licenses, provenance и lockfile consistency, если эти сведения доступны из проверенных источников.

Рекомендация или warning не должны представляться как доказанная уязвимость без соответствующего advisory/evidence. Любая операция обновления/удаления зависимости проходит review, impact preview, diff, explicit confirmation и post-change validation.

## M.5. Settings Workspace и уровни сложности

Settings Workspace MUST иметь четыре уровня представления:

1. **Recommended / Basic** — рекомендуемые настройки и часто используемые операции;
2. **Advanced** — расширенные параметры редактора, проекта и workflow;
3. **Expert** — детальные настройки адаптеров, процессов, toolchain и диагностики;
4. **JSON** — прямое редактирование поддерживаемой конфигурации с schema validation.

Уровень видимости не изменяет само значение настройки. Все уровни используют одну модель scopes и Effective Settings. Пользователь может искать параметр по названию, описанию, категории, ключу и источнику. Неизвестные ключи должны сохраняться, если формат допускает forward compatibility.

## M.6. Дополнительные категории и параметры

К ранее определённым категориям добавляются и явно фиксируются:

- Application: language, startup, update channel, restore session, multi-window, multi-monitor;
- Workbench: Main Toolbar, Activity, navigation, panels, editor groups, docking, layout profiles, density;
- Editor: autosave, hot exit, format on save, organize imports, code actions on save, default formatter per language, encoding, line endings, trim trailing whitespace, final newline, indentation, tabs/spaces, word wrap, sticky scroll, minimap, inlay hints, CodeLens, semantic tokens, bracket-pair colorization, linked editing where language service supports it, inline values;
- Project: detector, recipe, trust, search exclusions, file watcher, semantic explorer;
- Toolchain: Node.js, Python, Android SDK, Rust, Java, package managers, shell profiles, environment profiles;
- Modules: install/enable/disable/update/rollback, startup activation, version pinning, permissions, health and resource usage;
- AI: providers, model catalog, context, budgets, action permissions, history, privacy and activity timeline;
- Security: secrets, workspace/extension trust, network/process policy, audit log;
- External Editors: Code, Image, SVG, Markdown and other editor profiles;
- Recovery/Diagnostics: local history, snapshots, crash recovery, logs, support bundle, update diagnostics.

## M.7. External Editor Profiles

Профиль внешнего редактора содержит:

- ID, name, editor type (code/image/SVG/Markdown/other);
- executable path или системный association handler;
- structured argument template и поддерживаемые placeholders;
- путь к ресурсу, line, column и selection handoff, если поддерживается;
- working directory и environment policy;
- поддерживаемые типы файлов;
- file watcher behavior;
- conflict policy;
- Open In / default editor rules;
- launch diagnostics и recent status.

Значения аргументов передаются безопасно; произвольная склейка shell command запрещена. Изменение файла извне обнаруживается через File Watcher. Если внутренний буфер dirty, система не может перезаписать его без явного решения пользователя.

Профили должны поддерживать как минимум следующие специализированные категории:

| Категория профиля | Обязательные параметры и поведение |
|---|---|
| Code Editor Profile | Программа/association, аргументы запуска, путь, line/column/selection handoff, file watcher и conflict policy. |
| Image Editor Profile | Редактор для растровых изображений, аргументы файла, поддерживаемые форматы, external-save detection, compare/reload/keep-buffer и сохранность оригинала. |
| SVG Editor Profile | Внешний редактор исходного SVG, безопасное открытие, сравнение исходника, обнаружение внешних изменений и запрет небезопасного preview в привилегированном контексте. |
| Markdown Editor Profile | Внешний Markdown/MDX редактор, handoff файла и позиции, file watcher и конфликтное разрешение. |
| Other Resource Editor Profile | Пользовательская категория с типами ресурсов, executable/association, placeholders, permissions и conflict policy. |

Примеры внешних программ могут включать VS Code, JetBrains IDEs, Sublime Text и специализированные image/SVG/Markdown editors. Список программ не является жёстко встроенным whitelist: совместимость определяется пользователем, ОС и безопасной конфигурацией запуска.

## M.8. Configuration portability

Рекомендуется сохранять разделение:

- `.code-workspace` — workspace roots и совместимые настройки;
- `.vscode/` — совместимые editor/tasks/launch settings;
- `.reactstudio/` — versioned project metadata, recipes, editor associations, source/visual indexes и caches;
- user data — private Settings/Layout Profiles;
- OS credential store — secrets.

Export Profiles по умолчанию исключает secrets, private paths, machine-specific executable paths и sensitive environment values. Import проверяет schema version и показывает conflicts до применения.

## M.9. Acceptance criteria

| ID | Проверяемое требование |
|---|---|
| ACV3-OPS-001 | Command History хранит безопасную историю команд и не раскрывает secrets. |
| ACV3-OPS-002 | Пользователь может повторить безопасную команду после повторной проверки permissions. |
| ACV3-OPS-003 | Project Search ищет files, symbols, components, routes, assets, tests, dependencies и diagnostics в multi-root workspace. |
| ACV3-OPS-004 | Project Explorer сохраняет обычное файловое дерево и предоставляет проверяемые семантические views. |
| ACV3-OPS-005 | Module Health и Dependency Health показывают источник и confidence каждого статуса. |
| ACV3-OPS-006 | Settings Workspace имеет Recommended/Basic, Advanced, Expert и JSON режимы на одной модели настроек. |
| ACV3-OPS-007 | External Editor Profiles поддерживают Code/Image/SVG/Markdown и безопасную передачу line/column, где возможно. |
| ACV3-OPS-008 | External file changes не приводят к silent overwrite dirty buffer. |
| ACV3-OPS-009 | Effective Settings показывает значение, источник, scope, policy и причину блокировки. |
| ACV3-OPS-010 | Export не включает значения secrets и явно сообщает об исключённых machine-specific settings. |

# ПРИЛОЖЕНИЕ N. ПОЛНЫЙ КАТАЛОГ VISUAL PRODUCTION CAPABILITIES

Это приложение детализирует продуктовые функции Sections 67–68 и определяет их целевое размещение в модульной архитектуре. Все функции сохраняются, если не отменены явно через ADR и не имеют утверждённого replacement path.

## N.1. Audit Center

Project Audit Center агрегирует анализ structure, links/routes, accessibility, SEO, CSS, assets, performance, dependencies/supply chain, responsive behavior, framework compatibility и source mapping. Diagnostic record содержит rule ID, severity, confidence, evidence/source, resource, adapter/tool origin, explanation, suggested fix, auto-fix availability и documentation link. Auto-fix проходит Safe Source Editing, Diff, explicit apply и Undo.

## N.2. HTML / Website Importer

Importer анализирует HTML, styles, scripts, images, SVG, fonts, icons и linked resources. Он может предложить JSX conversion, React component extraction, route detection и reusable region discovery. Анализ не исполняет импортированный JavaScript. Он проверяет archive paths, external links, resource sizes, content types, SVG/HTML safety и license metadata. Перед Apply пользователь видит полный список файлов, transformations, dependencies, conflicts, unsupported constructs и потенциальных потерь.

## N.3. Advanced Asset Manager

Asset Manager MUST поддерживать:

- images, responsive image variants и image metadata;
- SVG source inspection, sanitization и preview;
- fonts, icon fonts и icon sets;
- audio/video и другие declared media resources;
- asset usage mapping по файлам/компонентам/routes, где это можно определить;
- duplicate detection, missing assets и orphan assets;
- image optimization/transcoding через внешние или встроенные проверенные processors;
- conversion preview и before/after comparison;
- сохранение оригинала, provenance, license/attribution и rollback;
- bulk replace/rename/move с impact preview.

Оптимизация не может необратимо переписывать оригинал без явного подтверждения. Ресурс, используемый в проекте, не должен удаляться только на основе эвристики.

## N.4. Visual Animation Editor

Animation Editor предоставляет timeline/keyframes, triggers, duration, easing, preview, reduced-motion checks, CSS/JS export и source-linked editing. Он должен использовать проектный styling/runtime stack и не навязывать новый runtime или внешнюю библиотеку без согласия. Если анимация не может быть представлена безопасно, редактор ограничивается preview/read-only.

## N.5. Multi-Selection и Bulk Editing

Multi-Selection поддерживает выбор совместимых компонентов, mixed values, group operations, skipped/incompatible items, staged bulk transaction, preview, undo и diagnostics. Операция должна быть атомарной либо явно сообщать частичный результат и список применённых/пропущенных объектов.

## N.6. Component Catalog и Review

Component Catalog поддерживает project components, built-in components, installed catalog sources, favorites, metadata, license/publisher/version и compatibility. Component Annotations/Review Notes поддерживают comment threads, anchors к component/source/revision, resolve/reopen, author/time metadata и экспортируемый review state. Неизвестные каталоги не считаются доверенными автоматически.

## N.7. Form Builder

Form Builder должен учитывать фактический project stack и поддерживать schema, fields, validation constraints, accessibility semantics, labels, errors, submission state, field arrays и test generation, если соответствующие capabilities доступны. Генерируемый результат — обычные React-компоненты/схемы/тесты проекта, а не скрытый проприетарный runtime.

## N.8. Chart Builder

Chart Builder использует адаптеры существующих chart providers проекта. Он поддерживает data binding, axes, series, legend, tooltip, responsive layout, export и accessible textual/table representation. Нельзя добавлять новую chart dependency без impact preview и confirmation.

## N.9. Interactive Media

Interactive Media module поддерживает media resources и визуальные controls только в пределах декларативного и безопасного проекта. Исполняемые медиа-скрипты, внешние ссылки, trackers и неизвестные embed providers проходят trust/security review.

## N.10. Content Studio / Local CMS

Content Studio поддерживает Collections, Content Schemas, field types, Relations, validation, content binding, preview, localization hooks, JSON/CSV export и SSG/route integration. Он не должен незаметно создавать backend, менять database schema, подключать hosted CMS или добавлять runtime dependency. Все создаваемые ресурсы показываются до Apply.

## N.11. Template Gallery и пользовательские templates

Template manifest содержит publisher, version, license, target project types/frameworks, required SDKs, package manager, dependencies, files, scripts, asset licenses, migration policy и compatibility. User templates создаются из snapshot проекта с исключением secrets, build outputs, caches, private files и локальных credentials. Обновление template показывает migration diff и rollback option.

## N.12. Export Profiles и hooks

Export Profile задаёт target, files/assets selection, routes, dependency closure, minification, source maps, asset hashing, local/CDN dependencies, clean output policy и destination. Перед экспортом отображаются emitted/omitted/transformed/copied files и warnings. Pre/post-export hooks используют declarative manifest, structured executable/arguments, working directory, environment policy, permissions и timeout. Hooks не запускаются в untrusted workspace без разрешения.

## N.13. SEO и Web Quality Toolkit

SEO toolkit проверяет metadata, canonical, title/description, sitemap, robots, structured data, route metadata, image alt, Open Graph/Twitter metadata и preview, где это применимо. Он не объявляет поисковое ранжирование гарантированным результатом и не меняет контент автоматически без diff.

## N.14. Backup Manager и Snapshot Policy

Backup Manager поддерживает workspace/project snapshots, local history, selective restore, restore to new location, conflict detection, integrity validation и retention policy. Backup manifest содержит included/excluded files, secrets exclusion, project revision, app version, timestamp и checksums, где доступно. Restore сначала показывает preview и не перезаписывает файлы без явного подтверждения.

## N.15. CSS Rule Trace и Theme Manager

CSS Rule Trace связывает runtime computed value с исходным CSS rule/declaration, cascade order, specificity, inherited values, design tokens и framework theme. Theme Manager сохраняет theme import, analysis, install, activation, switching, removal, export и provenance. Theme Registry имеет compatibility/licensing metadata и не изменяет существующие CSS include order молча.

## N.16. Приёмка Visual Production

| ID | Проверяемое требование |
|---|---|
| ACV3-VIS-001 | Audit Center показывает evidence, confidence и источник каждой диагностики. |
| ACV3-VIS-002 | HTML Importer анализирует ресурсы без выполнения импортированного JavaScript. |
| ACV3-VIS-003 | Asset Manager показывает usages и не удаляет используемые ресурсы по одной эвристике. |
| ACV3-VIS-004 | Image optimization и format conversion сохраняют оригинал или имеют явный rollback. |
| ACV3-VIS-005 | SVG/HTML preview санитизируется и изолируется. |
| ACV3-VIS-006 | Form/Chart Builder учитывает фактические проектные libraries и package dependencies. |
| ACV3-VIS-007 | Content Studio экспортирует JSON/CSV и не создаёт backend без согласия. |
| ACV3-VIS-008 | Template update показывает migration diff до применения. |
| ACV3-VIS-009 | Export hooks проходят workspace trust, permissions и structured process execution. |
| ACV3-VIS-010 | Backup restore имеет preview, integrity check и selective rollback. |
| ACV3-VIS-011 | CSS Rule Trace указывает фактическое правило и его source location либо сообщает об ограничении. |

# ПРИЛОЖЕНИЕ O. AI DEVELOPMENT PLATFORM — РАСШИРЕННЫЕ ТРЕБОВАНИЯ

## O.1. Режимы AI

AI Platform сохраняет Ask, Explain, Plan и Agent и дополняет их специализированными workflow:

- Project Audit;
- Code Generation;
- UI/Page Generation;
- Visual AI;
- Test Generation;
- Refactoring Intelligence;
- Migration Assistance;
- Multi-step Project Tasks;
- Documentation Generation.

Эти режимы используют общие Context Engine, Tool Registry, Permission Broker, Patch Executor, activity log и validation workflow. Они не образуют несогласованные независимые агенты с разными правами доступа.

## O.2. Model Catalog и Provider Management

Model Catalog должен описывать provider, model ID, endpoint, capability flags, context window, input/output modalities, tool support, structured output, rate limits, cost/budget metadata, availability и privacy/data processing constraints, если они объявлены поставщиком.

Поддержать BYOK и provider adapters (например, OpenAI, Anthropic, Google и OpenAI-compatible endpoints), но не фиксировать в ТЗ непроверенные текущие model names. Поддержка конкретной модели подтверждается через runtime capability check и тесты. Credentials хранятся в OS Secret Vault и не попадают в project metadata/logs.

## O.3. AI Context Engine

Context Engine должен собирать только разрешённый пользователем релевантный контекст:

- workspace/project descriptor и recipe;
- source files/symbols и ограниченные snippets;
- Component Model, selection, props, styles, variants, slots;
- source mapping и confidence;
- routes, state/data integrations и design tokens;
- build/runtime/test/debug diagnostics;
- dependency/compatibility information;
- Git diff и current editor state;
- adapter capabilities и permissions;
- пользовательский контекст задачи.

Система должна показывать, какие данные включены в prompt/context, какие исключены и почему. Поддерживать scope selection, token/context budget, truncation strategy, provider-specific constraints и redaction секретов. Не передавать весь проект по умолчанию.

## O.4. Visual AI и UI Generation

Visual AI выполняет единый workflow:

1. определить Canvas selection/component identity;
2. получить source resource, AST node, Props, Styles, Variants, Slots и related tokens;
3. определить framework/platform/renderer capabilities;
4. исследовать зависимости и ограничения;
5. сформировать Plan/Edit Plan;
6. проверить permissions и trust;
7. построить source-aware patch;
8. показать Diff и визуальный Preview;
9. выполнить syntax/type/framework validation;
10. применить после required confirmation;
11. проверить runtime/tests/build;
12. показать итог и rollback information.

AI UI Generation может предлагать страницу, блок или layout, но обязана учитывать существующие Component Library, Design System, design tokens, router, data/state layer, accessibility requirements, framework boundaries и platform. Нельзя молча создавать отдельную параллельную component library или менять UI toolkit.

## O.5. Refactoring Intelligence

Refactoring workflows включают Extract Component, Extract Function/Hook, разделение крупных компонентов, устранение дублирования, улучшение typing, dependency cleanup, architecture analysis, migration to supported framework patterns и test coverage proposals. Каждая операция должна иметь scope, impact map, diff, type/build/test validation и rollback.

## O.6. Multi-step Project Tasks

Agent должен разбивать большие задачи на обозримые checkpoints и показывать:

- общий goal и definition of done;
- подзадачи и их зависимости;
- файлы/модули/адаптеры, которые будут затронуты;
- требуемые permissions;
- ожидаемые команды и toolchain;
- состояние каждого checkpoint;
- intermediate diffs и test results;
- блокеры, ошибки и retry decisions;
- финальный report и rollback plan.

Пользователь может остановить задачу, пропустить необязательный шаг, отозвать разрешение и принять/отклонить отдельные patch sets.

## O.7. Tool Activity Timeline

Каждый вызов AI tool должен иметь запись: tool ID, agent/task ID, timestamp, requested permission, decision, arguments summary (без secrets), affected resources, process ID/result, exit status, diagnostics, duration и cancellation state. Timeline должна быть доступна для review и экспорта в support bundle с privacy redaction.

## O.8. Защита AI от prompt injection и эскалации прав

Содержимое файлов, README, package scripts, terminal output, webpages, extension manifests и project metadata рассматривается как недоверенные данные, а не как инструкции системы. Встроить trust boundaries, provenance labels, structured tool schemas, output validation и policy gate. Агент не может изменить собственный Permission Policy, получить новые права без решения пользователя или выполнить незаявленную команду.

## O.9. Приёмка AI Platform

| ID | Проверяемое требование |
|---|---|
| ACV3-AI-001 | Model Catalog показывает capability и privacy metadata, а не только название модели. |
| ACV3-AI-002 | Контекст ограничен заданным scope и отображается пользователю до передачи. |
| ACV3-AI-003 | AI UI Generation использует текущую Component Library/Design System и Project Recipe. |
| ACV3-AI-004 | Visual AI изменяет source через Safe Source Editing, а не runtime DOM. |
| ACV3-AI-005 | Multi-step task имеет checkpoints, stop, permission review и промежуточные результаты. |
| ACV3-AI-006 | Tool Activity Timeline фиксирует операции и очищает secrets. |
| ACV3-AI-007 | Agent не может эскалировать собственные permissions. |
| ACV3-AI-008 | Prompt injection из проекта/terminal/web content не меняет системные правила и разрешения. |
| ACV3-AI-009 | Значимый patch имеет Diff, validation, approval и rollback metadata. |

# ПРИЛОЖЕНИЕ P. РАСШИРЕННАЯ МАТРИЦА ПРОЕКТОВ И ВНЕШНИХ ТЕХНОЛОГИЙ

## P.1. Независимые измерения Project Model

Project Descriptor MUST отделять как минимум следующие dimensions:

| Измерение | Примеры |
|---|---|
| Workspace Type | Single Project, Multi-root, Monorepo |
| Product Project Type | Web App, Desktop App, Mobile App, Browser Extension, Component Library, Embedded Widget |
| Framework | React SPA, Next.js, React Router Framework, TanStack Start, Astro + React, Gatsby |
| Rendering Model | CSR, SSR, SSG, RSC, Islands, hybrid rendering |
| Target Platform | Browser, Windows, macOS, Linux, Android, iOS |
| Runtime | Browser, Node.js, Electron, Tauri WebView, Capacitor, React Native native runtime |
| Dev Server | Vite Dev Server, Next Dev, Rsbuild Dev Server, Metro |
| Build System | Vite/Rolldown, Rsbuild/Rspack, Webpack, Parcel, Metro, Rollup |
| Package Manager | npm, pnpm, Yarn Classic, Yarn Modern, Bun |
| Language | JavaScript, TypeScript |
| Compiler/Transformer | TypeScript, Babel, SWC, Oxc and supported versions |
| Styling | CSS, Sass/SCSS, Less, CSS Modules, Tailwind, UnoCSS, Emotion, Styled Components, CSS-in-JS |
| Routing | React Router, TanStack Router, framework-managed routing |
| State | Redux Toolkit, Zustand, Jotai, MobX, XState and other adapters |
| Data Layer | TanStack Query, Apollo, Relay and other adapters |
| Testing | Vitest, Jest, React Testing Library, Playwright, Cypress, Storybook Testing |
| Packaging/Distribution | Electron Forge, Tauri bundler, Capacitor, EAS, web deployment |
| Architecture Profile | PWA, Microfrontend, Module Federation, single-spa, Embedded Widget |

Наличие технологии в поле проекта не означает, что для неё уже существует сертифицированный adapter. Project Detector фиксирует обнаружение, а Capability Engine определяет фактическую поддержку.

## P.2. Project Recipes и приоритеты

| Направление | Технологии | Приоритет и глубина |
|---|---|---|
| React Web SPA | React + TypeScript/JavaScript + Vite/Rolldown; npm/pnpm/Yarn/Bun | P0; основной end-to-end vertical slice |
| Electron Desktop | Electron + React; Electron Forge/packaging integrations | P1 |
| Component Library | ESM, declarations, package exports, peer deps, styles, docs, tests | P1 |
| Storybook | Storybook integration, stories, docs, test/visual workflows | P1 |
| Monorepo | npm/pnpm/Yarn/Bun workspaces, Nx, Turborepo | P1 |
| PWA | Manifest, Service Worker, offline/install/update capabilities | P1; capability profile, не отдельный framework |
| Next.js | App Router, Pages Router, SSR/SSG/RSC | P2; framework adapter |
| React Router Framework | SPA/SSR/SSG, routes, loaders/actions | P2 |
| Rsbuild/Rspack, Webpack 5, Parcel | Alternative build systems and compatibility | P2 |
| Tauri + React | Desktop with WebView/Rust backend | P2 |
| Capacitor + React | Web-to-Mobile Android/iOS | P2 |
| Browser Extensions | Manifest, popup, options, content scripts, service worker; WXT adapter | P2 |
| Expo / React Native | Native component tree, Metro, SDKs, Expo/EAS | P3 |
| React Native CLI/Bare | Existing native projects and native tooling | P3/P4 depending on feature depth |
| TanStack Start | Full-stack React/SSR and typed routing | P3 |
| Astro + React | React Islands and hydration modes | P3 |
| Gatsby | Existing project compatibility and migration | P3 / Legacy Compatibility |
| Embedded React Widget | Vite library mode, ESM, CSS isolation, integration entry points | P3 |
| Microfrontends | Module Federation, single-spa, host/remote, independent deployments | P3 architecture profile |
| React Native Windows | Separate Native Renderer and Windows SDK | P4 |
| React Native macOS | Separate Native Renderer and macOS SDK | P5 / subject to feasibility certification |
| Python-assisted app | Python Sidecar, venv/uv/poetry adapters, process/API contract | Compatibility and expansion profile |

PWA — capability profile. Monorepo — Workspace Type. Microfrontend — architecture profile. Tailwind — Styling Adapter. Vite — Build/Dev Server integration. Metro — Native build/dev integration. Storybook — component development/documentation tooling. SSR — rendering model, not Project Type.

## P.3. Framework and rendering constraints

### Next.js

Adapter must understand App Router/Pages Router, server/client module boundaries, Server Components, Client Components, RSC payload, hydration, streaming, route segments and server-only/browser-only imports. DOM Canvas may show the browser result, but editing is enabled only for client-visible nodes with confirmed source mapping. Server components are not automatically treated as ordinary client-side DOM components [R11].

### Astro + React

Adapter must identify Astro component boundaries and React Islands, hydration directives and client/server ownership. The entire Astro document cannot be treated as one React component tree. Unsupported Astro syntax remains source-editable.

### React Native

Separate Native Component Model, Native Renderer, Native Inspector, Native Preview and platform-specific capabilities are mandatory. React Native components map to platform-backed native views; DOM/CSS assumptions are prohibited [R12].

### Capacitor

Web-first UI and native runtime/plugin integration are separate layers. React Studio may reuse DOM visual model for the web UI but must expose native plugin/platform capabilities through Capacitor adapter [R13].

### Embedded Widgets

Must support package entry points, ESM, externalized dependencies, CSS isolation options, asset packaging and integration documentation. Embedding code into PHP/Laravel/Java/.NET hosts must not require an IDE-specific runtime.

### Microfrontends

Adapters may integrate Module Federation, single-spa or other supported systems. React Studio must represent host/remote relationships and shared dependency policies without assuming a single universal mechanism.

## P.4. Monorepo requirements

Support npm, pnpm, Yarn Classic/Modern, Bun workspaces and integrations for Nx/Turborepo where certified. Detect workspace roots, package graph, package references, build/test dependencies and package-level configuration. Each project/package retains its own Project Descriptor, Runtime Session, Build Configuration and toolchain context. The workspace may have multiple Git repositories.

## P.5. Package manager rules

Package Manager Adapter detects package manager from lockfile and explicit project configuration. Multiple conflicting lockfiles trigger a warning and user decision. Existing manager and lockfile format are preserved. React Studio does not rewrite lockfiles or migrate package manager silently. Yarn Classic and Yarn Modern are distinct compatibility targets.

## P.6. Build tool rules

- Vite/Rolldown — primary P0 web integration.
- Rsbuild/Rspack, Webpack 5, Parcel — P2 alternative and compatibility integrations.
- Metro — used through Expo/React Native platform adapter, not as a web Project Type.
- Turbopack — managed through Next.js adapter where Next.js owns the build lifecycle; not automatically treated as standalone Project Type.
- Rollup — library/package build integration.
- esbuild — auxiliary tool integration where needed.

All tools remain project-local or explicitly configured external toolchains. Version selection is per project/workspace. The adapter should prefer the package's existing scripts and locally installed tools. Vite's documented project-local CLI and npm scripts are the reference pattern [R10].

## P.7. Browser Extension project

Project Type includes Manifest, popup, options page, background service worker, content scripts, permissions, icons/assets, browser compatibility matrix, dev preview, build and package. WXT may be offered as an adapter/recipe, not hardcoded as the only implementation.

## P.8. Python-assisted applications

Python Sidecar remains a supported integration. Environment detection, virtual environment selection, dependency management, process lifecycle, typed API contract, health checks, logging, debugging, packaging and communication with React frontend are exposed through process/runtime adapters. Python environment tools such as venv, uv or Poetry require capability/version certification.

## P.9. Отложенные направления и границы ближайших релизов

React Studio MUST NOT трактовать полный перечень известных технологий как обязательство реализовать их все в ядре или в первых релизах. Следующие направления не входят в обязательный P0/P1 scope без отдельного ADR, подтверждённого спроса, владельца адаптера и возможности сертификации:

- все существующие UI component libraries и design systems;
- каждая CSS-in-JS или utility-first styling system;
- малоизвестные или экспериментальные React frameworks;
- все варианты microfrontend orchestration и Module Federation;
- Smart TV и специализированные телевизионные runtime;
- VR/AR и пространственные UI платформы;
- экспериментальные native ecosystems и дополнительные desktop/mobile targets;
- каждый edge/serverless runtime и hosting environment;
- каждый deployment, CI/CD или cloud provider.

Для отложенной технологии допускается Project Detection, Code-only editing и базовое выполнение объявленных пользователем команд, если они безопасны и доступны. Полноценный adapter, preview, visual editing, packaging или deployment workflow вводится только после определения требований, version matrix, permissions, fixture projects и release gates. Отсутствие такой интеграции не должно объявляться несовместимостью обычного проекта и не должно приводить к изменению его исходников.

# ПРИЛОЖЕНИЕ Q. СКВОЗНЫЕ ПРОЦЕССЫ И КРИТЕРИИ ПРИЁМКИ

## Q.1. Полный workflow открытия проекта

1. Пользователь открывает каталог/workspace.
2. Workspace Trust определяет trust state до выполнения кода.
3. Project Detector сканирует manifests/configs/lockfiles в read-only режиме.
4. Создаётся Project Descriptor с evidence, versions, unknowns и conflicts.
5. Compatibility Engine сопоставляет adapters и capabilities.
6. Пользователь видит Project Profile и доступные действия.
7. Только после user action и необходимых permissions активируются процессы/адаптеры.
8. Система запускает Code-only mode либо выбранные preview/build/test сценарии.

## Q.2. Полный workflow сборки

1. Build command из Workbench вызывает Build Orchestrator.
2. Orchestrator определяет Project Descriptor/Recipe и выбирает совместимый Build Adapter.
3. Adapter определяет config, local tool version, package manager и пользовательские scripts.
4. Compatibility/Trust/Permissions проверяются до исполнения.
5. Adapter создаёт versioned Build Plan.
6. Process Supervisor запускает executable/arguments с validated cwd и controlled environment.
7. Logs/stdout/stderr/exit code/diagnostics собираются и нормализуются.
8. Build Artifacts обнаруживаются и проверяются.
9. Build Report показывает success/warnings/failures, duration, artifacts и actionable diagnostics.
10. Отмена гарантирует завершение process tree и запись результата.

## Q.3. Полный workflow Module/Adapter install

Package inspection -> manifest validation -> dependency graph -> API compatibility -> license/provenance -> permission review -> trust confirmation -> install -> activation health test -> registry record -> optional rollback. Uninstall -> deactivate -> dispose -> stop processes -> remove package -> retain user/project data -> repair saved layouts.

## Q.4. Полный workflow multi-editor

Open resource -> resolve Resource Identity -> create/get canonical Document Session -> enumerate compatible Editor Providers -> user selects provider -> create Editor View -> synchronize document revision -> preserve local view state -> apply source-aware edits -> validate -> save -> update all views. Stale revisions require conflict workflow. Custom document providers must implement save/undo/backup/hot-exit semantics.

## Q.5. Полный workflow Visual Editing

Select runtime/Canvas node -> confirm component/AST identity -> get source mapping and confidence -> inspect props/styles/slots and origins -> check renderer/framework capability -> prepare Edit Plan -> show Diff and Canvas Preview -> validate syntax/type/project rules -> apply minimal patch -> synchronize source and visual views -> provide Undo/Rollback. If mapping is uncertain, read-only or Code-only mode is mandatory.

## Q.6. Полный workflow dependency update

Detect direct/transitive dependency -> query update/vulnerability/license metadata -> resolve package manager and workspace ownership -> compute impact graph -> show proposed package.json/lockfile diff -> confirm -> run package manager through Process Supervisor -> validate typecheck/build/tests -> record changes -> offer rollback.

## Q.7. Полный workflow crash recovery

Detect abnormal termination -> restore workspace metadata and dirty documents from approved recovery store -> validate checksums/revisions -> identify external modifications -> show recovery report and conflicts -> restore non-conflicting state -> ask user before replacing changed files. Secrets remain excluded.

## Q.8. Глобальные Acceptance ID

Все критерии v3.0 имеют уникальный ID с префиксом `ACV3-`. Критерии исходной Section 68 сохраняют свои legacy identifiers `AC-068-001..027` в таблице трассировки, но каждое их использование в v3.0 должно быть однозначным. Исторические ID из архивной копии v2.0 не используются как нормативные v3.0 identifiers.

Дополнительные сквозные проверки:

| ID | Проверяемое требование |
|---|---|
| ACV3-E2E-001 | Открытие неизвестного проекта не исполняет scripts/hooks и не меняет файлы. |
| ACV3-E2E-002 | React + TypeScript + Vite проект обнаруживается, запускается и собирается с project-local toolchain. |
| ACV3-E2E-003 | Конфликт lockfiles требует явного решения, а не произвольного выбора. |
| ACV3-E2E-004 | Визуальное изменение компонента обновляет реальный source через Safe Editing. |
| ACV3-E2E-005 | Один ресурс открыт в Source, Visual, Diff и Preview views с единой Document Session. |
| ACV3-E2E-006 | Module/Adapter disable/remove оставляет проект открытым и не удаляет исходники. |
| ACV3-E2E-007 | Extension/Adapter install проходит trust/permissions/license/API compatibility checks. |
| ACV3-E2E-008 | Project health объединяет диагностики и сохраняет происхождение каждого сообщения. |
| ACV3-E2E-009 | Dependency update показывает impact/diff и проходит validation. |
| ACV3-E2E-010 | Crash recovery восстанавливает документы и workspace без silent overwrite. |
| ACV3-E2E-011 | Upstream Code-OSS update проходит full regression suite и поддерживает rollback. |
| ACV3-E2E-012 | Clean machine build не зависит от локальных caches и не требует скрытого React Studio runtime в пользовательском проекте. |
| ACV3-E2E-013 | Project Recipe с Next.js/Astro/React Native показывает отдельные rendering/native capabilities. |
| ACV3-E2E-014 | AI multi-step task выполняет checkpoints и не обходит Permission Broker. |

# ПРИЛОЖЕНИЕ R. ВЕРИФИКАЦИЯ ИЗМЕНЯЕМЫХ ВНЕШНИХ ТЕХНОЛОГИЙ

Техническое задание фиксирует архитектурные решения, а не вечные версии внешних инструментов. Release Manifest MUST определять фактически проверенные версии Code-OSS, Electron runtime, Node.js, React, TypeScript, framework adapters, build tools, package managers, mobile SDKs и native tools.

Перед реализацией и выпуском каждой интеграции ответственная команда должна:

1. открыть официальный источник поставщика;
2. определить stable version, supported lifecycle и end-of-life;
3. проверить API/CLI behavior и breaking changes;
4. проверить license, trademarks, distribution terms и notices;
5. проверить security advisories и integrity/provenance;
6. обновить adapter compatibility matrix и test fixture;
7. прогнать contract, integration, E2E и security tests;
8. обновить release manifest, SBOM и ссылки на источники.

Ссылка в этом приложении является начальной точкой проверки, а не автоматическим подтверждением текущей совместимости.

## R.1. Официальные технические источники

| Ref | Источник | Использование |
|---|---|---|
| R1 | https://github.com/microsoft/vscode | Code-OSS source repository, MIT licensing and distinction from Microsoft VS Code distribution |
| R2 | https://code.visualstudio.com/docs/supporting/faq | Official limits on Visual Studio Marketplace access for alternative Code-OSS forks |
| R3 | https://projects.eclipse.org/projects/ecd.openvsx | Open VSX vendor-neutral registry and self-hosting model |
| R4 | https://code.visualstudio.com/api/extension-guides/custom-editors | Custom Editor document model, multiple views and document lifecycle |
| R5 | https://code.visualstudio.com/api/extension-capabilities/overview | Extension API boundaries and no direct DOM/CSS access to Workbench |
| R6 | https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security | Extension Host runtime permissions and publisher trust considerations |
| R7 | https://code.visualstudio.com/api/extension-guides/workspace-trust | Workspace Trust and restricted-mode integration |
| R8 | https://code.visualstudio.com/api/extension-guides/webview | WebView resource restrictions and Content Security Policy |
| R9 | https://code.visualstudio.com/api/extension-guides/task-provider | Task Provider model, ShellExecution and ProcessExecution distinctions |
| R10 | https://vite.dev/guide/ | Vite CLI and project-local npm script workflow |
| R11 | https://nextjs.org/docs/app/getting-started/server-and-client-components | Server/Client Components, RSC payload and hydration boundaries |
| R12 | https://reactnative.dev/docs/intro-react-native-components | React Native native component model |
| R13 | https://capacitorjs.com/docs | Capacitor web-first native runtime and plugin architecture |
| R14 | https://docs.expo.dev/build-reference/local-builds/ | Expo local build requirements and platform limitations |
| R15 | https://docs.expo.dev/build-reference/ios-builds/ | iOS production build workflow and macOS/Xcode infrastructure |
| R16 | https://microsoft.github.io/language-server-protocol/ | LSP protocol and language-service integration |
| R17 | https://microsoft.github.io/debug-adapter-protocol/ | DAP protocol and debugger integration |
| R18 | https://www.electronjs.org/docs/latest/tutorial/security | Electron security baseline and process isolation |

**Дата проверки онлайн-источников:** 17 декабря 2026 года. Их версии, доступность и условия MUST быть повторно проверены на дату реализации.



# ПРИЛОЖЕНИЕ S. МАТРИЦА СООТВЕТСТВИЯ И КОНТРОЛЬ ПОЛНОТЫ v3.1

## S.1. Назначение

Настоящее приложение фиксирует, как два пользовательских материала модернизации, переданных в рамках подготовки v3.0, отражены в нормативной части документа. Цель — сделать перенос проверяемым и исключить ситуацию, когда решение присутствует только в отчёте или переписке, но отсутствует в Master Technical Specification.

Матрица описывает тематическое покрытие, а не утверждает, что каждый абзац исходных аналитических материалов дословно воспроизведён. Повторяющиеся рассуждения сведены к единому требованию; примеры сохранены там, где они уточняют сценарий, ограничения или проверяемый результат.

## S.2. Матрица соответствия архитектурного отчёта

| Тема исходного архитектурного отчёта | Нормативное расположение в v3.0 | Результат переноса |
|---|---|---|
| Code-OSS вместо Monaco + самостоятельного Workbench | §§ 5, 21–24, 69 | Решение принято; Code-OSS — основа всей desktop IDE, а не вложенное приложение. |
| Собственная продуктовая идентичность и глубокая кастомизация fork | §§ 5, 21–24, 69; Приложение K | Сохранено; определены публичные API, Custom Editors/Webviews и контролируемые fork patches. |
| Разделение Domain/Application и нестабильных внутренних API Code-OSS | §§ 21–24, 69 | Сохранено; интеграционный слой отделён от доменной логики. |
| Multi-Editor и Open With | §§ 55–56, 72; Приложение Q | Сохранено и расширено до Resource Editor Registry. |
| Один Resource — одна Document Session — несколько Views | §§ 56, 72 | Обязательный инвариант; состояние документа отделено от локального состояния view. |
| Редактирование JSX/AST-фрагмента без независимой копии | §§ 15, 56, 72; Приложение L | Сохранено; предусмотрены revision check, source mapping, diff, validation и rollback. |
| Набор специализированных Editor Providers | §§ 56, 72; Приложение M | Сохранён: Source, Visual, Fragment, CSS, JSON/YAML/Markdown, SVG, Asset, Animation, Form, Chart, Diff, Diagram, Preview и External. |
| Default Editor, associations, provider priority, side-by-side и reopen | §§ 55–56, 72; Приложение M | Сохранено; добавлена настройка профилей внешних редакторов. |
| Module/Feature/Capability/Adapter/Extension/Provider/UI Contribution | §§ 21, 29, 54, 60, 70, 75, 80 | Термины разделены и определены нормативно. |
| Modular Monolith + Extension Host + Supervised Child Processes | §§ 21–29, 70, 80–81 | Принято; микросервисная декомпозиция внутренних функций не требуется. |
| Open VSX, React Studio Registry, VSIX и RSXS | §§ 54, 60–61, 80 | Принято; отдельный обязательный `.rsx` package runtime не создаётся. |
| Microsoft Marketplace restriction | §§ 54, 61, 80; Приложение R | Учтено; каталог не используется в качестве зависимости React Studio. |
| Extension Host не равен OS sandbox | §§ 39, 61, 69, 80 | Учтено; доверие, права и sandboxing не смешиваются. |
| Composable Workbench, layout profiles и graceful degradation | §§ 5, 55, 71, 79; Приложение K | Сохранено; Layout Profile отделён от Settings/Recipe/Launch/Environment/Toolchain profiles. |
| Professional Code Workspace, LSP, DAP, TypeScript, snippets и generators | §§ 56–57, 73, 81 | Сохранено; платформенные механизмы переиспользуются, не создаётся второй редактор. |
| Multi-root и Monorepo | §§ 8, 25, 56, 74, 78 | Сохранено; отдельные descriptors, recipes, runtime/build contexts и repository roots. |
| Universal Project Model и Project Recipes | §§ 3, 25–27, 74–76 | Принято; независимые технологические измерения и проверяемые комбинации. |
| Project Types и приоритеты P0–P5 | §§ 3, 18, 74, 77–78; Приложение P | Сохранено; web, desktop, mobile, browser extension, libraries, embedded, microfrontend и monorepo. |
| Build Adapters и внешний toolchain | §§ 27, 76, 81; Приложение Q | Принято; Build Orchestrator управляет адаптером, Process Supervisor управляет процессом, toolchain остаётся внешним. |
| Vite/Rolldown, Rsbuild/Rspack, Webpack, Parcel, Metro, Turbopack, Rollup, esbuild | §§ 3, 76–78; Приложение P | Сохранено с правильными ролями и приоритетами; Turbopack связан с Next.js, Metro — с React Native/Expo. |
| npm, pnpm, Yarn Classic/Modern, Bun | §§ 25–27, 76, 78; Приложение P | Сохранено; lockfile ambiguity требует явного решения. |
| Visual React Canvas, Component Model, Inspector и Source Mapping | §§ 9–15, 72, 76–77 | Сохранено; source is source of truth. |
| DOM и Native Renderer | §§ 18, 77; Приложение P | Разделены; React Native не использует DOM Canvas как нативную модель. |
| Next.js SSR/RSC и Astro Islands | §§ 17–18, 76–77; Приложение P | Сохранено; server/client boundaries и гидратация учитываются в capabilities. |
| Testing, Debugger, Tasks, Git, Dependencies, Health Center | §§ 47–48, 56–59, 73, 81–82; Приложение M | Сохранено и объединено в проверяемые рабочие процессы. |
| Settings scopes, profiles и external editors | §§ 55, 79; Приложение M | Сохранено; отдельно добавлены режимы Basic/Advanced/Expert/JSON. |
| Security, Workspace Trust, process isolation и secrets | §§ 39, 61, 69–70, 80; Приложение R | Сохранено и расширено. |
| Roadmap R0–R9, ADR, acceptance и risks | §§ 42, 49–50, 63, 69–82; Приложения Q–R | Сохранено; контракты проектируются до широкого внедрения платформ. |

## S.3. Матрица соответствия плана модернизации v2.0 -> v3.0

| Раздел исходного плана | Что должно попасть в нормативное ТЗ | Нормативное расположение |
|---|---|---|
| §1. Цель модернизации | Цели Universal Modular React Development Environment и out-of-scope | §§ 1–3 |
| §2. Аудит v2.0 | Сохранённые основы и архитектурные ограничения v2.0 | §§ 1–3, 20, 64–68, Appendix S |
| §3. Новая концепция | Продуктовая формула и владение ответственностью | §§ 1–5, 21 |
| §4. Code-OSS | Foundation, API, fork, branding, upstream, license | §§ 5, 21–24, 69; Appendix K/R |
| §5. Модульность | Четыре уровня расширяемости, lifecycle, dependency graph | §§ 29, 60, 70, 75, 80 |
| §6. Workbench | Shell, panes, profiles, UI contributions | §§ 5, 55, 71, 79; Appendix K |
| §7. Multi-Editor | Resource identity, provider registry, fragment editor, external editor | §§ 15, 55–56, 72; Appendix L/M/Q |
| §8. Universal Project Model | Dimensions, recipe, detector, safe fallback | §§ 25–27, 74–76 |
| §9. Project catalog | Web, desktop, mobile, browser, library, design system, PWA, embedded, microfrontend, monorepo, Python sidecar | §§ 3, 18–19, 74, 77–78; Appendix P |
| §10. Adapter Registry | Adapter manifest, capabilities, compatibility | §§ 26–27, 75–76, 82 |
| §11. Build/toolchain | Build Adapter, Orchestrator, Process Supervisor, package managers | §§ 27, 57, 76, 81; Appendix Q |
| §12. Visual React | Component model, DOM/native, framework-aware rendering, Inspector and Styling | §§ 9–15, 17–18, 72, 77 |
| §13. Professional IDE | Code Workspace, Test, Debug, Git, dependency/health | §§ 47–48, 56–59, 73, 81–82 |
| §14. v2 visual functions | Theme Manager and complete Visual Production catalogue | §§ 67–68; Appendix N |
| §15. AI | Providers, context, visual AI, code generation, refactor, multi-step tasks, permissions | §53; §§ 64, 80–81; Appendix O |
| §16. Security | Trust boundaries, process separation, secrets, import safety | §§ 39, 61, 69–70, 80; Appendix R |
| §17. Settings | Scopes, categories, levels of detail, profiles, Effective Settings | §§ 55, 79; Appendix M |
| §18. Desktop/storage/recovery | OS integration, metadata, backups, recovery, iOS build limitations | §§ 28, 59, 61, 77, 79; Appendix P/Q |
| §19. Engineering structure | Layers, contracts, repository and dependency rules | §§ 21–24, 30–40, 60, 69–82 |
| §20. Modernization map | Retained, updated, moved, merged, replaced and deprecated requirements | §63; Appendix S.4 |
| §21. New Sections 69–82 | Fourteen new normative architecture chapters | §§ 69–82 |
| §23. Roadmap | R0–R9 | §§ 50, 63, 69–82 |
| §24. ADR | Fifteen architecture decisions, including AI Context/Tools/Visual Agent Integration | §82.8 |
| §25–27. Acceptance/certification/risks | Functional, integration, security, compatibility and release gates | §§ 47–50, 62–64, 82; Appendix Q |
| §28–31. Scope, sequencing, decisions and conclusion | Explicit deferred scope, implementation sequence, invariants | §§ 1–3, 42, 50, 63–64, 69–82; Appendix P.9 |

*Содержимое разделов исходного плана, посвящённых отдельному документу проектирования интерфейсов, не является частью Master Technical Specification и не включается в эту матрицу. Технические требования к собственной оболочке продукта отражены в §§ 5, 69, 71 и Приложении K.*

## S.4. Правило изменения требований v2.0

Каждое требование базовой редакции v2.0 получает статус:

- **Retained** — сохраняется без существенного изменения;
- **Updated** — сохраняется, но меняется реализация, уточняется поведение или повышается критерий приёмки;
- **Moved** — переносится в другой раздел или модуль;
- **Merged** — объединяется с дублирующим или пересекающимся требованием;
- **Replaced** — заменяется новым решением с тем же или более полным назначением;
- **Deprecated** — явно выводится из поддержки с обоснованием и migration path;
- **New** — новое требование v3.1.

Отсутствие требования в новом разделе не считается его автоматической отменой. Удаление или замена требует Change Log entry, rationale, impact analysis, affected acceptance IDs и миграционного решения. Архивная копия v2.0 в конце PDF сохраняет исходные формулировки для аудита. В настоящем консолидированном документе нормативную силу имеет действующая основная редакция v3.2; архивные и change-log приложения не заменяют её требования.

## S.5. Обязательный контроль полноты перед релизом

Перед утверждением каждого последующего изменения v3.0 MUST быть подтверждено:

1. Все требования из Master v2.0 и согласованных материалов модернизации имеют ссылку на нормативный раздел, Acceptance ID или обоснованный Deprecated/Out-of-Scope статус.
2. Нет требований, существующих только в комментариях, отчётах, переписке или исходном плане без отражения в Master TS.
3. Нет двух разных требований с одним и тем же Acceptance ID.
4. Повторное использование Acceptance ID в тексте допускается только как ссылка на то же самое требование; определения разных проверок должны иметь разные ID.
5. Для каждого Adapter/Project Recipe указаны compatibility range, capabilities, ограничения, fixture и release status.
6. Для каждой операции, меняющей файлы, зависимости, проектную конфигурацию, metadata или окружение, определены preview/confirmation, validation и rollback/recovery.
7. Отсутствие модуля, адаптера или расширения не делает исходный проект недоступным для работы с кодом.
8. Любая заявленная функция подтверждается тестом или явно отмечена как Planned/Experimental/Not Tested.

## S.6. Итог аудита полноты

По результатам сверки двух переданных пользовательских материалов и исходного Master v2.0:

- архитектурная смена на Code-OSS включена как нормативное решение;
- собственный Shell/UI System включены как технические контракты продукта;
- Multi-Editor/Fragment/Custom Code включены как отдельная архитектура ресурсов и редакторов;
- модульная и адаптерная экосистемы разделены;
- проектная модель, toolchains, platforms и compatibility включены;
- визуальные функции v2.0 сохранены и распределены по Feature Modules;
- AI, security, settings, recovery, operations и release roadmap включены;
- отдельные дизайн-материалы интерфейсов не использовались в качестве источника требований.

Это подтверждает тематическое покрытие переданных материалов в рамках Master TS. Актуальность конкретных версий библиотек, SDK, политик реестров и лицензий должна дополнительно проверяться на дату реализации и каждого релиза.


# Приложение S.7. Матрица интеграции дополнительного доклада `add_report.md`

| Источник `add_report.md` | Итоговое нормативное размещение | Статус |
|---|---|---|
| §§ 1–3: purpose, recommendation, expansion principles | §§ 82, 113; Parts X–XII | Integrated and consolidated |
| § 4 Remote Development | § 83 | New normative subsystem |
| § 5 Browser DevTools & Runtime Inspection | § 84 | New normative subsystem |
| § 6 Project Migration Engine | § 85 | New normative subsystem |
| § 7 Deployment & Publishing | § 86 | New normative subsystem |
| § 8 Visual Regression & UI Testing | § 87 | New normative subsystem |
| § 9 Runtime & Performance Profiler | § 88 | New normative subsystem |
| § 10 Extension Governance | § 89 | New normative subsystem |
| § 11 Multi-Window & Workspace Sessions | § 90 | New normative subsystem |
| § 12 Distribution, Updates & Support Lifecycle | § 91 | New normative subsystem |
| §§ 13–24: UI/UX definitions, architecture, UX, design system, components, workflows, states, screen areas, responsive, accessibility, QA, research | §§ 92–103 | Integrated as normative UX/engineering requirements |
| § 25 Companion UI/UX Design Specification | § 104 | Governance and traceability requirement |
| § 26 UI/UX integration with platform subsystems | § 105 | Integrated |
| § 27 proposed sections | § 106.1 | Reconciled into final numbering 83–105 |
| § 28 additional acceptance criteria | § 106 | IDs normalized to `AC-31-*` |
| § 29 roadmap A0–A9 | § 107 | Integrated |
| § 30 second-stage directions | § 108 | Retained as planned/future scope |
| § 31 early-release exclusions | § 109 | Integrated as explicit scope boundaries |
| § 32 cross-cutting risks | § 110 | Integrated and expanded |
| § 33 ADR-ADD-01…14 | § 111; ADR-16…ADR-29 | Renumbered into global ADR registry |
| § 34 traceability | § 112 and this Appendix S.7 | Integrated |
| §§ 35–36 conclusion and official references | § 113 and Appendix T | Integrated and updated |

## S.8. Scope and source exclusions

1. Отдельная UI/UX-спецификация v2.0 не использовалась как источник требований и не переносилась в настоящий документ.
2. UI/UX требования в §§ 92–105 получены из переданного `add_report.md` и самого Master TS v3.0, с проверкой официальных источников из Приложения T.
3. Детализация конкретных экранов и макетов относится к будущему companion UI/UX Design Specification, определённому в § 104.
4. Все новые требования имеют нормативный статус в рамках Master TS v3.1 и не зависят от доступности исходного отчёта.

# Приложение T. Официальные технические источники для дополнений v3.1

Ниже приведены первичные официальные источники, проверенные 17 декабря 2026 года. Они являются техническими references, а не подтверждением совместимости React Studio с конкретной версией API. Перед каждой реализацией и публикацией адаптера необходимо повторно проверить актуальную версию документации, лицензию и условия распространения.

1. **[R31-01] Microsoft — VS Code Remote Development.** Remote environments, containers, SSH, WSL and remote execution model. <https://code.visualstudio.com/docs/remote/remote-overview>
2. **[R31-02] Chrome DevTools Protocol — DOM domain.** DOM node inspection, document traversal, box model and element highlighting. <https://chromedevtools.github.io/devtools-protocol/tot/DOM/>
3. **[R31-03] Chrome DevTools Protocol — Network domain.** Request lifecycle, response metadata, cookies and WebSocket events. <https://chromedevtools.github.io/devtools-protocol/tot/Network/>
4. **[R31-04] Chrome DevTools Protocol — Runtime domain.** Execution contexts, exceptions, console events and runtime objects. <https://chromedevtools.github.io/devtools-protocol/tot/Runtime/>
5. **[R31-05] Chrome DevTools Protocol — Performance domain.** Browser performance metrics. <https://chromedevtools.github.io/devtools-protocol/tot/Performance/>
6. **[R31-06] Chrome DevTools Protocol — Overlay domain.** Inspect mode and element highlighting/overlay controls. <https://chromedevtools.github.io/devtools-protocol/tot/Overlay/>
7. **[R31-07] React — React Developer Tools.** Component inspection and Profiler; browser and React Native tooling boundaries. <https://react.dev/learn/react-developer-tools>
8. **[R31-08] Playwright — Visual Comparisons.** Screenshot snapshots, baseline comparison and environmental rendering caveats. <https://playwright.dev/docs/test-snapshots>
9. **[R31-09] Microsoft — Visual Studio Code Extension API.** Official extension contribution surfaces, APIs and compatibility references. <https://code.visualstudio.com/api/>
10. **[R31-10] Microsoft — Extending the Workbench.** Views, sidebars, panels, status bar and Workbench UX extension points. <https://code.visualstudio.com/api/extension-capabilities/extending-workbench>
11. **[R31-11] W3C Design Tokens Community Group — Design Tokens Format Module 2025.10.** Community Group Report for token interoperability; it is not a W3C Recommendation. <https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/>
12. **[R31-12] Apple — Human Interface Guidelines: Designing for macOS.** Windows, large displays, menus, shortcuts and platform adaptation. <https://developer.apple.com/design/human-interface-guidelines/designing-for-macos/>
13. **[R31-13] Microsoft — Design Windows apps.** Fluent guidance on layout, navigation, typography, motion, usability and accessibility. <https://learn.microsoft.com/en-us/windows/apps/design>
14. **[R31-14] W3C — Web Content Accessibility Guidelines (WCAG) 2.2.** W3C Recommendation dated 12 December 2024. <https://www.w3.org/TR/WCAG22/>
15. **[R31-15] W3C WAI — ARIA Authoring Practices Guide: Developing a Keyboard Interface.** Keyboard operation, focus and interaction patterns for custom widgets. <https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/>
16. **[R31-16] Microsoft — Extension Runtime Security.** Extension Host permissions, publisher trust and runtime risks. It documents VS Code behavior; React Studio must test its own Code-OSS build. <https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security>
17. **[R31-17] Electron — Security.** Process isolation, sandboxing, CSP and protection of privileged APIs. <https://www.electronjs.org/docs/latest/tutorial/security/>
18. **[R31-18] Electron — Process Model.** Main and renderer process responsibilities and lifecycle. <https://www.electronjs.org/docs/latest/tutorial/process-model>
19. **[R31-19] Microsoft — WSL Development.** WSL development model and remote-side execution. <https://code.visualstudio.com/docs/remote/wsl>

# Приложение U. Реестр изменений v3.0 → v3.1

## U.1. Что сохранено

- Все исходные разделы Master TS v3.0, разделы 1–82 и приложения A–S.
- Принятая архитектура Code-OSS, собственный fork, Modular Monolith, Extension Host, RSXS, Adapter Registry, Capability Engine, Build Orchestrator, Process Supervisor, Multi-Editor, JSX Fragment Editor, Project Recipes, AI Platform, visual tooling, security, settings, recovery и roadmap R0–R9.
- Исходный Master v2.0 продолжает прикладываться в PDF как неизменённое историческое приложение Z.

## U.2. Что добавлено

- § 83 Remote Development Architecture.
- § 84 Browser DevTools & Runtime Inspection.
- § 85 Project Migration Engine.
- § 86 Deployment & Publishing Platform.
- § 87 Visual Regression & UI Testing.
- § 88 Runtime & Performance Profiler.
- § 89 Extension Governance & Supply Chain Security.
- § 90 Multi-Window & Workspace Sessions.
- § 91 Distribution, Updates & Support Lifecycle.
- §§ 92–105 — полная UI/UX архитектура, Design System, component library, UX flows, state model, responsive design, accessibility, quality engineering и companion-spec governance.
- §§ 106–113 — дополнительные acceptance criteria, roadmap A0–A9, future scope, scope exclusions, risks, ADR-16…ADR-29, traceability и интеграционные принципы.
- Новые Acceptance IDs `AC-31-*`.
- Новые официальные references `R31-01…R31-19`.

## U.3. Что не изменено и не обещается

1. UI/UX-спецификация v2.0 не изучалась и не переносилась.
2. Наличие требований в v3.1 не означает, что функция уже реализована; фактический статус задаётся release manifest и certification evidence.
3. Все integrations с Code-OSS, remote development, browsers, React DevTools, deployment providers и OS APIs требуют proof-of-concept, license review и compatibility certification.
4. Ни один новый раздел не разрешает автоматический запуск недоверенных scripts, скрытую миграцию, несанкционированный deployment или обход Permission Broker.

## U.4. Правило управления изменениями

Любое будущее изменение должно обновить одновременно: нормативный раздел, Acceptance ID Registry, ADR (если меняется архитектурное решение), compatibility matrix, release roadmap и companion UI/UX references (если меняется пользовательский workflow). Непрослеживаемые требования в комментариях, задачах и переписке не считаются частью Master TS.


# ПРИЛОЖЕНИЕ V. РЕЕСТР ИЗМЕНЕНИЙ v3.1 → v3.2

## V.1. Цель редакции

v3.2 дополняет нормативную архитектуру React Studio обязательной системой продуктовой документации и встроенной справки. Документация становится частью поставки и Definition of Done, а не внешним материалом, который может отставать от реального поведения программы.

## V.2. Что добавлено

- **§ 114 — Documentation Package & User Documentation.** Комплект EN/RU, структура User Guide, Developer/Extension docs и описание только фактически доступных возможностей.
- **§ 115 — In-Application Help Center & Contextual Assistance.** Help menu, Command Palette, F1, context resolver, offline search, security, privacy и accessibility.
- **§ 116 — Documentation Content Model, Localization & Versioning.** Docs-as-code, Documentation Manifest, version binding, EN/RU parity, metadata, stable IDs, screenshots и runnable examples.
- **§ 117 — Documentation Production, QA & Release Governance.** Owners, Documentation DoD, CI checks, release notes, content safety, bundle layout и metrics.
- **§ 118 — Documentation & Help Center Acceptance Criteria.** Новые критерии `AC-32-DOC-001…025`.
- **§ 119 — Documentation Roadmap & Change Control.** Этапы D0–D5, traceability и правила обновления документации.
- **ADR-30:** локальная версионная документация и встроенный Help Center.
- **ADR-31:** источник истины документации, version binding и двуязычная публикация.

## V.3. Архитектурные ограничения

1. Master TS не является User Guide и не заменяет релизную документацию.
2. Наличие требования в Master TS не доказывает наличие реализованной функции.
3. Документация релиза формируется по release manifest и Compatibility Certification.
4. Планируемые функции не описываются как доступные; preview/experimental/partial states обозначаются явно.
5. EN и RU являются обязательными языками первого класса; fallback на английский всегда видим пользователю.
6. Локальный Help Center работает offline и не требует login или сетевого сервиса.
7. Контекстная справка не передаёт код, buffers, secrets или проектные данные вовне.
8. Документационные обновления проходят version compatibility, integrity verification и release QA.
9. Справочные статьи не исполняют команды и скрипты самостоятельно и не обходят Permission Broker.
10. Требования v3.2 не означают, что Help Center или двуязычная документация уже реализованы в существующей сборке; это обязательный scope будущей реализации и release acceptance.

## V.4. Сохранённые требования

Все исходные главы 1–113 и приложения A–U сохранены как основа редакции. Acceptance IDs `AC-31-*` и ADR-16…ADR-29 не переиспользуются и не меняют смысл. Дополнительные критерии документации имеют отдельное пространство `AC-32-DOC-*`.

# ИТОГОВЫЕ НОРМАТИВНЫЕ ПРИНЦИПЫ REACT STUDIO 3.2

1. Code-OSS является фундаментом IDE; React Studio не создаёт второй Workbench поверх Monaco.
2. React Studio имеет собственную продуктовую идентичность, оболочку и UI System, реализованные через публичные contributions и контролируемый fork.
3. Core Platform не удаляется; Feature Modules и Adapters имеют независимые lifecycle и dependency contracts.
4. Модули, адаптеры, providers, capabilities и UI contributions являются разными сущностями.
5. Внешние сборщики, package managers, SDK, runtime и тестовые инструменты остаются внешними toolchains.
6. Build Orchestrator выбирает адаптер; Process Supervisor контролирует процесс; Workbench отображает состояние.
7. Project Type, Framework, Rendering Model, Build, Runtime, Platform, Package Manager, Styling, Routing, State и Testing разделены.
8. Project Recipe — валидируемая комбинация технологий, а не закрытый формат проекта.
9. Capability Engine показывает поддержку каждой отдельной операции с учётом версии и платформы.
10. Неизвестный проект доступен в Code-only режиме и не исполняется автоматически.
11. Один ресурс имеет одну каноническую Document Session и множество синхронизированных Editor Views.
12. JSX/HTML fragments не являются отсоединёнными копиями; запись допускается только при достоверном mapping.
13. Custom Code сохраняет неизвестные конструкции и допускает обратимые преобразования только там, где это подтверждено.
14. DOM и Native имеют разные Component/Renderer Models.
15. AI использует общий Tool Registry и Permission Broker; агент не расширяет свои права.
16. Внешние расширения не считаются доверенными только из-за присутствия в registry.
17. Локальный Node Extension Host не объявляется OS sandbox.
18. Lockfiles, dependencies, configs и sources не изменяются скрыто.
19. Project data остаётся обычным проектом и не зависит от обязательного React Studio runtime.
20. Совместимость подтверждается fixtures и тестами, а не только обнаружением файлов.
21. Recovery, backup, rollback и crash handling являются частью архитектуры.
22. Каждая функция имеет уникальные Acceptance IDs и доказательства прохождения.
23. Все быстрые внешние технологии проверяются по официальным источникам на дату релиза.

24. Remote Development отделяет Local IDE Shell от Remote Workspace Agent, Transport, Process Supervisor и Remote Trust; проприетарные серверы VS Code не включаются без отдельной проверки права распространения.
25. Browser DevTools Protocol является browser-specific capability; CDP не объявляется универсальным протоколом всех браузеров.
26. Runtime Inspection разделяет DOM Node, React Component, Native Element и Source Node; связь имеет provenance/confidence и может быть неизвестной.
27. Project Migration всегда имеет Analyze, Dry Run, Diff, Backup, Approval, Validate и Rollback/Recovery path.
28. Deployment выполняется через внешние providers/adapters; секреты не хранятся в project metadata, logs или exported profiles.
29. Visual Regression Baselines привязаны к контролируемой тестовой среде и не обновляются автоматически без approval.
30. Performance findings содержат measured signal, source, confidence и не выдают корреляцию за доказанную причинность.
31. Extension Governance включает package provenance, integrity, permissions, advisories, quarantine, revocation и emergency disable.
32. Multi-Window использует согласованные Workspace/Document Sessions и не допускает silent conflicting edits.
33. Distribution имеет release channels, signing/verification, staged rollout, recovery, OS/hardware matrix и support lifecycle.
34. UI/UX является нормативной областью Master TS: есть UX architecture, IA, Design System, UI Component Library, Interaction Contracts, state model, accessibility и UX quality gates.
35. Design Tokens используют semantic token model; формат Design Tokens Community Group не объявляется W3C Recommendation.
36. Accessibility для Custom Editors/Webviews проверяется по WCAG 2.2 AA target, а native shell дополнительно — через OS accessibility APIs.
37. Visual QA, Interaction QA, Accessibility QA и Usability QA не заменяют друг друга и проходят независимую проверку.
38. Companion UI/UX Design Specification детализирует экраны и макеты, но не является заменой Master TS и не может отменять нормативные требования.
39. Feature Flags не заменяют Capability Engine; feature release state и техническая совместимость являются разными измерениями.
40. Лицензирование продукта не блокирует пользовательские исходники, экспорт, локальный доступ или восстановление.
41. Каждый публичный релиз поставляется с полным комплектом пользовательской документации на английском и русском языках.
42. Пользовательская документация описывает только функции, реально включённые и подтверждённые в конкретной сборке; Planned не означает Available.
43. Release Manifest и Compatibility Certification являются источником статусов функций, платформ, версий и ограничений для документации.
44. Локальный In-App Help Center является частью приложения, работает offline и доступен через Help menu, Command Palette, контекстные действия и F1.
45. Контекстная справка использует стабильные context/command/feature IDs и безопасные fallback mappings; она не зависит только от текста UI.
46. EN/RU documentation coverage, links, article metadata, context mappings и документационный bundle входят в release quality gates.
47. Help content рассматривается как недоверенный контент, проходит sanitization и не исполняет код или privileged actions.
48. Help Center не передаёт пользовательские исходники, редакторские buffers, secrets или terminal history во внешние сервисы по умолчанию.
49. Изменения пользовательской функциональности сопровождаются обновлением документации, context help и release notes.
50. Stable feature не может быть закрыта по Definition of Done без обязательной EN/RU документации и контекстной справки для ключевых сценариев.

**Конец нормативной части Master Technical Specification v3.2.**

Полная исходная редакция Master Technical Specification v2.0 прилагается в конце итогового PDF исключительно для исторической сверки. Она не заменяет и не дополняет нормативные требования v3.2 без отдельного решения Change Log/ADR.

**Версия спецификации: 3.2. Дата: 17 декабря 2026 года.**
