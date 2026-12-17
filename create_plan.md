# React Studio 4.0 — Documentation Creation Plan

**Статус:** план подготовки документации  
**Документационная редакция:** React Studio 4.0  
**Целевая версия программного продукта:** React Studio 1.0.0  
**Базовый исходный материал:** React Studio Master Technical Specification v3.2 (17 декабря 2026 года)  
**Назначение:** определить, какие нормативные документы будут созданы, как будет перенесён и исправлен материал v3.2, как будет встроена полная UI/UX-спецификация и какой итоговый комплект документации должен быть получен.

---

## 1. Цель и итоговый результат

Необходимо подготовить новую редакцию документации React Studio — **React Studio 4.0**. Она должна стать непротиворечивой, пригодной для реализации и проверки системой требований, а не очередной компиляцией продуктовых идей, архитектурных принципов и списков потенциальных функций.

Документация версии 4.0 описывает и регулирует разработку программного продукта **React Studio 1.0.0**. Номера документации и программы относятся к разным объектам и не должны смешиваться:

- **React Studio 4.0** — версия нормативного комплекта документации;
- **React Studio 1.0.0** — первая стабильная версия самого приложения;
- последующие изменения документации получают собственные редакции 4.0.x / 4.1 и т. д.; они сами по себе не меняют версию приложения;
- версия приложения изменяется по правилам управления релизами программного продукта и не обязана совпадать с номером документации.

Результатом должен стать комплект из **трёх согласованных нормативных документов**:

1. **React Studio 4.0 — Product & Architecture Specification** — что представляет собой продукт, какие у него архитектурные принципы, системные границы и долгосрочная модель.
2. **React Studio 4.0 — Release Implementation & UI/UX Specification** — что именно реализуется для React Studio 1.0.0, как это должно работать и как должен выглядеть интерфейс. Полная UI/UX Design Specification входит в этот документ и не создаётся отдельно.
3. **React Studio 4.0 — Engineering Contracts & QA Registry** — единые машинно-проверяемые контракты, реестры требований и критерии приёмки.

Дополнительно допускаются вспомогательные материалы: индекс документации, ADR, Figma-файлы, схемы, диаграммы, тестовые fixtures, JSON Schema, YAML/JSON-реестры, release manifest и пользовательская документация. Они не должны образовывать четвёртый конкурирующий нормативный документ или дублировать требования без трассировки.

### 1.1. Главный принцип

**Архитектурная полнота не означает обязательство реализовать все описанные возможности в React Studio 1.0.0.**

Каждая функция должна иметь явный статус: обязательна для версии 1.0.0, предусмотрена архитектурой, запланирована на будущую версию, экспериментальна, исключена из текущего scope или не поддерживается.

### 1.2. Что не является целью

- Не переписывать все 227 страниц v3.2 механически.
- Не переносить в новую редакцию все повторяющиеся таблицы и исторические матрицы только ради сохранения объёма.
- Не превращать архитектурную спецификацию в список задач на несколько лет.
- Не создавать отдельную обязательную **React Studio UI/UX Design Specification**.
- Не объявлять все функции, описанные в архитектуре, обязательными для первого релиза.
- Не придумывать технические решения там, где требуется прототип, эксперимент или ADR.
- Не считать упоминание технологии подтверждением её совместимости или готовности.

---

## 2. Целевая система документации

### 2.1. Документ № 1: Product & Architecture Specification

**Полное название:** `React Studio 4.0 — Product & Architecture Specification`  
**Краткое имя:** `product_architecture_specification.md`

**Назначение:** зафиксировать продуктовую концепцию, архитектурные инварианты, системные границы, ответственность подсистем и принципы расширения продукта. Документ должен быть устойчивым к изменениям конкретного релиза и не описывать каждую задачу реализации.

Документ отвечает на вопросы:

- Что такое React Studio и для кого создаётся?
- Какие продуктовые задачи решает IDE?
- Какие решения являются архитектурными инвариантами?
- Какие подсистемы существуют и за что отвечают?
- Как они взаимодействуют и где проходят границы?
- Как обеспечиваются безопасность, сохранность исходников, совместимость и расширяемость?
- Какие направления предусмотрены архитектурой, но не входят автоматически в React Studio 1.0.0?

#### Итоговая структура документа № 1

**Паспорт и управление документом**

- Назначение, статус и нормативная сила.
- Версия документации 4.0 и связь с версией приложения 1.0.0.
- Термины MUST / MUST NOT / SHOULD / SHOULD NOT / MAY.
- Иерархия требований и правила разрешения противоречий.
- Источники, ограничения и порядок изменения документа.

**Часть I. Product Definition & Vision**

1. Назначение React Studio.
2. Продуктовое позиционирование и целевая аудитория.
3. Основные пользовательские задачи и роли.
4. Продуктовые принципы.
5. Границы продукта: что входит и что не входит в его назначение.
6. Отличие React Studio от обычного VS Code, no-code-конструкторов и визуальных редакторов.

**Часть II. Product Model & Capability Model**

7. Универсальная модель проектов.
8. Project Type, Framework, Rendering Model, Build, Runtime, Platform и Package Manager как независимые измерения.
9. Project Recipe и правила совместимости.
10. Capability Model и уровни поддержки.
11. Code-only fallback и ограничения визуального редактирования.
12. Совместимость, certification и статусы поддержки.

**Часть III. Platform Foundation & Code-OSS**

13. Code-OSS как фундамент IDE.
14. Собственная сборка, брендирование и продуктовая идентичность.
15. Workbench и границы кастомизации.
16. Public Extension API, Custom Editors и контролируемый fork.
17. Upstream policy и сопровождение fork.
18. Правовые, лицензионные и marketplace-ограничения.

**Часть IV. System Architecture**

19. Общая архитектурная модель.
20. Modular Monolith и внутренние слои.
21. Domain, Application, Infrastructure и Presentation boundaries.
22. Dependency rules и правила владения данными.
23. Repository/package boundaries.
24. Event, command и service interaction model.
25. Error handling, cancellation и observability.

**Часть V. Workspace & Project Platform**

26. Workspace и Project lifecycle.
27. Project Detector и read-only discovery.
28. Project Descriptor, Project Profile и Recipe.
29. Template System.
30. Multi-root и Monorepo.
31. Filesystem model, watchers, symlinks и external changes.
32. Project metadata и `.reactstudio`.

**Часть VI. Resource, Editor & Document Architecture**

33. Resource identity.
34. Canonical Document Session.
35. Editor Provider и Multi-Editor.
36. Custom Document Model.
37. Dirty state, revision, undo, save и recovery.
38. External file conflicts.
39. Source navigation и fragment model.

**Часть VII. Visual React Architecture**

40. React Component Model.
41. Component Definition и Component Instance.
42. Component Tree, DOM Tree и Native Tree.
43. Canvas и Preview architecture.
44. Runtime Instrumentation.
45. Inspector и Component Metadata.
46. CSS, styling systems, tokens и responsive model.
47. State, events и data binding.
48. Component Diagram и dependency graph.
49. Visual editing boundaries и Code-only fallback.

**Часть VIII. Source Intelligence & Safe Editing**

50. AST indexing и parser/tooling integration.
51. Source Mapping model.
52. Runtime identity и provenance.
53. Confidence model: Confirmed / Probable / Heuristic / Unknown.
54. Safe Edit Plan и patch model.
55. Revision checking и compare-and-swap.
56. Preservation of unsupported/unknown source constructs.
57. Undo, transaction, rollback и recovery.
58. Source Mapping limitations and certification boundaries.

**Часть IX. Build, Runtime & Toolchain Architecture**

59. External toolchain principle.
60. Build Adapter и Build Orchestrator.
61. Dev Server и Runtime Adapters.
62. Package Manager Adapters.
63. Process Supervisor.
64. Process tree, cancellation, environment и output handling.
65. Diagnostics normalization.
66. Build artifacts и execution reports.

**Часть X. Modules, Adapters & Extensions**

67. Module model и lifecycle.
68. Built-in modules, installable packs и extensions.
69. Adapter Registry.
70. Capability Engine.
71. Extension Host и RSXS.
72. Contribution points и provider model.
73. Dependency resolution, compatibility и rollback.
74. Extension governance и supply-chain security.

**Часть XI. Security, Trust & Privacy**

75. Security principles and threat boundaries.
76. Workspace Trust.
77. Permission Broker.
78. Process isolation и ограничения Extension Host.
79. Secrets и credential storage.
80. Untrusted imports, archives, SVG и templates.
81. Network access и external resources.
82. Telemetry, privacy, logs и support bundles.
83. AI permission boundaries и prompt-injection protection.

**Часть XII. AI Platform Architecture**

84. AI modes и provider model.
85. Context Engine.
86. Tool Registry и Agent Tool Broker.
87. Plan / Agent execution model.
88. Patch sets, review и rollback.
89. Visual AI и project-aware operations.
90. Budget, history, exclusions и audit trail.
91. AI security boundaries.

**Часть XIII. Desktop, Native & Remote Platform Architecture**

92. Windows, macOS и Linux desktop model.
93. Electron process model.
94. Multi-window и workspace sessions.
95. Mobile Hybrid / Native model.
96. DOM и Native separation.
97. Android/iOS toolchain constraints.
98. Remote Development: local shell, remote agent, transport и trust.
99. Browser DevTools and runtime inspection.

**Часть XIV. Additional Product Subsystems**

100. Migration Engine.
101. Deployment & Publishing.
102. Visual Regression.
103. Runtime & Performance Profiler.
104. Asset Manager and Visual Production.
105. Forms, Charts, Animation, Content Studio и SEO.
106. Backup, Snapshot и Recovery.
107. Future expansion directions.

**Часть XV. Engineering, Compatibility & Lifecycle Principles**

108. Engineering standards.
109. Testing strategy.
110. Performance and reliability principles.
111. Accessibility principles.
112. CI/CD, release channels и support lifecycle.
113. Compatibility certification.
114. Architecture governance и ADR policy.

**Приложения документа № 1**

- Glossary.
- Architecture diagrams.
- System context and container diagrams.
- Responsibility matrix.
- Product capability map.
- Architecture Decision Records index.
- Source and reference registry links.
- Traceability map from v3.2 to 4.0.

---

### 2.2. Документ № 2: Release Implementation & UI/UX Specification

**Полное название:** `React Studio 4.0 — Release Implementation & UI/UX Specification`  
**Краткое имя:** `release_implementation_uiux_specification.md`

**Назначение:** главный рабочий документ команды, создающей React Studio 1.0.0. Он переводит архитектурные ограничения документа № 1 в конкретные требования реализации, определяет релизный scope, техническую последовательность, UI/UX, экраны, компоненты, поведение и пользовательские workflows.

Это не ещё одна архитектурная конституция. Здесь описываются конкретные решения, необходимые для реализации утверждённой версии продукта. Любое архитектурное отклонение оформляется ADR и не может молча вводиться в этот документ.

**Полная UI/UX Design Specification является встроенной частью документа № 2. Отдельный нормативный companion-документ не создаётся.**

Документ отвечает на вопросы:

- Что именно войдёт в React Studio 1.0.0?
- Какие задачи и подсистемы реализуются в каждой фазе?
- Какие пакеты, сервисы, интерфейсы и процессы должны быть созданы?
- Как работают конкретные функции?
- Как устроены все экраны и панели релиза?
- Как выглядят компоненты, состояния и переходы?
- Как система сообщает об ошибках и предотвращает потерю данных?
- Как разработчик, дизайнер и QA проверяют результат?

#### Итоговая структура документа № 2

**Паспорт, release baseline & scope control**

- Назначение и связь с Product & Architecture Specification.
- Целевая версия приложения: React Studio 1.0.0.
- Поддерживаемые ОС и платформы первого релиза.
- Release channels: Internal / Preview / Stable.
- Scope freeze и правила изменения требований.
- In Scope / Out of Scope / Deferred / Experimental.
- Зависимости, ограничения и допущения.

**Часть I. Release 1.0 Product Scope**

1. Цели и результаты React Studio 1.0.0.
2. Пользовательские сценарии первого релиза.
3. Матрица функций и capability.
4. Функции, обязательные для Stable 1.0.0.
5. Функции, предусмотренные архитектурой, но отложенные.
6. Явные исключения первого релиза.
7. Release dependencies и блокирующие риски.

**Часть II. Implementation Governance & Technical Plan**

8. Порядок реализации.
9. Release phases и milestones.
10. Definition of Ready.
11. Definition of Done.
12. Требования к ADR.
13. Правила работы разработчиков и LLM.
14. Code review, branching и change control.
15. Build/release environment и reproducibility.

**Часть III. Repository & Package Implementation**

16. Структура repository.
17. Назначение пакетов и ownership.
18. Dependency boundaries.
19. Naming conventions.
20. Configuration and environment management.
21. Logging, diagnostics и observability.
22. Error model и cancellation.
23. Storage, migrations и recovery.

**Часть IV. R0 — Code-OSS Foundation**

24. Собственная сборка Code-OSS.
25. Branding и product identity.
26. Upstream revision и patch registry.
27. Reproducible build.
28. Extension Host baseline.
29. Workspace Trust baseline.
30. Permission Broker baseline.
31. Process Supervisor baseline.
32. CI, SBOM, licenses и security gates.
33. R0 acceptance scenarios.

**Часть V. R1 — Professional Code Workspace**

34. Application startup и session restore.
35. Workbench composition.
36. Project opening и safe discovery.
37. Explorer, Search и navigation.
38. Source Editor и editor groups.
39. Terminal, tasks и process sessions.
40. Git/SCM и diff.
41. Diagnostics, Problems и Output.
42. Settings и keybindings.
43. Recovery и unsaved document handling.
44. R1 acceptance scenarios.

**Часть VI. R2 — Universal Project Platform (P0 recipe)**

45. Project Wizard.
46. React + TypeScript + Vite/Rolldown recipe.
47. Project Detector.
48. Package manager detection and conflict handling.
49. Template creation.
50. Project-local toolchain resolution.
51. Dev server, run, build и preview.
52. Process cancellation and process-tree cleanup.
53. Diagnostics and build report.
54. R2 acceptance scenarios.

**Часть VII. R3 — Initial Visual React Workspace**

55. Runtime Preview and instrumentation.
56. Component selection.
57. Initial supported React/JSX subset.
58. Source Mapping proof-of-concept and production path.
59. Confirmed mapping requirements.
60. Initial Inspector capabilities.
61. Supported prop/className editing.
62. Minimal diff, validation, undo и stale revision rejection.
63. Code-only fallback.
64. Unsupported constructs preservation.
65. R3 acceptance scenarios.

**Часть VIII. Implementation Specifications for Cross-Cutting Services**

66. Document Session.
67. Resource Editor Registry.
68. Module lifecycle baseline.
69. Adapter lifecycle baseline.
70. Capability evaluation.
71. Permission requests and decisions.
72. Process execution contracts.
73. Recovery and transaction flow.
74. External change conflict handling.
75. Compatibility and release manifest.

**Часть IX. Integrated UI/UX Specification — Foundations**

76. UI/UX governance and normative authority.
77. Product identity and visual direction.
78. UX principles and user profiles.
79. Information architecture.
80. Navigation model.
81. Workbench areas and layout profiles.
82. Main shell composition.
83. Design System architecture.
84. Design token taxonomy and semantic naming.
85. Theme system and Theme Bridge.
86. Typography and code typography.
87. Iconography and visual language.
88. Density, spacing, sizing and elevation.
89. Motion and interaction principles.
90. Accessibility baseline.

**Часть X. UI Component Library & Interaction Patterns**

91. Component inventory.
92. Component anatomy and API rules.
93. Variants, sizes and visual states.
94. Buttons, inputs, selectors and toggles.
95. Menus, context menus, dialogs and popovers.
96. Trees, lists, tables and data grids.
97. Tabs, toolbars, splitters and docking affordances.
98. Inspector fields and property controls.
99. Notifications, progress and status indicators.
100. Diff/review components.
101. Empty states, skeletons and placeholders.
102. Error, warning, success and disabled patterns.
103. Keyboard, focus and screen-reader behavior.
104. Component documentation and usage examples.

**Часть XI. UI/UX Screen Specifications**

Каждая экранная область получает собственную спецификацию. Для экранов будущих функций допускается архитектурная запись со статусом Planned, но она не становится обязательным дизайном или scope версии 1.0.0.

105. Welcome / Start Screen.
106. Open Project flow.
107. Project Wizard.
108. Main Application Shell.
109. Explorer and Project Views.
110. Search and Quick Open.
111. Source Editor.
112. Editor Groups, Tabs and Multi-Editor.
113. Terminal and Task Sessions.
114. Git / Source Control / Diff.
115. Problems, Output and Diagnostics.
116. Run, Build and Preview.
117. Canvas.
118. Component Tree and DOM Tree.
119. Inspector.
120. CSS and Responsive Workspace.
121. Settings and Preferences.
122. Workspace Trust and Permission Dialogs.
123. Notifications, Confirmations and Recovery.
124. About, Updates and Help surfaces.
125. Future surfaces register: AI, Extensions, Remote, Migration, Deployment, Profiler, Assets and other modules.

**Часть XII. Screen Specification Template**

Для каждого экрана или крупной панели обязательно определить:

- Screen ID and title.
- Purpose and user tasks.
- Entry points and navigation.
- Preconditions and permissions.
- Layout regions and hierarchy.
- Component breakdown.
- Content and data model.
- Controls and available actions.
- Interaction rules and transitions.
- Initial, loading, empty, working, success, warning, error, disabled, read-only, conflict and recovery states — по применимости.
- Validation and error messages.
- Keyboard behavior and focus order.
- Accessibility semantics and announcements.
- Responsive and platform-specific behavior.
- Security and destructive-action safeguards.
- Visual artifacts / wireframe / mockup references.
- Related requirements, Feature IDs, Capability IDs and Acceptance IDs.
- Test scenarios and known limitations.

**Часть XIII. UX Workflows & Interaction Contracts**

126. Create a project.
127. Open an existing project safely.
128. Discover project technologies.
129. Run and stop a project.
130. Build and inspect diagnostics.
131. Switch between Code and Visual views.
132. Select a supported component.
133. Change a supported prop/className safely.
134. Review and apply a patch.
135. Undo or recover a change.
136. Handle stale mapping and external file conflicts.
137. Disable a feature module without damaging the project.
138. Handle permissions and untrusted workspace actions.
139. Recover after a crash or interrupted process.

Для каждого workflow фиксируются actor, trigger, preconditions, normal path, alternate paths, failure paths, system response, state transitions, persistence effects, permissions, telemetry/privacy constraints и acceptance criteria.

**Часть XIV. Responsive, Platform & Accessibility Specifications**

140. Window resizing and minimum usable layouts.
141. High-DPI and display scaling.
142. Windows/macOS/Linux conventions.
143. Multi-monitor and window restoration.
144. Keyboard-first interaction.
145. Screen-reader behavior.
146. Contrast, themes and focus.
147. Zoom, text scaling and reduced motion.
148. Touch/pen where applicable.
149. Accessibility review and acceptance.

**Часть XV. UI/UX Validation & Design Handoff**

150. Visual QA requirements.
151. Interaction QA requirements.
152. Accessibility QA requirements.
153. Usability QA requirements.
154. Visual regression and screenshot baselines.
155. Cross-platform and viewport test matrix.
156. Figma / design-tool artifact policy.
157. Design-to-development handoff.
158. Design change control.
159. UI/UX Definition of Done.

**Часть XVI. User Documentation & In-Application Help**

160. Documentation scope for React Studio 1.0.0.
161. User Guide and Getting Started.
162. Keyboard shortcuts and command reference.
163. Troubleshooting and recovery help.
164. In-Application Help Center.
165. Contextual help mapping.
166. EN/RU localization requirements.
167. Documentation versioning and release synchronization.

**Приложения документа № 2**

- Release 1.0 feature matrix.
- R0–R3 milestone plan.
- Repository/package map.
- Screen inventory and screen IDs.
- Workflow inventory and workflow IDs.
- Component inventory.
- State matrix.
- UI/UX traceability matrix.
- Release-specific risk register.
- Deferred feature register.

---

### 2.3. Документ № 3: Engineering Contracts & QA Registry

**Полное название:** `React Studio 4.0 — Engineering Contracts & QA Registry`  
**Краткое имя:** `engineering_contracts_qa_registry.md`

**Назначение:** обеспечить однозначные, уникальные, тестируемые и машиночитаемые требования. Этот документ является нормативным реестром, а не свободным пересказом первых двух документов.

Там, где возможно, реестр должен иметь машинно-читаемое представление (JSON Schema, YAML, JSON, TypeScript types и test fixtures). Markdown служит объяснительным и навигационным представлением, но не должен становиться второй несовпадающей копией машинных контрактов.

#### Итоговая структура документа № 3

**Паспорт и правила ведения реестра**

- Цель и нормативная сила.
- Registry ownership.
- Источник истины и формат хранения.
- Идентификаторы и правила уникальности.
- Версионирование и миграция реестра.
- Правила устаревания и удаления записей.

**Часть I. Unified Requirements Registry**

1. Requirement ID policy.
2. Requirement types and categories.
3. Normative language mapping.
4. Requirement status model.
5. Product/release applicability.
6. Owners and dependencies.
7. Traceability to source document sections.
8. Change history.

**Часть II. Feature & Capability Registry**

9. Feature IDs.
10. Capability IDs.
11. Capability status and confidence.
12. Platform/version applicability.
13. Dependencies and conflicts.
14. Release mapping.
15. Deferred and unsupported capabilities.

**Часть III. Versioned Technical Contracts**

16. Module Contract.
17. Module Lifecycle Contract.
18. Adapter Contract.
19. Capability Contract.
20. Project Descriptor / Project Profile.
21. Project Recipe Schema.
22. Project Detection Evidence.
23. Resource Identity.
24. Document Session.
25. Editor Provider.
26. Custom Document Provider.
27. Source Mapping.
28. Safe Edit Plan / Patch.
29. Build Task / Build Plan.
30. Process Execution / Process Result.
31. Diagnostics.
32. Test Adapter.
33. Debug Configuration / Adapter.
34. Permission Request / Decision.
35. AI Tool Contract.
36. UI Contribution / RSXS.
37. Settings / Profile Schema.
38. Recovery / Backup Manifest.
39. Release Manifest.

Для каждого контракта обязательно указываются schema/API version, owner, inputs, outputs, validation, error semantics, cancellation, timeout, permissions, lifecycle, serialization, compatibility rules, migration policy и contract tests.

**Часть IV. Acceptance Criteria Registry**

40. Acceptance ID policy.
41. Product-level acceptance criteria.
42. R0 acceptance criteria.
43. R1 acceptance criteria.
44. R2 acceptance criteria.
45. R3 acceptance criteria.
46. Cross-cutting acceptance criteria.
47. UI/UX acceptance criteria.
48. Security acceptance criteria.
49. Accessibility acceptance criteria.
50. Performance acceptance criteria.
51. Recovery and reliability acceptance criteria.
52. Release gate mapping.

**Часть V. Test & Fixture Registry**

53. Unit test registry.
54. Contract test registry.
55. Integration test registry.
56. End-to-end test registry.
57. Security test registry.
58. UI interaction test registry.
59. Visual regression fixtures.
60. Source Mapping fixture matrix.
61. Compatibility fixture registry.
62. Crash/recovery fixtures.
63. Cross-platform test matrix.
64. Test evidence format.

**Часть VI. Compatibility & Release Registry**

65. Supported OS/platform matrix.
66. Code-OSS/Electron/Node matrix.
67. React/TypeScript/Vite matrix.
68. Package manager matrix.
69. Adapter compatibility matrix.
70. Browser/runtime matrix.
71. Extension API compatibility.
72. Known limitations and unsupported combinations.
73. Release manifest schema.
74. Release channels and gates.
75. Rollback and support status.

**Часть VII. Non-Functional & Quality Baselines**

76. Reference hardware.
77. Startup and workspace performance.
78. Editor responsiveness.
79. Indexing performance.
80. Canvas interaction latency.
81. Memory and process overhead.
82. Cancellation responsiveness.
83. Build/test orchestration overhead.
84. Recovery duration.
85. Reliability and crash-free criteria.
86. Accessibility baseline.
87. Visual regression baseline.
88. Security baseline and supply-chain requirements.
89. Privacy and telemetry requirements.

**Часть VIII. ADR & External Reference Registry**

90. ADR Registry.
91. ADR lifecycle and decision status.
92. External Reference Registry.
93. Official-source verification date.
94. License and distribution references.
95. Technical source freshness rules.

**Приложения документа № 3**

- Machine-readable schemas index.
- Requirement-to-acceptance traceability matrix.
- Acceptance-to-test evidence matrix.
- Legacy ID migration map from v3.2.
- Duplicate/unused ID audit report.
- Release 1.0 gate checklist.
- Registry validation rules.

---

## 3. Обязательное решение по UI/UX: отдельная спецификация не создаётся

В v3.2 главы 92–105 уже устанавливают UI/UX как нормативную часть Master TS, но §104, §113.5 и Приложение S.8 одновременно предусматривают отдельную companion UI/UX Design Specification. Это создаёт дополнительный документ и повторное распределение требований.

В редакции 4.0 это противоречие должно быть устранено.

### 3.1. Новое нормативное положение

> React Studio MUST maintain one integrated Release Implementation & UI/UX Specification for each committed product release. Detailed UI/UX design requirements, screen specifications, layouts, wireframes, visual mockups, component specifications, interaction contracts, state matrices, accessibility requirements and design handoff artifacts MUST be governed by this integrated specification. A separate companion UI/UX Design Specification MUST NOT be required or maintained as an independent normative document.
>
> The Product & Architecture Specification defines product and architectural constraints. The Release Implementation & UI/UX Specification defines release-specific implementation details and complete user-interface behavior. The Engineering Contracts & QA Registry defines uniquely identified, testable requirements, technical contracts and acceptance evidence.
>
> Screen-level design detail MUST be developed according to the approved release scope. Planned features outside the committed release MUST NOT create mandatory implementation obligations for that release.

### 3.2. Что изменить в материале v3.2

- **§104** переименовать в `Integrated UI/UX Design & Screen Specification` и переписать как раздел правил ведения встроенной UI/UX-части документа № 2.
- Удалить из §104 формулировки о необходимости отдельного companion-документа.
- Сохранить полезную структуру из 30 направлений §104.2, но распределить её по частям IX–XV документа № 2.
- В §104.3 закрепить, что требования, визуальные спецификации и handoff входят в единый Release Implementation & UI/UX Specification.
- **§113.5** переписать: отдельный companion-документ больше не требуется; нормативной точкой является интегрированная спецификация реализации и UI/UX.
- **Приложение S.7/S.8**, U и V обновить так, чтобы они не ссылались на отдельный companion как на будущий обязательный артефакт.
- **§§92–103 и 105** сохранить по существу, но устранить дублирование: архитектурные принципы UI остаются в документе № 1, подробная реализация и экранные требования переходят в документ № 2, а тестируемые критерии — в документ № 3.
- Ссылки на Figma и другие дизайн-инструменты оставить как ссылки на визуальные артефакты. Они дополняют нормативный текст, но не заменяют его.

### 3.3. Правило полноты UI/UX

Каждый экран, который входит в scope React Studio 1.0.0, должен иметь экранную спецификацию по шаблону из Части XII документа № 2. Для будущих функций достаточно записи в Future Surface Register и архитектурного описания до момента включения функции в утверждённый release scope.

---

## 4. Исправления и решения, обязательные при переходе с v3.2 на 4.0

Новая редакция не должна просто переносить найденные ошибки. Перед консолидацией необходимо провести отдельный reconciliation pass.

### 4.1. Реестры идентификаторов

**Проблема v3.2:** используются разные пространства Acceptance ID: `AC-*`, `AC-068-*`, `ACV3-*`, `AC-31-*`, `AC-32-*`, а отдельные разделы ссылаются на legacy `AC-001..AC-068`.

**Действие:** создать один глобальный Acceptance ID Registry в документе № 3. Ввести правило: один ID — одно определение; повторное упоминание только как ссылка. Все старые ID занести в таблицу миграции: legacy ID → новый ID → статус (retained / merged / deprecated / historical). Не удалять исторический след, но не использовать legacy ID как новые нормативные идентификаторы.

### 4.2. Реестр внешних источников

**Проблема v3.2:** в §66.5 и Приложении R одинаковые номера `R1`, `R11`, `R12` относятся к разным источникам.

**Действие:** заменить локальные короткие номера единым глобальным namespace, например `REF-CODEOSS-FAQ`, `REF-REACT-NATIVE`, `REF-CAPACITOR`. Для каждой записи зафиксировать название, официальный URL, область обоснования, дату последней проверки, версию/редакцию источника и документы, которые на неё ссылаются. Все внешние источники повторно проверить перед публикацией 4.0. Не использовать источники из домена `.ru` и русскоязычные источники.

### 4.3. Приоритеты платформ

**Проблема v3.2:** React Native Windows/macOS имеет разные приоритеты в §3.3, §74.5, §77.3 и Приложении P.2.

**Действие:** определить одно нормативное место, где живёт Platform & Framework Priority Matrix. Остальные разделы должны ссылаться на него. Перед фиксацией проверить статус и реалистичность каждого target; не копировать значения в несколько независимых таблиц.

### 4.4. Release gates и дорожные карты

**Проблема v3.2:** §82.5 требует визуальные функции для выпуска React Studio, тогда как R0–R2 идут до R3, где эти функции реализуются. В документе также повторяются дорожные карты R0–R9 и существуют независимые P0–P5, A0–A9 и D0–D5.

**Действие:** разделить:

- Product Priority — относительный приоритет направления;
- Architecture Phase — архитектурная/техническая последовательность;
- Release Scope — обязательства конкретной версии приложения;
- Release Channel — Internal / Preview / Stable;
- Documentation Phase — готовность документации.

Они не должны подменять друг друга. Установить разные release gates для внутренних сборок, Preview и Stable. Не требовать от Code Workspace прохождения acceptance criteria будущего Canvas, если визуальные функции не включены в данный канал/релиз. Определить один главный roadmap registry; повторяющиеся таблицы заменить ссылками.

### 4.5. Source Mapping

**Проблема v3.2:** Source Mapping содержит модель результата и confidence, но не задаёт достаточно конкретно способ получения и поддержания runtime identity в сложных React-сценариях.

**Действие:** создать отдельный технический раздел в документе № 1 и подробную реализационную спецификацию в документе № 2. Обязательно определить или явно оставить открытыми через ADR:

- runtime identity acquisition;
- instrumentation strategy;
- связь runtime node, React component instance и AST node;
- устойчивость идентичности при HMR;
- несколько экземпляров компонента и `.map()`;
- conditional rendering;
- fragments, portals, `cloneElement`, lazy boundaries;
- server/client boundaries и RSC ограничения;
- CSS Modules и CSS-in-JS provenance;
- stale mapping и invalidation;
- безопасный fallback в Read-only / Code-only.

До расширения визуального scope провести ранний technical proof-of-concept. Прототип не должен доказывать поддержку всего React: он должен проверить конкретный минимальный набор конструкций и выявить ограничения.

### 4.6. Versioned contracts

**Проблема v3.2:** часть контрактов обозначена как conceptual, тогда как Приложение H требует versioned contracts с validation, error semantics, timeout, cancellation, permissions, compatibility и migration.

**Действие:** для контрактов, необходимых релизу 1.0.0, создать фактические typed schemas/API, JSON Schema или эквивалент, правила ошибок, lifecycle, test fixtures и contract tests. Контракты будущих подсистем могут иметь архитектурную запись, но не должны считаться готовыми к реализации без полного определения.

### 4.7. Performance и NFR

**Проблема v3.2:** числовые performance targets отложены до R0, а release gates ссылаются на базовые показатели.

**Действие:** в R0 определить Reference Hardware, OS matrix, project fixtures, baseline measurements, целевые значения и допустимые регрессии. Performance acceptance должен содержать числовые и воспроизводимые критерии там, где их можно измерить. Для показателей, которые ещё нельзя обоснованно зафиксировать, определить метод измерения и дату пересмотра, не объявляя их пройденными.

### 4.8. Code-OSS fork operations

**Проблема v3.2:** upstream policy описана, но недостаточно переведена в организационный и ресурсный план.

**Действие:** определить patch owners, review roles, upstream monitoring cadence, security hotfix process, допустимое отставание, тестовую матрицу, rollback и оценку инженерной нагрузки. Сохранить принцип минимальных патчей, но не считать сам по себе этот принцип планом сопровождения.

### 4.9. Статусы и терминология

**Проблема v3.2:** разные статусы Compatibility, Capability, Runtime, Editability, Mapping Confidence и Release readiness не сведены в единую понятную модель.

**Действие:** сохранить разные семантические измерения, но определить их в Glossary/Registry отдельно. Не объединять, например, `Confirmed` и `Stable`: первое описывает уверенность mapping, второе — зрелость/готовность функции. Для каждого status family установить допустимые значения, переходы и отображение пользователю.

### 4.10. Язык и редакционные правила

**Действие:** установить основной язык нормативного текста и правила использования английских названий API, технологий и стандартных терминов. Рекомендуемая модель: русский язык для объяснений и требований, английские идентификаторы, названия API и официальные термины сохраняются без самовольного перевода. Если выпускаются EN/RU редакции, они должны иметь общий ID требований и одинаковый нормативный смысл. Определить официальный перевод MUST / MUST NOT / SHOULD / SHOULD NOT / MAY.

---

## 5. Предварительный scope React Studio 1.0.0

Точный scope должен быть зафиксирован в документе № 2 до написания подробных implementation requirements. На основании v3.2 и проведённого аудита предлагается использовать следующий **кандидатный вертикальный срез**, подлежащий формальному scope freeze.

| Фаза | Предполагаемая поставка | Основной результат |
|---|---|---|
| R0 | Code-OSS Foundation | Собственная воспроизводимая сборка, брендирование, upstream policy, базовые trust/security и process contracts |
| R1 | Professional Code Workspace | Практически пригодная кодовая IDE для существующих проектов, не зависящая от Visual modules |
| R2 | P0 Project Platform | Безопасное обнаружение, создание, запуск, preview и build React + TypeScript + Vite/Rolldown проекта |
| R3 | Initial Visual React Workspace | Ограниченный подтверждённый путь визуального изменения props/className с diff, validation, undo и stale revision rejection |

### 5.1. Условия scope freeze

Перед фиксацией React Studio 1.0.0 необходимо определить:

- поддерживаемые ОС и архитектуры;
- конкретную версию/диапазон Code-OSS, Electron и Node.js;
- точную P0 recipe и разрешённые package managers;
- минимальный набор возможностей Code Workspace;
- какие тесты, Git и debugging входят в Stable 1.0.0;
- минимальный набор JSX-конструкций для Confirmed visual editing;
- что точно не входит в 1.0.0;
- какие внешние adapters сертифицируются;
- release gates для Stable 1.0.0.

### 5.2. Кандидаты на отложенный scope

По умолчанию не считать обязательными для первого Stable релиза, пока отдельное решение не включит их в scope:

- полный Form Builder и Chart Builder;
- полноценные CMS/Content Studio;
- HTML/Website Importer;
- продвинутые Animation Editor и Visual Production suites;
- универсальное визуальное редактирование произвольного React;
- все framework adapters и все CSS systems;
- Next.js/RSC full visual authoring;
- Expo / React Native и native visual editor;
- Remote Development beyond approved initial subset;
- Project Migration Engine;
- Deployment & Publishing Platform;
- полный Extension Marketplace/Governance ecosystem;
- Runtime Profiler;
- collaboration/cloud/enterprise features.

Архитектурные точки расширения могут быть предусмотрены заранее, но это не делает перечисленные функции частью обязательной поставки.

---

## 6. Как будет выполняться создание документации

Работа должна выполняться поэтапно. Нельзя начинать с механического переписывания глав или генерации сотен страниц до завершения инвентаризации и принятия правил консолидации.

### Этап 0. Source inventory и фиксация исходной базы

**Работы:**

1. Зафиксировать Master TS v3.2 как исходную базу.
2. Извлечь и классифицировать все главы, таблицы, приложения, ADR, Acceptance ID, внешние references и roadmap entries.
3. Выделить исторические фрагменты и повторные копии v2.0.
4. Сформировать карту `v3.2 section → target document/section`.
5. Для каждого положения определить, сохраняется ли оно как есть, уточняется, переносится, объединяется, заменяется или архивируется.

**Результат:** `v3_2_migration_matrix` и список исходных материалов с проверенными границами.

**Gate:** ни одно нормативное требование не потеряно без явного решения и traceability entry.

### Этап 1. Requirement model и document governance

**Работы:**

1. Утвердить три документа и их назначение.
2. Определить иерархию архитектурных, релизных, UI/UX и QA требований.
3. Утвердить requirement taxonomy и статусы.
4. Утвердить глобальную схему ID.
5. Утвердить правила ссылок и внешних источников.
6. Утвердить правила версионирования документации 4.0 и приложения 1.0.0.
7. Утвердить русский/английский редакционный стандарт.

**Результат:** governance baseline и пустые реестры/шаблоны.

**Gate:** нет конкурирующих идентификаторов, правил статусов и источников истины.

### Этап 2. Создание Product & Architecture Specification

**Работы:**

1. Пересобрать продуктовую модель и архитектурные принципы.
2. Перенести архитектурно значимые положения v3.2.
3. Развести Core, Modules, Adapters, Providers, Capabilities и Extensions.
4. Уточнить границы Code-OSS и собственного fork.
5. Уточнить Project Model, Document Session, Source Mapping и Safe Editing.
6. Перенести Security/Trust, AI, Toolchain, Recovery и Compatibility principles.
7. Свести повторяющиеся архитектурные описания.
8. Зафиксировать известные ограничения и открытые ADR.

**Результат:** завершённый документ № 1 с архитектурными диаграммами и traceability.

**Gate:** все архитектурные сущности имеют владельца, ответственность, границы и связи; не осталось неразрешённых противоречий.

### Этап 3. Scope Freeze и Release Implementation Specification

**Работы:**

1. Сформировать точный feature list для React Studio 1.0.0.
2. Разделить R0–R3 по входам, выходам и зависимостям.
3. Указать Out of Scope и Deferred для каждой фазы.
4. Для каждой подсистемы определить технические задачи реализации.
5. Описать repository/package ownership и взаимодействие компонентов.
6. Описать failure, cancellation, recovery и rollback paths.
7. Установить условия, при которых функция считается готовой к release.

**Результат:** первая версия документа № 2, содержащая реальный implementation contract.

**Gate:** команда может определить, что реализовать, что не реализовывать и по каким доказательствам принимать результат.

### Этап 4. Полная интеграция UI/UX

**Работы:**

1. Определить visual direction и UX principles.
2. Сформировать Information Architecture и Navigation Model.
3. Спроектировать Workbench layout и пользовательские рабочие пространства.
4. Определить Design Tokens, themes, typography, iconography, density и motion.
5. Сформировать Component Library и состояния всех базовых компонентов.
6. Создать Screen Inventory для всех поверхностей релиза 1.0.0.
7. Создать screen-by-screen specifications по единому шаблону.
8. Описать основные workflows и interaction contracts.
9. Составить State Matrix, Error Matrix и Permission UX Matrix.
10. Определить responsive/platform behavior.
11. Провести accessibility review.
12. Создать wireframes, mockups и интерактивные прототипы для экранов, входящих в scope.
13. Связать каждый дизайн-артефакт с Screen ID, Component ID и Acceptance ID.

**Результат:** встроенная в документ № 2 полная UI/UX-спецификация React Studio 1.0.0.

**Gate:** по каждому экрану релиза команда понимает layout, components, actions, states, validation, errors, navigation и accessibility. Отдельный companion UI/UX документ не нужен.

### Этап 5. Engineering Contracts & QA Registry

**Работы:**

1. Мигрировать старые Acceptance IDs в единый registry.
2. Создать единые Requirement, Feature, Capability, Screen, Workflow, Component, ADR, Test и Reference IDs.
3. Формализовать контракты, необходимые R0–R3.
4. Определить JSON Schemas / TypeScript types.
5. Создать error code registry.
6. Установить contract tests.
7. Создать fixture registry для project detection, build, Source Mapping, recovery и compatibility.
8. Установить performance baseline.
9. Создать security/accessibility/UI test matrices.
10. Сопоставить Acceptance IDs с автоматическими и ручными тестами.

**Результат:** документ № 3 и его машинно-читаемые registry artifacts.

**Gate:** каждое обязательное требование релиза имеет уникальный ID, проверяемое условие и доказательство приёмки.

### Этап 6. Cross-document reconciliation и аудит

**Работы:**

1. Проверить взаимную согласованность трёх документов.
2. Проверить все номера разделов, ID, внутренние ссылки и references.
3. Найти дублирующиеся требования и выбрать одно нормативное определение.
4. Проверить, что Planned не превращено в Required для релиза 1.0.0.
5. Проверить, что каждое требование, UI-экран и Acceptance ID связаны.
6. Проверить Source Mapping assumptions и открытые ADR.
7. Проверить release gates для Internal/Preview/Stable.
8. Проверить, что документационная версия 4.0 нигде не названа версией приложения.
9. Провести редакционную, техническую и QA-проверку.

**Результат:** audit report, список закрытых дефектов и финальные документы.

**Gate:** ноль известных критических противоречий; ноль дублирующихся активных ID; нет обязательных функций без release scope; нет release gate без проверяемого критерия.

### Этап 7. Публикация и управление изменениями

**Работы:**

1. Опубликовать исходные Markdown-файлы.
2. При необходимости собрать PDF-редакции из единого источника.
3. Опубликовать документационный индекс и навигацию.
4. Сохранить release manifest, ID registries, schemas и traceability matrix.
5. Объявить v3.2 исторической исходной редакцией, заменённой v4.0 после утверждения.
6. Установить процесс RFC/Change Request/ADR.
7. Установить правила выпуска исправлений документации.

**Результат:** утверждённый комплект React Studio Documentation 4.0.

---

## 7. Единые правила содержания и качества

### 7.1. Каждое требование должно содержать

- уникальный ID;
- краткое название;
- нормативную формулировку;
- rationale / ожидаемый результат;
- область применимости;
- release/phase applicability;
- dependencies и ограничения;
- owner;
- acceptance method;
- связанные тесты и evidence;
- source/traceability.

### 7.2. Статусы требований и функций

Минимальный общий набор:

- `Proposed` — предложение, ещё не утверждено;
- `Approved` — утверждено как требование;
- `Required for 1.0.0` — обязательно для Stable 1.0.0;
- `Planned` — предусмотрено на будущий релиз;
- `Experimental` — экспериментальная возможность;
- `Preview` — доступно в Preview channel;
- `Stable` — выпущено и сертифицировано;
- `Deprecated` — выводится из эксплуатации;
- `Unsupported` — явно не поддерживается;
- `Not Tested` — не имеет достаточного test evidence.

Этот статус не заменяет отдельные модели Compatibility, Mapping Confidence, Runtime State и Editability. Для них должны быть собственные ограниченные словари.

### 7.3. Нормативные слова

`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY` употребляются строго по утверждённому словарю. В одном требовании нельзя одновременно использовать MUST и SHOULD для одного и того же поведения без явного разграничения условий.

### 7.4. Запрет неопределённых требований

Формулировки вроде «быстрый», «удобный», «полный», «без проблем», «поддерживает React», «работает с любыми проектами» не считаются достаточными требованиями без условий, измерений или ограничений.

Для любой заявленной поддержки указываются версия/диапазон, среда, capability, ограничения и тестовые доказательства.

### 7.5. Один нормативный источник на одно требование

Повторные упоминания допустимы как ссылки, но не как альтернативные определения. Таблицы roadmaps, priorities, screen inventories и Acceptance IDs должны иметь одно нормативное место.

---

## 8. Правила связности трёх документов

Три документа образуют одну систему, но не дублируют друг друга.

| Тип информации | Главный документ | Ссылка в остальных |
|---|---|---|
| Product vision and invariants | № 1 | Ссылка на раздел/ID |
| System boundaries and architecture | № 1 | Ссылка на architecture requirement |
| Release 1.0 scope | № 2 | Ссылка из Registry № 3 |
| Implementation detail | № 2 | Ссылка на contract/requirement ID |
| Screen and UX specification | № 2 | Ссылка из Registry № 3 |
| Design System and component specs | № 2 | Ссылка на Component ID и тесты |
| API/schema contract | № 3 | Ссылка из № 1 и № 2 |
| Acceptance criteria | № 3 | Ссылка из implementation section |
| Test fixture/evidence | № 3 | Ссылка из acceptance item |
| ADR | Registry № 3 (индекс и решения) | Прямые ссылки из затронутых разделов |
| External technical source | Registry № 3 | Ссылки в местах применения |

Если между документами обнаружено расхождение, его нельзя разрешать предположением, что один текст «наверное важнее». Расхождение регистрируется как documentation defect, затронутые требования блокируются до reconciliation, после чего изменения вносятся во все связанные места через Change Request. Архитектурное отклонение дополнительно требует ADR.

---

## 9. Требования к форматам и структуре файлов

Рекомендуемая структура репозитория документации:

```text
react-studio-documentation/
├── README.md
├── CHANGELOG.md
├── docs/
│   └── v4.0/
│       ├── 01-product-architecture/
│       │   ├── product_architecture_specification.md
│       │   ├── diagrams/
│       │   └── appendices/
│       ├── 02-release-implementation-uiux/
│       │   ├── release_implementation_uiux_specification.md
│       │   ├── screens/
│       │   ├── workflows/
│       │   ├── design-system/
│       │   ├── assets/
│       │   └── appendices/
│       └── 03-engineering-contracts-qa/
│           ├── engineering_contracts_qa_registry.md
│           ├── requirements/
│           ├── acceptance/
│           ├── schemas/
│           ├── fixtures/
│           ├── compatibility/
│           ├── performance/
│           ├── security/
│           ├── references/
│           └── traceability/
├── adr/
│   ├── README.md
│   └── ADR-*.md
├── registry/
│   ├── requirements.yaml
│   ├── features.yaml
│   ├── capabilities.yaml
│   ├── acceptance.yaml
│   ├── screens.yaml
│   ├── workflows.yaml
│   ├── components.yaml
│   ├── references.yaml
│   └── release-manifest.schema.json
├── schemas/
├── tooling/
└── pdf/
```

Это предлагаемая структура хранения документации, а не обязательная структура исходного кода приложения. Конкретные директории и файлы можно уточнить при проектировании docs-as-code pipeline.

### 9.1. Формат публикации

- Markdown — основной редактируемый источник нормативных текстов.
- YAML/JSON — машиночитаемые реестры и данные.
- JSON Schema / TypeScript — контракты, где применимо.
- SVG/Mermaid/PlantUML — диаграммы с исходниками.
- Figma — визуальные макеты и прототипы, связанные стабильными IDs.
- PDF — производная публикация для чтения и согласования, не отдельный редактируемый source of truth.

---

## 10. Критерии готовности документации React Studio 4.0

Документация считается готовой к утверждению только при выполнении всех условий:

### Product & Architecture Specification

- [ ] Сформулирована однозначная продуктовая модель.
- [ ] Архитектурные инварианты выделены и не смешаны с roadmap.
- [ ] У каждой подсистемы есть назначение, границы и ответственность.
- [ ] Границы Code-OSS, собственных модулей и внешних toolchains определены.
- [ ] Source Mapping и Safe Editing имеют архитектурную модель, ограничения и открытые ADR.
- [ ] Security/Trust/Recovery/Compatibility согласованы.
- [ ] Future capabilities отделены от scope релиза 1.0.0.

### Release Implementation & UI/UX Specification

- [ ] Scope React Studio 1.0.0 зафиксирован.
- [ ] У каждой фазы определены deliverables и dependencies.
- [ ] Есть технические implementation requirements для всех функций релиза.
- [ ] UI/UX включён в этот документ и не вынесен в отдельную обязательную companion specification.
- [ ] Все экраны релиза имеют screen specification.
- [ ] Все ключевые workflows описаны от preconditions до error/recovery paths.
- [ ] Для компонентов определены variants, states, keyboard behavior и accessibility semantics.
- [ ] Дизайн-артефакты имеют стабильные IDs и traceability.
- [ ] Planned features не создают требований к Stable 1.0.0.

### Engineering Contracts & QA Registry

- [ ] Каждый активный ID уникален.
- [ ] Все legacy IDs имеют однозначную миграционную запись.
- [ ] Внешние источники имеют уникальные идентификаторы.
- [ ] Контракты, необходимые для R0–R3, формализованы и тестируемы.
- [ ] Для каждого обязательного требования есть acceptance method.
- [ ] Для каждого Acceptance ID есть тест или описанная ручная процедура с evidence.
- [ ] Определены compatibility fixtures.
- [ ] Определён performance baseline.
- [ ] Release gates различаются для Internal, Preview и Stable.
- [ ] Реестры проходят автоматическую проверку схем, ссылок и уникальности.

### Общие критерии

- [ ] Нет известных конфликтующих нормативных положений.
- [ ] Нет дублирующихся активных определений.
- [ ] Нет требований без области применения и release status.
- [ ] Нет release gates без проверяемых критериев.
- [ ] Все существенные источники проверены по официальным первоисточникам.
- [ ] Документация последовательно называет приложение React Studio 1.0.0, а комплект — React Studio 4.0.
- [ ] Историческая v3.2 сохранена как исходный reference, но не конкурирует с утверждённой 4.0.

---

## 11. Принципы, которые необходимо сохранить из v3.2

При переработке нельзя потерять сильные стороны текущего документа. В частности, сохранить по существу следующие инварианты:

1. Обычные файлы проекта — основной Source of Truth; метаданные React Studio вспомогательные и восстанавливаемые.
2. Code-OSS — фундамент IDE; вторая параллельная IDE поверх Monaco не создаётся.
3. React Studio владеет продуктовой архитектурой и оркестрацией, но не переписывает внешние toolchains.
4. Project Type, Framework, Build, Runtime, Platform и Package Manager — независимые измерения.
5. Project Detector выполняет read-only discovery; scripts не запускаются автоматически.
6. Один ресурс использует одну canonical Document Session.
7. Visual fragments не становятся независимыми копиями исходного кода.
8. Safe Editing требует достоверного mapping, проверки revision, diff и возможности undo/recovery.
9. Неизвестные и неподдерживаемые конструкции исходников должны сохраняться.
10. DOM и Native — разные renderer/component models.
11. Build Orchestrator, Build Adapter и Process Supervisor имеют разные ответственности.
12. Внешние runtime, SDK, build tools и package managers остаются внешними.
13. Extension Host не объявляется OS sandbox.
14. AI не может самостоятельно повышать свои разрешения.
15. Установка, изменение зависимостей, миграция, deployment и другие внешние/разрушающие операции требуют явного permission workflow.
16. Совместимость подтверждается версиями, fixtures и тестами.
17. Recovery и rollback проектируются как часть системы, а не как позднее дополнение.
18. Наличие требования в документации не означает, что функция уже реализована.

---

## 12. Основные риски при создании новой редакции

| Риск | Последствие | Мера предотвращения |
|---|---|---|
| Механическое копирование v3.2 | Повторение противоречий и дублирования | Перенос через migration matrix и reconciliation |
| Чрезмерная детализация до scope freeze | Ненужная работа и feature sprawl | Сначала release scope, затем детальная спецификация |
| UI/UX снова вынесен в отдельный документ | Несогласованность и дублирование | Встроенная UI/UX-часть документа № 2 как нормативное правило |
| Разные ID в разных таблицах | Невозможность надёжной трассировки | Единый registry и автоматическая проверка уникальности |
| Конфликт roadmap и release gates | Блокировка релиза будущими функциями | Gates по release channel и scope |
| Непроверенные архитектурные обещания Source Mapping | Риск неработоспособности визуального ядра | Ранний PoC, fixtures и ограниченный Confirmed subset |
| Conceptual contracts используются как готовые API | Несогласованная реализация модулей | Versioned schemas и contract tests до реализации |
| Устаревшие внешние источники | Ошибочные технические и лицензионные решения | Единый official references registry с датой проверки |
| Дублирование требований между документами | Расхождение текстов | Один нормативный источник на каждое требование |
| Смешение версии документации и приложения | Неверная маркировка продукта | Везде явно указывать Documentation 4.0 / Product 1.0.0 |

---

## 13. Финальное решение

На основании этого плана документация React Studio должна быть создана как **React Studio Documentation 4.0**, предназначенная для проектирования, реализации и выпуска программного продукта **React Studio 1.0.0**.

Итоговый нормативный комплект состоит ровно из трёх документов:

1. **Product & Architecture Specification** — продукт и его архитектура.
2. **Release Implementation & UI/UX Specification** — реализация версии 1.0.0 и полная встроенная UI/UX Design Specification.
3. **Engineering Contracts & QA Registry** — контракты, уникальные реестры, тесты и приёмка.

UI/UX не оформляется отдельным обязательным companion-документом. Все экраны и интерфейсные состояния, входящие в scope 1.0.0, детализируются непосредственно во втором документе; будущие поверхности явно маркируются как Planned и не блокируют первый релиз.

Работа над документацией начинается с инвентаризации и миграционной матрицы v3.2, затем фиксируются governance и scope, после чего последовательно создаются три документа и выполняется сквозной аудит. **Документация 4.0 не считается готовой, пока требования не имеют однозначной трассировки, а scope React Studio 1.0.0 не отделён от долгосрочного архитектурного видения.**
