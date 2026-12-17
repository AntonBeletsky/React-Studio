---
title: "REACT STUDIO 3.0"
subtitle: "Дополнительный архитектурный доклад: расширение платформы, UI и UX"
author: "Предложение к расширению Master Technical Specification v3.0"
date: "17 декабря 2026 года"
lang: ru-RU
---

\clearpage

# 1. Назначение доклада

Этот доклад объединяет два направления расширения React Studio 3.0:

1. дополнительные архитектурные и продуктовые подсистемы, которые закрывают пробелы между текущим Master Technical Specification v3.0 и полноценной профессиональной средой разработки;
2. полноценную модель UI/UX React Studio: пользовательские сценарии, информационную архитектуру, собственную дизайн-систему, библиотеку интерфейсных компонентов, состояния, поведение, доступность, адаптацию к платформам и проверку качества интерфейса.

Доклад предназначен для принятия решений о следующем расширении Master Technical Specification. Он не заменяет v3.0, не отменяет её решений и не является новой редакцией Master TS.

**Ключевой вывод:** React Studio следует расширять не простым добавлением новых экранов и функций, а введением формальных контрактов для runtime inspection, remote development, migration, deployment, visual quality assurance и UI/UX platform. Визуальный язык и пользовательские сценарии должны быть отдельной управляемой системой, связанной с Code-OSS Workbench, модульной архитектурой, редакторами и Project Model.

# 2. Итоговая рекомендация

Рекомендуется включить в план развития React Studio следующие дополнительные направления:

| Направление | Предлагаемая роль | Приоритет |
|---|---|---:|
| Remote Development | Работа с проектами в WSL, SSH и контейнерах | P1/P2 |
| Browser DevTools & Runtime Inspection | Анализ работающего веб-приложения | P1 |
| Project Migration Engine | Безопасная миграция фреймворков, сборщиков и зависимостей | P1 |
| Deployment & Publishing | Публикация и сопровождение развёрнутых приложений | P2 |
| Visual Regression & UI Testing | Контроль визуальных изменений | P1 |
| Runtime & Performance Profiling | Анализ React, браузера, сети и памяти | P2 |
| Extension Governance | Контроль доверия, происхождения и безопасности расширений | P1 |
| Multi-Window & Workspace Sessions | Полноценная работа с несколькими окнами IDE | P2 |
| Distribution, Updates & Support Lifecycle | Управление выпусками и поддержкой | P1 |
| UI/UX Architecture | Общая пользовательская архитектура продукта | P0 |
| React Studio Design System | Единые токены, компоненты и интерфейсные паттерны | P0 |
| Accessibility & Usability Quality | Проверяемая доступность и удобство | P0 |

Дополнительные направления второго этапа: совместная работа, API Workspace, интеграции с базами данных, Cloud Workspace, Enterprise Policies, Offline Mode и интеграции с Git hosting providers.

# 3. Принципы расширения без разрушения архитектуры v3.0

Все предлагаемые подсистемы должны соблюдать уже принятые архитектурные решения:

1. **Code-OSS остаётся фундаментом IDE.** Не создаётся второй Workbench поверх Monaco.
2. **React Studio владеет собственной продуктовой логикой.** Runtime inspection, migration, deployment, design system и UX workflows принадлежат React Studio, а не приватным внутренним структурам Code-OSS.
3. **Функции подключаются через контракты.** Адаптеры, providers, modules и UI contributions остаются разными сущностями.
4. **Внешние инструменты остаются внешними.** React Studio оркестрирует браузеры, сборщики, package managers, тесты, deployment CLIs и SDK, но не переписывает их.
5. **Project Source остаётся источником истины.** Визуальные представления и AI не создают скрытые независимые копии проекта.
6. **Безопасность является частью UX.** Пользователь видит, какая операция выполняется, с какими правами, над какими ресурсами и как отменить результат.
7. **Неполная поддержка объявляется честно.** Наличие UI-команды не означает, что технология поддерживается полноценно.
8. **Интерфейс не должен ломать базовую IDE.** Если визуальный модуль выключен, Code Workspace, файлы, Git и терминал продолжают работать.
9. **UI и UX проверяются как продуктовые требования.** Макет без сценариев, состояний, клавиатурного поведения, доступности и тестов не считается законченным.

---

# ЧАСТЬ I. ДОПОЛНИТЕЛЬНЫЕ ПЛАТФОРМЕННЫЕ ВОЗМОЖНОСТИ

# 4. Remote Development Architecture

## 4.1. Цель

React Studio должна поддерживать не только проекты, расположенные на локальном диске, но и проекты, инструментальная среда которых находится в WSL, на удалённой машине или в контейнере.

Remote Development особенно важен для проектов, где:

- целевая среда отличается от локальной ОС;
- нужен Linux toolchain на Windows;
- проект имеет тяжёлые зависимости;
- команда использует единые контейнерные development environments;
- проект выполняется на удалённой машине или сервере;
- SDK или runtime недоступен на локальном компьютере.

## 4.2. Поддерживаемые режимы

| Режим | Назначение | Планируемая поддержка |
|---|---|---|
| Local | Проект и toolchain на локальной машине | P0 |
| WSL | Linux-среда в Windows Subsystem for Linux | P1 |
| SSH Remote | Удалённая машина или VM через SSH | P2 |
| Dev Container | Проект в контейнерной среде | P2 |
| Docker-based Environment | Контейнерная среда с пользовательской конфигурацией | P2 |
| Remote Tunnel / Managed Workspace | Подключение через контролируемый удалённый канал | Future |

Наличие этих режимов в экосистеме VS Code не означает автоматическую готовность соответствующих функций в конкретной сборке Code-OSS. Каждая интеграция должна быть проверена на закреплённой версии Code-OSS, Extension API и выбранной стратегии remote host. Официальная документация Microsoft описывает модель разработки в контейнерах, на удалённых машинах и в WSL, включая перенос выполнения расширений и команд в удалённую среду [1].

## 4.3. Архитектура

Разделить:

- **Local IDE Shell** — окно React Studio, UI, локальные настройки и локальные системные диалоги;
- **Remote Workspace Agent** — агент среды проекта, обнаружение файлов, выполнение команд и доступ к удалённому toolchain;
- **Remote Extension Host** — выполнение совместимых расширений на стороне удалённой среды, если это поддерживается выбранной архитектурой;
- **Remote Process Supervisor** — запуск и завершение сборщиков, тестов, dev servers и других процессов на удалённой стороне;
- **Transport Layer** — защищённый транспорт, сессии, reconnect и контроль идентичности удалённого узла;
- **Port Forwarding Service** — публикация dev server и preview-портов в локальное окно;
- **Environment Descriptor** — ОС, архитектура, версии runtime, package manager, SDK и toolchain.

Локальный UI не должен предполагать, что путь файла, процесс, переменная окружения или порт находятся на той же машине, где запущена IDE.

## 4.4. Требования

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

## 4.5. UX-сценарии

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

## 4.6. Приёмка

- Подключение к удалённому проекту не копирует и не изменяет исходники без отдельного действия.
- Команда Build выполняется в выбранной среде.
- Диагностика содержит remote source path и корректно открывает соответствующий документ.
- После разрыва сети IDE не теряет unsaved buffers.
- Секреты не появляются в Output, Terminal history или Diagnostic payload.

# 5. Browser DevTools & Runtime Inspection

## 5.1. Цель

React Studio должна иметь единое рабочее пространство для диагностики работающего приложения. Runtime Inspection не должен быть простым окном с текстом Console. Он должен связывать runtime, React Component Tree, DOM, CSS, Network, Canvas и Source Mapping.

## 5.2. Состав подсистемы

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

Chrome DevTools Protocol содержит отдельные домены DOM, Network, Runtime, Performance и Overlay; их можно рассматривать как основу адаптера браузерной диагностики, но доступность конкретных методов зависит от версии браузера и окружения [2][3][4][5].

## 5.3. Runtime Inspection Provider Architecture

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

Официальные React Developer Tools предоставляют Components и Profiler panels для изучения компонентного дерева, props/state и проблем производительности; в React Native применяется отдельный DevTools путь [6].

## 5.4. Связь Runtime -> Canvas -> Source

Пользовательский сценарий:

1. Пользователь нажимает Inspect Element.
2. Наводит курсор на элемент работающего приложения.
3. React Studio подсвечивает область в Preview.
4. Определяет DOM node и, при наличии корректной runtime-интеграции, связанный React Component.
5. Пытается сопоставить компонент с Component Model и Source Mapping.
6. Пользователь может открыть компонент в Canvas, Inspector, Source Editor или JSX Fragment Editor.
7. Если mapping недостаточно надёжен, интерфейс показывает причину и предлагает только просмотр или переход к исходному файлу.

Отображаемая связь должна иметь provenance и confidence. Нельзя утверждать, что DOM node однозначно соответствует одному исходному React component, если это не доказано.

## 5.5. Режимы доступа

- **Observe** — безопасный режим чтения runtime-информации.
- **Inspect** — интерактивное выделение элементов и просмотр свойств.
- **Edit with Preview** — изменение source-linked CSS/props через Safe Source Editing.
- **Runtime Override** — временное изменение runtime для диагностики; оно не записывается в проект автоматически.

Любое действие, изменяющее исходники, должно возвращаться в общий Safe Source Editing pipeline. Runtime override не должен незаметно становиться сохранённым исходным кодом.

## 5.6. Browser Compatibility

Нужна матрица поддержки по браузеру, версии, transport protocol и способу запуска. Chromium DevTools Protocol нельзя объявлять универсальным стандартом всех браузеров. Для Firefox, Safari и других браузеров следует применять доступные официальные интерфейсы и соответствующие отдельные адаптеры.

## 5.7. Приёмка

- Inspect Element подсвечивает тот же элемент в Browser Preview.
- Network requests можно фильтровать и открывать детали.
- Runtime errors открывают правильный source location при наличии source maps.
- React Component и DOM node не смешиваются в одну сущность.
- Неподдерживаемые browser capabilities отображаются явно.
- Runtime inspection не отключает CSP, sandboxing или другие меры безопасности preview.

# 6. Project Migration Engine

## 6.1. Цель

Project Migration Engine должен безопасно переводить существующие проекты между версиями и технологическими конфигурациями. Это единый механизм для миграций framework, bundler, package manager, структуры проекта, кода и зависимостей.

## 6.2. Типы миграций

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

## 6.3. Migration Contract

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

## 6.4. Обязательный workflow

`Analyze -> Compatibility Check -> Migration Plan -> Backup -> Dry Run -> Diff Review -> User Approval -> Apply -> Validate -> Commit or Rollback`.

Система должна сначала построить план и показать затрагиваемые файлы. Применение миграции без предварительного анализа и возможности восстановления запрещено.

## 6.5. Безопасность и данные

- Существующие файлы не перезаписываются без учёта конфликтов.
- Команды install/build/codemod не запускаются в недоверенном проекте без разрешения.
- Lockfile не заменяется автоматически без подтверждения выбранного package manager.
- Неизвестные пользовательские настройки сохраняются.
- Секреты и `.env` не включаются в отчёты миграции.
- Для частично поддерживаемых файлов миграция должна завершаться безопасным отказом, а не частичным разрушительным преобразованием.

## 6.6. Приёмка

- Dry Run показывает ожидаемые изменения без изменения файлов.
- Backup создаётся до записи.
- Diff содержит все изменяемые файлы.
- Ошибка на середине миграции не оставляет проект в неописанном состоянии.
- Rollback возвращает исходное состояние или документирует точные исключения.

# 7. Deployment & Publishing Platform

## 7.1. Цель и границы

React Studio должна помогать готовить и публиковать приложения, но не обязана становиться хостинг-платформой. Deployment выполняется через внешние provider adapters, CLI или официальные API поставщиков.

## 7.2. Основные сущности

- Deployment Provider;
- Deployment Adapter;
- Deployment Profile;
- Environment Profile;
- Build Artifact;
- Deployment Target;
- Release Record;
- Deployment History;
- Rollback Plan.

## 7.3. Возможности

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

## 7.4. Безопасный workflow

`Select Provider -> Authenticate -> Select Target -> Validate Build -> Map Environment -> Review Changes -> Confirm -> Deploy -> Verify -> Record Release`.

Секреты хранятся в Credential Vault или во внешнем secret manager. В интерфейсе показываются имя секрета и факт наличия значения, а не его содержимое. Изменение production environment требует отдельного подтверждения.

## 7.5. Ограничения

- Отсутствие provider adapter не блокирует ручной deployment.
- React Studio не хранит секреты в project metadata.
- Удаление интеграции не должно удалять deployment из аккаунта пользователя.
- Возможность rollback не показывается, если провайдер её не предоставляет.
- Статус deployment не выводится как успешный до получения достоверного результата.

# 8. Visual Regression & UI Testing

## 8.1. Цель

Visual Regression Testing должен защищать не только пользовательские проекты, но и саму React Studio: Canvas, Inspector, Component Library, Theme Manager, Custom Editors, responsive previews и главную оболочку.

## 8.2. Виды тестов

- Screenshot Regression;
- Component Visual Tests;
- Page / Route Visual Tests;
- Responsive Viewport Tests;
- Theme Regression (Light/Dark/High Contrast);
- Interaction State Snapshots;
- Accessibility Assertions;
- Visual Tests for Component Library and Storybook;
- Desktop Workbench Screenshot Tests.

Playwright предоставляет сравнение screenshot snapshots и параметры допустимого пиксельного различия. При этом официальная документация предупреждает, что результат зависит от ОС, браузера, версии, настроек и аппаратного окружения; поэтому baseline должен быть привязан к контролируемой тестовой среде [7].

## 8.3. Baseline Management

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

## 8.4. Diff & Review

Нужны:

- side-by-side comparison;
- overlay;
- pixel diff;
- region-based diff;
- threshold configuration;
- ignore masks только с обоснованием;
- expected/actual artifacts;
- approved baseline update.

## 8.5. Приёмка

- Каждый визуальный тест имеет стабильную тестовую среду.
- Изменение screenshot baseline требует явного одобрения.
- Система отличает случайный render noise от значимого layout regression настолько, насколько позволяют выбранные методы.
- Accessibility tests не заменяются pixel comparison.

# 9. Runtime & Performance Profiler

## 9.1. Цель

React Studio должна давать разработчику возможность анализировать производительность приложения и видеть взаимосвязь между React-компонентами, браузерным рендерингом, сетью и ресурсами.

## 9.2. Состав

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

React Developer Tools предоставляет компонентный инспектор и Profiler, а DevTools Protocol exposes browser runtime and performance data through protocol domains [6][2][3][4]. React Studio должна агрегировать эти источники, но не выдавать корреляцию за причинно-следственную связь без достаточных данных.

## 9.3. Performance Findings

Каждая рекомендация должна содержать:

- измеренный сигнал;
- источник и способ измерения;
- затронутую область;
- confidence;
- предполагаемую причину;
- возможное действие;
- риск предлагаемого изменения.

AI Performance Advisor может объяснять и предлагать оптимизации, но применяет их только через Patch Review и Safe Source Editing.

# 10. Extension Governance & Supply Chain Security

## 10.1. Цель

Каталог расширений должен иметь жизненный цикл доверия и качества, а не просто список пакетов для установки.

## 10.2. Обязательные данные пакета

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

## 10.3. Governance lifecycle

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

Наличие расширения в Open VSX или другом каталоге само по себе не должно считаться доказательством безопасности. Node.js Extension Host нельзя описывать как полноценную OS sandbox: в описанной Microsoft модели VS Code extension host обладает правами самого приложения и может читать/изменять файлы, обращаться к сети и запускать внешние процессы. Для React Studio это означает необходимость отдельной модели доверия, дополнительных ограничений и process isolation [15].

## 10.4. UX требований безопасности

Перед установкой пользователь видит:

- кто издатель;
- источник пакета;
- совместимость с текущей версией React Studio;
- разрешения;
- необходимые зависимости;
- уровень доверия и известные риски;
- последствия обновления или удаления.

В UI должны быть доступны Trust, Disable, Quarantine и Report. Статус угрозы должен отличаться визуально и текстом, а не только цветом.

# 11. Multi-Window & Workspace Session Architecture

## 11.1. Цель

Полноценная многоконная среда нужна для нескольких мониторов, параллельных проектов и отдельных review/debugging workflows.

## 11.2. Сущности

- Application Instance;
- Window Session;
- Workspace Session;
- Editor Group State;
- Resource/Document Session;
- Layout Profile;
- Runtime Session;
- Remote Connection Session.

## 11.3. Требования

- Открытие нескольких окон IDE.
- Перенос Editor Groups между окнами в рамках поддерживаемой архитектуры.
- Независимое расположение панелей.
- Несколько workspace в разных окнах.
- Общие Document Sessions там, где один и тот же ресурс открыт в нескольких представлениях.
- Исключение конфликтующего параллельного редактирования.
- Восстановление окон и layout после перезапуска.
- Предупреждение о несохранённых изменениях перед закрытием.
- Безопасное поведение при закрытии remote или crashed window.

## 11.4. Приёмка

- Восстановление окна не создаёт дубликат документа с расходящимися состояниями.
- Закрытие одного окна не завершает процессы другого workspace без явной связи.
- Перенос панели не теряет пользовательские layout preferences.

# 12. Distribution, Updates & Support Lifecycle

## 12.1. Каналы выпуска

Предусмотреть каналы:

- Stable;
- Beta;
- Preview / Insiders;
- Emergency Security Update.

Конкретные названия могут измениться, но правила каналов должны быть определены до публичного распространения.

## 12.2. Обязательные функции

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

## 12.3. Hardware & OS Matrix

Должны быть определены минимальные и рекомендуемые требования для Windows, macOS и Linux, архитектур x64/ARM64, объёмов RAM, дискового пространства и размеров workspace. Значения должны утверждаться по результатам измерений и тестов, а не задаваться предположительно.

Необходимо определить эталонные тестовые профили:

- **Baseline workstation** — типовой небольшой React-проект;
- **Standard workstation** — средний проект с Canvas, TypeScript, тестами и dev server;
- **Large workspace** — monorepo с несколькими проектами, большим dependency graph и несколькими runtime sessions;
- **Remote workspace** — проект в SSH/WSL/container среде с измерением latency и reconnect behavior.

Для каждого профиля измеряются startup time, idle memory, indexing time, editor responsiveness, Canvas interaction latency, build orchestration overhead и recovery time. Целевые числовые значения утверждаются после воспроизводимых измерений.

## 12.4. Versioning & Compatibility Policy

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

## 12.5. Feature Flags & Progressive Availability

Feature Flags управляют состоянием разработки и поставки функций:

- Internal / Developer Preview;
- Experimental;
- Public Preview;
- Stable;
- Deprecated;
- Disabled / Killed.

Flag может иметь scope продукта, пользователя, workspace или экспериментальной группы, но не должен скрыто менять исходники проекта. Каждая функция должна иметь owner, описание, rollout rule, dependencies, fallback, telemetry policy (если применимо), kill switch и срок пересмотра. Отключение экспериментальной функции не должно портить project data, React Studio metadata или сохранённый layout.

Feature Flags не заменяют Adapter Capability Engine: flag управляет выпуском функции в продукте, capability описывает фактическую поддержку конкретной операции для конкретного проекта и toolchain.

## 12.6. Support Lifecycle

Каждый поддерживаемый компонент имеет статус Stable, Preview, Experimental, Deprecated, Unsupported. Для deprecated технологии требуется срок поддержки, предупреждение и migration path. Снятие поддержки требует change record и тестов миграции.

## 12.7. Product Licensing Boundary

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

# ЧАСТЬ II. UI/UX КАК ЧАСТЬ АРХИТЕКТУРЫ REACT STUDIO

# 13. Что означает добавить UI и UX в React Studio

UI и UX тесно связаны, но это разные области.

**UI (User Interface)** определяет, как интерфейс выглядит и из каких элементов состоит: окна, панели, навигация, редакторы, кнопки, поля, таблицы, деревья, цвета, типографика, иконки, визуальные состояния и анимации.

**UX (User Experience)** определяет, как пользователь решает задачи: куда он идёт, как понимает возможности, что происходит после действия, как система сообщает об ошибках, как предотвращаются потери данных, насколько легко изучить и выполнить рабочий процесс.

Для React Studio недостаточно добавить в техническое задание перечень экранов или набор цветовых токенов. При этом Master Technical Specification v3.0 уже задаёт основу собственной оболочки и UI System в §5, §55, §69, §71 и Приложении K, включая Main Toolbar, Workbench composition и правила React Studio UI System. Поэтому новые положения этого доклада должны расширять и детализировать существующую основу, а не создавать вторую конкурирующую спецификацию интерфейса. Настоящий доклад опирается на Master TS v3.0 и согласованные архитектурные решения; отдельные ранее подготовленные UI/UX-документы в качестве источника не использовались.

Нужны три взаимосвязанных уровня:

1. **UI/UX requirements в Master TS** — обязательные технические, поведенческие и проверяемые требования к интерфейсу.
2. **React Studio Design System** — токены, компоненты, паттерны, темы, правила адаптации и интерфейсный API.
3. **UI/UX Design Specification** — отдельный сопутствующий документ с экранными спецификациями, сценариями, wireframes, mockups, состояниями и handoff-материалами.

Master TS должен определять, что система обязана делать и как это проверяется. Companion UI/UX Specification должна определять конкретную экранную композицию и визуальные решения. Отдельная спецификация не должна становиться заменой архитектурных контрактов Master TS.

# 14. UI-архитектура: собственная оболочка поверх Code-OSS

## 14.1. Общий подход

React Studio должна иметь собственную визуальную идентичность, но не должна отбрасывать сильные стороны Code-OSS Workbench.

Нужно совместить:

- знакомую IDE-модель: Activity Bar, Explorer, Editor Groups, Terminal, Problems, Search, SCM и Status Bar;
- собственные React Studio workspaces и основные workflows;
- собственные визуальные рабочие области: Canvas, Component Tree, Inspector, Component Diagram, Asset Manager, Animation Editor и Runtime Inspection;
- собственную UI System и дизайн-токены;
- platform-aware поведение окон и системных меню.

Официальный Extension API описывает contribution points для view containers, views, Webviews и status bar contributions. Их следует использовать там, где они покрывают нужный сценарий [8][9]. Если требуется изменить глобальное поведение или структуру самого Workbench, это должно выполняться контролируемым fork Code-OSS, а не хаками через произвольный DOM/CSS расширений.

## 14.2. Три уровня UI customization

| Уровень | Где применяется | Правило |
|---|---|---|
| Native Workbench Contributions | Views, commands, menus, status, themes, editors | Приоритетный способ |
| React Studio Custom Editors / Webviews | Canvas, Inspector surfaces, Diagram, Form/Chart/Animation editors | Использовать для самостоятельных специализированных интерфейсов |
| Controlled Code-OSS Fork | Глобальная Shell, top-level layout, глубокие изменения Workbench | Ограниченные патчи с upstream policy |

## 14.3. Запрет на параллельную IDE

Нельзя строить весь интерфейс React Studio как одну большую React Webview, внутри которой заново реализуются вкладки, панели, дерево файлов, терминал, поиск, настройки и редактор кода.

Нельзя поддерживать две конкурирующие системы:

- Code-OSS Workbench;
- отдельный самописный Workbench React Studio.

React Studio добавляет продуктовые поверхности и workflows к Workbench, а не заменяет базовую IDE второй независимой IDE.

# 15. UX-архитектура и пользовательские задачи

## 15.1. Пользовательские профили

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

## 15.2. UX-принципы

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

## 15.3. Информационная архитектура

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

# 16. React Studio Design System

## 16.1. Назначение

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

## 16.2. Слои Design System

1. **Design Tokens** — цвета, типографика, размеры, spacing, elevation, motion, focus, density.
2. **Primitives** — Button, IconButton, Input, Select, Checkbox, Toggle, Tooltip, Badge, Divider, Surface.
3. **Composite Components** — Toolbar, Search Field, Tree Item, Tabs, Data Table, Inspector Field, Property Row, Dialog, Menu.
4. **Interaction Patterns** — command execution, selection, bulk edit, drag/drop, async operation, conflict resolution.
5. **Product Patterns** — Project Wizard, Adapter Setup, Build Report, AI Patch Review, Migration Review, Deployment Review.
6. **Workbench Integration** — tokens and component styles mapped to host theme APIs and Custom Editor surfaces.

## 16.3. Token categories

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

## 16.4. Формат токенов

Рекомендуется хранить design tokens в машиночитаемом формате с именованными группами, алиасами и темами, обеспечив экспорт в CSS variables и формат, пригодный для дизайнерских инструментов.

Design Tokens Format Module 2025.10 опубликован Design Tokens Community Group при W3C; сам документ прямо указывает, что это отчёт Community Group, а не W3C Standard и не документ W3C Standards Track. Его можно использовать как межинструментальный формат обмена, не объявляя обязательным веб-стандартом [10].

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

## 16.5. Theme Bridge

Theme Bridge отвечает за согласование:

- React Studio tokens;
- Code-OSS theme colors;
- editor semantic colors;
- Custom Editor CSS variables;
- component states;
- system light/dark preferences;
- high contrast.

Изменение темы должно обновлять все React Studio поверхности последовательно, без смешивания старых и новых токенов в разных вкладках.

# 17. UI Component Library и Contribution API

## 17.1. Базовые компоненты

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

## 17.2. Component Contract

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

## 17.3. Contribution API для модулей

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

# 18. UX Workflow Design

## 18.1. Основные пользовательские потоки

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

## 18.2. UX Contract для любой команды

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

# 19. Состояния интерфейса и обратная связь

## 19.1. Общая матрица состояний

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

## 19.2. Ошибки

Ошибка должна сообщать:

1. Что произошло.
2. Какой ресурс или действие затронуты.
3. Что пользователь может сделать дальше.
4. Что уже было изменено.
5. Можно ли безопасно повторить действие.
6. Есть ли rollback или recovery.

Технический stack trace доступен для диагностики, но не заменяет понятного пользовательского сообщения.

## 19.3. Confirmation Policy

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

# 20. Экранные области и требования к UX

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

# 21. Responsive и platform-aware UI

## 21.1. Desktop-first, но не fixed-size

React Studio остаётся desktop-first IDE. Это не означает, что окно должно быть жёстко привязано к одному размеру. Workbench должен перестраиваться при изменении доступной ширины, высоты, масштаба дисплея и состава панелей.

## 21.2. Принципы адаптации

- Основной Editor Group не должен терять рабочее пространство из-за множества открытых панелей.
- Inspector и второстепенные views могут переходить в скрываемую/перемещаемую область.
- При малой ширине должны включаться компактные подписи и сокращённые toolbars.
- Для плотных таблиц должен применяться горизонтальный scroll или альтернативная карточная проекция, если она сохраняет информацию.
- Диалог не должен выходить за пределы доступной рабочей области.
- Drag-and-drop должен иметь клавиатурную альтернативу.
- При переносе окна между мониторами должно сохраняться корректное масштабирование.
- Layout Profiles могут иметь compact/comfortable density.

## 21.3. OS integration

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

Необходимо следовать системным конвенциям там, где они повышают предсказуемость. Apple Human Interface Guidelines подчёркивают работу с большими дисплеями, несколькими окнами, меню, shortcut и настройкой пространства; Windows Fluent guidance включает навигацию, layout, typography, motion, usability и accessibility [11][12].

## 21.4. Touch и pen

Touch не является основным способом работы IDE, однако основные операции на совместимых устройствах должны иметь разумные target sizes и не зависеть от hover. Pen support для Canvas и selection можно вынести в отдельный capability.

# 22. Accessibility & Inclusive UX

## 22.1. Нормативная база

Для веб-поверхностей React Studio, Custom Editors и Webviews рекомендуется базовый уровень WCAG 2.2 AA. WCAG 2.2 является W3C Recommendation от 12 декабря 2024 года [13].

Для сложных интерактивных widgets нужно применять проверенные keyboard interaction patterns WAI-ARIA Authoring Practices Guide; WAI отмечает, что ARIA сама по себе не добавляет поведение клавиатуры, поэтому focus management и keyboard support должны реализовываться явно [14].

Для native shell дополнительно проверяются accessibility APIs соответствующей ОС и взаимодействие с системными screen readers. Для Webviews и Custom Editors также обязательны CSP, изоляция контекста и ограниченный bridge к привилегированным API; рекомендации Electron по безопасности отдельно подчёркивают необходимость sandboxing и запрет на раскрытие необработанных privileged APIs недоверенному web content [16]. Разделение main и renderer processes должно соответствовать фактической модели Electron, а не только абстракциям React Studio [17].

## 22.2. Обязательные требования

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

## 22.3. IDE-specific accessibility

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

## 22.4. Accessibility acceptance

- Smoke test с keyboard-only для основных workflows.
- Проверка screen readers на поддерживаемых ОС.
- Автоматические accessibility tests там, где применимо.
- Ручной review сложных widgets.
- Проверка темы High Contrast и zoom.
- Проверка reduced motion.

# 23. UI/UX Quality Engineering и Design QA

## 23.1. Качество UI нельзя проверять только screenshot-ами

Нужны четыре независимые линии контроля:

1. **Visual QA** — визуальное совпадение с утверждённой системой и макетами.
2. **Interaction QA** — правильное поведение, состояния и переходы.
3. **Accessibility QA** — клавиатура, semantics, screen readers, contrast.
4. **Usability QA** — понятность и эффективность реальных сценариев.

Visual Regression не заменяет UX testing. Автоматический тест может подтвердить пиксельное совпадение, но не доказывает, что пользователь понимает, как решить задачу.

## 23.2. Обязательные тесты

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

## 23.3. Design QA workflow

`Design Spec -> Implementation -> Component Tests -> Interaction Tests -> Accessibility Audit -> Visual Regression -> Usability Review -> Release Gate`.

Каждое значимое UI изменение должно содержать ссылки на требование, design artifact, changed components, test results и известные ограничения.

# 24. User Research, Usability Testing и UX Metrics

## 24.1. Пользовательское тестирование

Перед принятием крупных навигационных или workflow решений необходимо проверять реальные пользовательские задачи на прототипах или работающей сборке.

Типы исследований:

- moderated usability tests;
- unmoderated task tests;
- expert review;
- keyboard-only walkthroughs;
- accessibility testing;
- onboarding comprehension tests;
- workflow timing and error analysis.

## 24.2. Метрики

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

## 24.3. Definition of UX Done

UX считается готовым, если:

- сценарий имеет определённого пользователя и цель;
- пользователь понимает текущий контекст;
- все ключевые состояния и ошибки описаны;
- есть keyboard alternative;
- опасные действия защищены;
- доступность проверена;
- usability review не выявил блокирующих проблем;
- есть критерии приёмки и regression coverage.

# 25. UI/UX Design Specification как сопутствующий документ

## 25.1. Почему нужен отдельный документ

Master Technical Specification не должен содержать сотни страниц конкретных макетов, пиксельных размеров каждого компонента, вариантов экранов и анимационных раскадровок. Это превратит технический документ в трудно поддерживаемый UI-каталог.

Рекомендуется вести отдельный companion document: **React Studio UI/UX Design Specification**.

Он должен быть подчинён Master TS и ссылаться на его requirement IDs.

## 25.2. Предлагаемая структура Companion UI/UX Specification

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

## 25.3. Связь документов

- Master TS задаёт обязательное поведение и технические контракты.
- UI/UX Specification задаёт конкретное экранное представление и interaction detail.
- Design System source package является реализацией токенов и UI компонентов.
- Figma или другой дизайн-инструмент хранит визуальные артефакты и прототипы, но не заменяет нормативные тексты.
- Любое расхождение между макетом и Master TS должно проходить Change Request.

# 26. Интеграция UI/UX с новыми платформенными подсистемами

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

# 27. Предлагаемые новые разделы Master Technical Specification

Рекомендуется включить в следующую нормативную редакцию Master TS следующие разделы. Нумерация продолжает разделы 1–82, чтобы не ломать существующую трассировку.

| Раздел | Название | Содержание |
|---:|---|---|
| 83 | Remote Development Architecture | SSH, WSL, Dev Containers, remote agent, transport, ports |
| 84 | Browser DevTools & Runtime Inspection | DOM, React, Console, Network, Application, Performance |
| 85 | Project Migration Engine | Analyze, dry run, diff, backup, apply, validate, rollback |
| 86 | Deployment & Publishing Platform | Providers, profiles, artifacts, secrets, releases |
| 87 | Visual Regression & UI Testing | Baselines, screenshot diff, component/page visual tests |
| 88 | Runtime & Performance Profiler | React/browser/network/memory profiling |
| 89 | Extension Governance & Supply Chain | Publisher, integrity, trust, quarantine, revocation |
| 90 | Multi-Window & Workspace Sessions | Window sessions, shared documents, restore |
| 91 | Distribution, Updates & Support Lifecycle | Channels, signing, staged updates, lifecycle |
| 92 | UX Principles & User Workflow Architecture | Users, tasks, usability principles, UX done |
| 93 | Information Architecture & Navigation Model | Workbench IA, navigation, command discovery |
| 94 | React Studio Design System & Token Architecture | Tokens, themes, density, theme bridge |
| 95 | UI Component Library & Contribution API | Primitives, composites, patterns, extension contributions |
| 96 | Interaction Contracts & Workflow State Model | States, errors, progress, confirmation, undo |
| 97 | Responsive & Platform-aware UI | OS behavior, resize, DPI, multi-monitor, touch |
| 98 | Accessibility & Inclusive UX | WCAG 2.2 AA, keyboard, screen readers, high contrast |
| 99 | Usability Testing & UX Quality Engineering | Research, interaction QA, visual regression, UX metrics |
| 100 | UI/UX Documentation Governance & Traceability | Companion spec, handoff, cross-reference, change control |

Эти разделы не должны дублировать §5, §55, §69, §71 и другие разделы v3.0. Их задача — формализовать существующие общие положения и дополнить конкретные пробелы. При интеграции в Master TS часть материала может быть перемещена в существующие разделы, если это уменьшает дублирование и сохраняет трассировку.

# 28. Критерии приёмки дополнительного доклада

Для предотвращения конфликтов с текущими Acceptance IDs используется отдельный namespace `AC-ADD-*`. При интеграции в Master TS идентификаторы должны быть проверены глобальным registry.

## 28.1. Remote Development

- **AC-ADD-REMOTE-001** — система различает local и remote workspace.
- **AC-ADD-REMOTE-002** — remote build/test commands выполняются в remote environment.
- **AC-ADD-REMOTE-003** — потеря соединения не удаляет unsaved buffers.
- **AC-ADD-REMOTE-004** — port forwarding показывает процесс, порт и действие остановки.
- **AC-ADD-REMOTE-005** — trust и permissions применяются к удалённому окружению.

## 28.2. Runtime Inspection

- **AC-ADD-RUNTIME-001** — Inspect Element выделяет выбранный DOM node.
- **AC-ADD-RUNTIME-002** — Network panel показывает request lifecycle и ошибки.
- **AC-ADD-RUNTIME-003** — runtime errors переходят к source location при корректных source maps.
- **AC-ADD-RUNTIME-004** — DOM node, React Component и AST node остаются разными сущностями.
- **AC-ADD-RUNTIME-005** — отсутствие надёжного mapping отображается как limitation, а не как точная связь.

## 28.3. Migration

- **AC-ADD-MIGRATION-001** — Dry Run не изменяет проект.
- **AC-ADD-MIGRATION-002** — перед применением создаётся restore point/backup.
- **AC-ADD-MIGRATION-003** — все изменяемые файлы показываются в Diff Review.
- **AC-ADD-MIGRATION-004** — failed migration имеет rollback или документированный recovery path.
- **AC-ADD-MIGRATION-005** — unknown constructs не уничтожаются автоматически.

## 28.4. Deployment

- **AC-ADD-DEPLOY-001** — deployment profile валидируется до запуска.
- **AC-ADD-DEPLOY-002** — production deployment требует явного подтверждения.
- **AC-ADD-DEPLOY-003** — secrets не раскрываются в UI, logs и metadata.
- **AC-ADD-DEPLOY-004** — deployment history хранит статус, артефакт и provider reference.
- **AC-ADD-DEPLOY-005** — rollback показывается только при поддержке провайдера.

## 28.5. Visual Regression

- **AC-ADD-VISUAL-001** — baseline закреплён за тестовой средой.
- **AC-ADD-VISUAL-002** — failed comparison показывает expected/actual/diff.
- **AC-ADD-VISUAL-003** — baseline update требует approval.
- **AC-ADD-VISUAL-004** — theme и viewport matrix включены в visual tests.
- **AC-ADD-VISUAL-005** — visual tests не считаются заменой accessibility tests.

## 28.6. Performance

- **AC-ADD-PERF-001** — profiling session имеет источник измерений и runtime target.
- **AC-ADD-PERF-002** — React commits и browser events не смешиваются без явной корреляции.
- **AC-ADD-PERF-003** — рекомендации показывают измеренные сигналы и confidence.
- **AC-ADD-PERF-004** — AI optimization проходит Patch Review.

## 28.7. Extension Governance

- **AC-ADD-EXT-001** — пакет показывает publisher, version, hash/provenance и permissions.
- **AC-ADD-EXT-002** — несовместимый пакет не активируется молча.
- **AC-ADD-EXT-003** — package quarantine отключает вклад пакета без удаления project source.
- **AC-ADD-EXT-004** — emergency disable и rollback доступны уполномоченному пользователю.
- **AC-ADD-EXT-005** — наличие пакета в registry не обозначается как гарантия безопасности.

## 28.8. Multi-window и Updates

- **AC-ADD-WIN-001** — несколько окон могут работать с разными workspace.
- **AC-ADD-WIN-002** — общая Document Session не расходится между views/windows.
- **AC-ADD-WIN-003** — восстановление сохраняет dirty state или явно предупреждает о потерях.
- **AC-ADD-UPDATE-001** — update package проверяется до установки.
- **AC-ADD-UPDATE-002** — failed update имеет recovery/rollback strategy.
- **AC-ADD-UPDATE-003** — release channel и support status видимы пользователю.

## 28.9. UI/UX

- **AC-ADD-UI-001** — все ключевые пользовательские workflows имеют описанные flows, preconditions, success и error states.
- **AC-ADD-UI-002** — основная оболочка и Custom Editors используют общую semantic token system.
- **AC-ADD-UI-003** — UI components имеют описанные variants, states и keyboard rules.
- **AC-ADD-UI-004** — пользователь может выполнить ключевые действия без мыши.
- **AC-ADD-UI-005** — disabled/partial capabilities имеют видимое объяснение.
- **AC-ADD-UI-006** — для destructive и external actions определены confirmation/undo rules.
- **AC-ADD-UI-007** — основные интерфейсы проходят WCAG 2.2 AA-oriented review.
- **AC-ADD-UI-008** — High Contrast и Reduced Motion support проверены.
- **AC-ADD-UI-009** — screen reader проверка выполнена на поддерживаемых ОС.
- **AC-ADD-UI-010** — изменения ключевых экранов проходят visual regression.
- **AC-ADD-UI-011** — критические workflows проходят usability test.
- **AC-ADD-UI-012** — изменения UI имеют traceability к Master TS requirements.
- **AC-ADD-UI-013** — интерфейс адаптируется к resizing, DPI и нескольким мониторам.
- **AC-ADD-UI-014** — пользователь видит состояния loading, error, conflict, recovery и offline, где они применимы.
- **AC-ADD-UI-015** — React Studio Webviews не имеют произвольного доступа к privileged APIs.

# 29. Roadmap дополнительных направлений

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

# 30. Дополнительные направления второго этапа

Следующие функции полезны, но не должны блокировать основной React Studio roadmap.

## 30.1. Collaboration

- shared sessions;
- presence indicators;
- comments and review annotations;
- collaborative review;
- controlled session sharing;
- conflict-aware collaboration.

Обязательное требование: доступ к проекту и удалённое совместное управление должны иметь явную модель identity, permissions, audit и privacy.

## 30.2. API Workspace

- REST client;
- OpenAPI inspection;
- GraphQL explorer;
- WebSocket client;
- request collections;
- environment variables and secret references;
- typed API client generation.

## 30.3. Database Integrations

Подключение к базам данных следует реализовывать отдельными расширениями и адаптерами. Полноценный database IDE не является обязательной частью React Studio Core.

## 30.4. Cloud Workspace

Облачная среда разработки должна строиться поверх Remote Development contracts. Это отдельный hosting/service project и не должно автоматически включаться в локальный desktop продукт.

## 30.5. Enterprise Policies

- централизованные policies;
- approved extension lists;
- locked settings;
- managed updates;
- audit export;
- identity provider integration;
- controlled AI providers and data policies.

## 30.6. Offline Mode

- открытие локальных проектов;
- локальная документация и registry cache;
- локальный build/test/debug;
- отложенное обновление metadata;
- ясная маркировка функций, которым нужен network access.

## 30.7. Git Hosting Integrations

GitHub, GitLab и другие хостинги подключаются отдельными provider adapters и не заменяют Git core.

# 31. Что не следует делать обязательным scope ранних релизов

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

# 32. Сквозные риски и меры контроля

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

# 33. Решения, которые следует закрепить отдельными ADR

Рекомендуется оформить отдельные Architecture Decision Records:

- **ADR-ADD-01:** Remote Development execution and connection model.
- **ADR-ADD-02:** Browser DevTools Protocol adapter strategy and supported browsers.
- **ADR-ADD-03:** React DevTools integration and version compatibility.
- **ADR-ADD-04:** Migration transaction, backup and rollback model.
- **ADR-ADD-05:** Deployment provider abstraction and secret handling.
- **ADR-ADD-06:** Visual regression infrastructure and baseline governance.
- **ADR-ADD-07:** Runtime performance data model and profiling correlation.
- **ADR-ADD-08:** Extension governance, package integrity and emergency revocation.
- **ADR-ADD-09:** Multi-window document/workspace session semantics.
- **ADR-ADD-10:** React Studio Design System package and token format.
- **ADR-ADD-11:** UI Contribution API and custom editor design rules.
- **ADR-ADD-12:** WCAG/accessibility target and platform accessibility matrix.
- **ADR-ADD-13:** Companion UI/UX Design Specification governance.
- **ADR-ADD-14:** Product telemetry and privacy boundaries.

Каждый ADR должен включать context, decision, alternatives, consequences, risks, affected sections, acceptance IDs и migration/compatibility impact.

# 34. Трассировка к Master Technical Specification v3.0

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

При интеграции в Master TS требования должны быть перенесены в подходящие существующие разделы или новые разделы 83–100. Добавление новой главы не должно создавать дублирующий набор требований без единого owner и Acceptance IDs.

# 35. Заключение

React Studio 3.0 уже имеет фундаментальные решения для современной React IDE: Code-OSS, модульность, адаптеры, Project Recipes, Build Orchestrator, Multi-Editor, Visual React, AI и безопасность. Следующий этап должен усилить не количество функций как таковых, а связность пользовательского и технического опыта.

**Самые важные дополнения к платформе:**

1. Browser DevTools & Runtime Inspection;
2. Project Migration Engine;
3. Visual Regression & UI Testing;
4. Remote Development;
5. Extension Governance;
6. Deployment & Publishing;
7. Runtime & Performance Profiler.

**Самое важное дополнение к пользовательской архитектуре:**

React Studio должна получить собственную целостную UI/UX систему, состоящую из:

- формальной UX-архитектуры и карты пользовательских задач;
- понятной Information Architecture;
- Design System и semantic design tokens;
- общей UI Component Library;
- стандартизированного Contribution API;
- Interaction Contracts и State Model;
- platform-aware layout;
- Accessibility baseline;
- Usability Testing и Design QA;
- отдельной, связанной с Master TS UI/UX Design Specification.

Таким образом, продукт будет развиваться не как набор функциональных панелей, а как единая профессиональная среда, где код, визуальное редактирование, runtime, тесты, миграция, deployment и расширения работают по общей модели и имеют согласованный пользовательский опыт.

**Рекомендуемое решение:** принять этот доклад как основание для подготовки следующего дополнения Master Technical Specification и companion UI/UX Design Specification. Архитектурные контракты UI/UX, accessibility и design tokens следует закладывать на раннем этапе. Детализацию конкретных экранов выполнять постепенно, начиная с критических workflows.

---

# 36. Официальные технические источники

Все внешние ссылки ниже относятся к официальным сайтам разработчиков технологий, стандартам или первичным документационным ресурсам. Сведения проверены 17 декабря 2026 года. Версии API, browser protocol и toolchains должны перепроверяться при реализации и выпуске каждого адаптера.

1. **Microsoft - VS Code Remote Development.** Модель разработки в контейнерах, на удалённых машинах и WSL.  
   https://code.visualstudio.com/docs/remote/remote-overview
2. **Chrome DevTools Protocol - DOM domain.** DOM inspection, node lookup, box model and highlighting.  
   https://chromedevtools.github.io/devtools-protocol/tot/DOM/
3. **Chrome DevTools Protocol - Network domain.** Network requests, responses, cookies and WebSocket events.  
   https://chromedevtools.github.io/devtools-protocol/tot/Network/
4. **Chrome DevTools Protocol - Runtime and Performance domains.** Runtime evaluation, exceptions, console events and performance metrics.  
   https://chromedevtools.github.io/devtools-protocol/tot/Runtime/  
   https://chromedevtools.github.io/devtools-protocol/tot/Performance/
5. **Chrome DevTools Protocol - Overlay domain.** Inspect mode and element highlighting overlays.  
   https://chromedevtools.github.io/devtools-protocol/tot/Overlay/
6. **React - React Developer Tools.** Components and Profiler tools, including React Native DevTools direction.  
   https://react.dev/learn/react-developer-tools
7. **Playwright - Visual Comparisons.** Screenshot snapshots, baseline comparisons and rendering caveats.  
   https://playwright.dev/docs/test-snapshots
8. **Microsoft - Visual Studio Code Extension API.** Extension capabilities, theming, views, custom editors, Webviews, Tasks and Debugger integrations. Используется как API-reference для соответствующего Code-OSS baseline; совместимость конкретной сборки обязательна к проверке.  
   https://code.visualstudio.com/api/
9. **Microsoft - Extending the Workbench.** Workbench surfaces and UI contribution model.  
   https://code.visualstudio.com/api/extension-capabilities/extending-workbench
10. **W3C Design Tokens Community Group - Design Tokens Format Module 2025.10.** Межинструментальный формат обмена токенами; не является W3C Recommendation.  
    https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/
11. **Apple - Human Interface Guidelines: Designing for macOS.** Multi-window workflows, large displays, menu bar, shortcuts and customization.  
    https://developer.apple.com/design/human-interface-guidelines/designing-for-macos/
12. **Microsoft - Windows App Design.** Fluent design guidance for navigation, layout, typography, motion, usability and accessibility.  
    https://learn.microsoft.com/en-us/windows/apps/design
13. **W3C - Web Content Accessibility Guidelines (WCAG) 2.2.** W3C Recommendation, 12 December 2024.  
    https://www.w3.org/TR/WCAG22/
14. **W3C WAI - ARIA Authoring Practices Guide: Developing a Keyboard Interface.** Keyboard support, focus and interaction patterns for widgets.  
    https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/
15. **Microsoft - Extension runtime security.** Runtime permissions of the Node.js extension host and extension publisher trust. Документация VS Code используется как технический reference; конкретные permissions Code-OSS baseline обязательны к проверке.  
    https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security
16. **Electron - Security.** Process isolation, sandboxing, CSP and protection of privileged APIs.  
    https://www.electronjs.org/docs/latest/tutorial/security/
17. **Electron - Process Model.** Main and renderer process architecture.  
    https://www.electronjs.org/docs/latest/tutorial/process-model/

---

**Конец документа `add_report.md`.**
