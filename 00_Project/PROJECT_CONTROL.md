---
title: "CEF Dy — Project Control"
type: project_control
project_id: CEF-Dy
status: active
version: "5.4"
updated: 2026-12-16
control_chat: "00 - Project Control"
---

# CEF Dy — Project Control

## Project Control re-entry (2026-12-16)

Assessed input HEAD: `174712a13c2d5dcf2f5d0c00337548efb9cf58a0`. См. [R10 checkpoint](../02_Work_Checkpoints/CEF-R10-2026-12-16-KB-REFRESH.md).
Активная exploratory ветвь - последовательные native PCF notebooks:
CIF, PCM, INS conditioning, M(H), структура и сферы. Saved outputs 01--05
получены; 06 подготовлен, результат не получен. Не начинать новую
массовую кампанию без конкретного научного вопроса. Исторические
структуры остаются diagnostic under D-015. Документационный refresh
разрешён пользователем; новых numerical execution authorizations,
raw/holdout access или publication permissions он не даёт.
Текущая автономность, локальная Git-копия и backup не проверялись.
Следующее действие - review сохранённых outputs notebook 06. Исторический
review #65--#67 остаётся открытым.


## Project Control re-entry (2026-12-04)

Assessed canonical input HEAD: `19dcfdd63c76ea9becc045cc5708bc98f335420b`.
Приоритет экспериментальной проверки из §12.1 сохранён. См.
[November diagnostic checkpoint](../02_Work_Checkpoints/CEF-R9-2026-12-03-NOVEMBER-DIAGNOSTIC.md)
и [freshness / scoped debt](CANONICAL_STATE_FRESHNESS.yaml).

### Локальное выполнение длительных расчётов

Длительные численные задачи пользователь запускает в своём VS Code:
документированная Python CLI или явно вызванный notebook. Work-чаты готовят
и рецензируют код, конфигурации и notebook и проводят только короткие
ограниченные технические проверки. Запущенный локальный процесс не зависит
от чата/API: бюджет, очередь, ограниченные повторы, seeds, workers, checkpoint,
resume, логи и итоговый отчёт заданы до запуска. Notebook по умолчанию читает
готовые результаты, а не запускает полную подгонку.

Ledger различает `INSTRUCTED`, `CODE_READY`, `USER_LAUNCHED`, `FINISHED`,
`REVIEWED`. Без локального receipt не отмечать `USER_LAUNCHED` или running;
техническое завершение не является научной приёмкой. Существующее условное
исключение W02 Phase B действует только для ретроспективного анализа по
плану, замороженному до доступа к данным, и проверенным входам; это не общий допуск к
holdout и не независимая валидация. Новых вычислительных допусков нет.

## Historical Project Control checkpoint (2026-10-13)

Canonical input HEAD: `45fcf89f5a2571d534da6cf3f70018d3de620d7e`.
Science-first infrastructure freeze активен: infrastructure разрешена только
для concrete scientific blocker, recovery, provenance, security или truthful
current-state repair.

- #65, #66 и #67: `SUCCEEDED`, operational RESULT опубликованы, Project Control
  review ещё не завершён; научное promotion отсутствует.
- GitHub authentication настроена и healthy; exact WKB candidate `b455fb9a...`
  успешно транспортирован на origin.
- Silent timer stall (`active(elapsed)`, `NextElapse=infinity`) был обнаружен;
  bounded recovery: `PASS`. После recovery минимум три automatic cycles
  завершились `exit=0`, timer снова имеет конечный `NextElapse`.
- SQLite/WAL healthy: `quick_check=ok`, RUNNING=0, leases=0, orphan RUNNING=0.
- #68/#69/#70 исправлены до `timeout_seconds=3600`, успешно ingest и каждый
  опубликовал RESULT. #68 verdict: `READY_FOR_WKB_R1_IMPLEMENTATION`.
- #68 implementation остаётся noncanonical/not deployed. #69 semantic RESULT
  не заменяет WKB repository audit. #70 implementation/live acceptance/email/
  24-hour soak всё ещё не accepted/deployed.
- Autonomy verdict: `PARTIAL/DEGRADED`, но `not STALLED` и `not PROVEN`;
  `HUMAN_ACTION_REQUIRED=false` сейчас.

Точная freshness/debt projection:
[CANONICAL_STATE_FRESHNESS](CANONICAL_STATE_FRESHNESS.yaml). Полный аудит:
[CEF-WKB-CANONICAL-AUDIT-RECOVERY-2026-10-12](../02_Work_Checkpoints/CEF-WKB-CANONICAL-AUDIT-RECOVERY-2026-10-12/AUDIT_REPORT.md).
Operational refresh:
[CEF-WKB-CURRENT-STATE-REFRESH-2026-10-13](../02_Work_Checkpoints/CEF-WKB-CURRENT-STATE-REFRESH-2026-10-13/REFRESH_REPORT.md).

> [!abstract] Назначение
> Этот документ управляет научной дорожной картой, очередью задач,
> зависимостями между этапами, решениями, рисками, Work-задачами
> и критериями завершения.
>
> Текущее научное знание находится в
> [PROJECT_STATE](PROJECT_STATE.md).
> Экспериментальные свидетельства находятся в
> [EVIDENCE_REGISTER](EVIDENCE_REGISTER.yaml),
> а модельная иерархия — в
> [MODEL_REGISTER](MODEL_REGISTER.yaml).

<!-- AUTO:CONTROL_REENTRY:START -->
# 5-minute re-entry

**Сейчас.** Stage02R COMPLETED_WITH_LIMITATIONS; Stage03R LEVEL_2 established, LEVEL_3/LEVEL_4 absent. R10 exploratory native PCF notebooks 01--05 have saved outputs; 06 is CODE_READY, not executed on the available record. Stage03D suspended; Structure-A paused; exchange deferred. Adaptive CS15 and landscape material remains exploratory; scientific promotion absent.

**Почему.** Quantitative forward comparison BLOCKED до experiment-specific TAIPAN resolution/acceptance и intensity-scale bridge. LEVEL_2 sensitivity не является physical upper limit или exclusion threshold; model rejection не установлено. #65 оставил основные discriminants unknown, #66 подтвердил weak/non-unique energy-only identifiability без доказательства отдельных basins, а #67 не восстановил новый primary full text.

**Stage03R specifications.** [`STAGE03R-INFERENCE-SPEC`](../03_Protocols/STAGE03R_INFERENCE_SPEC_V1_0.md) и [`STAGE03R-IMPLEMENTATION-SPEC`](../03_Protocols/STAGE03R_IMPLEMENTATION_SPEC_V1_0.md) заморожены; implementation имеет статус `accepted`; Stage03R scientific execution не авторизована.

**Следующий шаг.** Получить и review outputs notebook 06, затем выбрать минимальный физически обоснованный successor. Не повторять массовые поиски без нового вопроса. Review #65-#67, custody and backup remain open. October autonomy record is historical PARTIAL/DEGRADED, no current production probe; #68/#70 and 24-hour soak not proven. ANSTO records and quantitative TAIPAN bridge remain open.

**Следующий Work job.** Не назначен. Следующая scientific execution требует отдельного admission review и authorization.

**Заблокировано.**
- Любые дополнительные C002 reruns и повторный доступ к holdout detector data.
- C003 и combined discovery + holdout re-estimation до отдельного Project Control review.
- W03-03D-A-001 и любая production-оптимизация Stage 03D до отдельного real-input admission review и execution authorization.
- Включение historical 6.447/27.896 meV в baseline Stage03D likelihood/ranking; двойной учёт historical/LaForge 18.226 и TAIPAN 18.247178 meV без отдельного reviewed contract.
- Использование F004 около 44.4 meV как обязательного CEF-перехода.
- Promotion новых численных CEF solutions до validated без воспроизводимого evidence.
- Production CEF fitting внутри Stage 02R.

**Отложено.**
- C003 optional post-confirmatory combined re-estimation.
- Production Stage 03D M0/M1 inference.
- Magnetic exchange modelling.
- Свободный 15-параметрический CEF fit как production inference.
- Superposition model.
- Exchange-charge model Малкина.
- Полная магнитная validation.

**Последний научный источник.** [Принятый Stage03R checkpoint r2](../04_Results/Stage03R/STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001/SCIENTIFIC_DECISION_TRAIL.md): LEVEL_2 established; LEVEL_3 blocked; Project Control capture без повторного расчёта.

**Последний Work checkpoint.** `STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001`

**Активные гипотезы.**
- `H-001` (`working`): Экспериментальная спектральная особенность около 18.25 meV рассматривается как основной кандидат проекта на переход между CEF-состояниями Dy3+.

**Ключевые риски.** `RSK-008`, `RSK-007`, `RSK-003`.
<!-- AUTO:CONTROL_REENTRY:END -->


## Текущий checkpoint Project Control r2

Текущее принятое состояние задаёт
[Stage03R checkpoint r2](../04_Results/Stage03R/STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001/SCIENTIFIC_DECISION_TRAIL.md);
[TASK_STATUS_INDEX](../04_Results/Stage03R/STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001/TASK_STATUS_INDEX.yaml)
фиксирует accepted sensitivity, blocked forward comparison и instrument
provenance tasks. [Checkpoint r1](../04_Results/Stage03R/STAGE03R-R1-CHECKPOINT-MATERIALIZATION-001/SCIENTIFIC_DECISION_TRAIL.md)
остаётся неизменяемой историей first FAIL_CLOSED execution и clean rerun.

`00 - Project Control r2` остаётся NON-WORK scientific governance/orchestration.
LEVEL_0, LEVEL_1 и LEVEL_2 около 38 meV установлены. LEVEL_2 sensitivity
6.314726781508e-05 не является physical upper limit или model exclusion
threshold. LEVEL_3/LEVEL_4 не установлены; forward comparison BLOCKED до
experiment-specific resolution/acceptance и intensity-scale bridge.
R3/R5/R7 - historical exploratory probes. Stage03D suspended; exchange и
54-55 meV deferred; Structure-A PAUSED; holdout unauthorized.
McStas/RESTRAX production не авторизована.

Запрос archived experiment-1296 instrument setup/log/SICS configuration в ANSTO
отправлен (`request_sent: true`, `status: awaiting_response`); архивный ответ
пока не допущен. Главный blocker остаётся resolution/acceptance и intensity-scale bridge. Если records недоступны, следующий
отдельный design может определить preregistered assumption-transparent
resolution sensitivity envelope. Это checkpoint synchronization, без новой
scientific execution.

CF-WATCH-PROJECT-ESCALATION-LAYER-001: accepted. Watch сохраняет search scope
и направляет HIGH-relevance findings в 00 только при возможном изменении
scientific priority, stage transition, model-class decision, interpretation
boundary, major provenance authority или next-observable choice.

Правила маршрутизации, duplicate-execution guard, finite resources и context
health: [CHAT_BOOTSTRAPS](../03_Protocols/CHAT_BOOTSTRAPS.md).
Project Control не является relay для каждого промежуточного результата.
Specialists работают автономно внутри frozen scope; repository writes
передаются bounded execution context после явного разрешения.

Project Control r2 поддерживает roadmap и pending/deferred inventory,
adjudicates specialist results, предотвращает circular reasoning и потерю
evidence/interpretation boundaries, следит за blockers и context health
своего и доступных specialist chats. Миграция рекомендуется до потери
существенного контекста, предпочтительно на научном checkpoint.

USER_ORIENTATION_IS_A_CONTROL_LOOP: периодически кратко сообщать
`where_we_are`, `why_this_step`, `what_it_can_decide`,
`what_it_cannot_decide`, `what_happens_if_positive`,
`what_happens_if_negative`; иногда спрашивать, остаётся ли научная нить
понятной пользователю. Это контроль ориентации, а не проверка знаний.

Различать SCIENTIFIC_BLOCKER, ENGINEERING_BLOCKER, PROVENANCE_BLOCKER,
GOVERNANCE_BLOCKER. Несcientific gap, не меняющий следующего решения,
откладывается, если не создаёт material correctness/reproducibility risk.
Выбирать минимальную задачу, способную изменить следующее научное решение;
приоритет existing-data/artifact route перед новым modelling,
infrastructure, beamtime или broad refitting.

# 1. Карта этапов

| Milestone | Status | Назначение |
|---|---|---|
| `M00B` | completed | Развёртывание автономной Knowledge Base, Obsidian/Git workflow и базовой automation. |
| `M00C` | completed | Scientific re-baselining: терминология, provenance, evidence/model semantics и очистка центрального project state. |
| `M02R` | completed_with_limitations | Независимый повторный анализ TAIPAN завершён; C002 terminal result принят с frozen numerical failure, без numerically valid holdout confirmation tests и без physical absence inference. |
| `M03R` | LEVEL_2_established_LEVEL_3_blocked | Experimental sensitivity установлена; quantitative model-to-TAIPAN bridge блокирован instrument resolution/acceptance и intensity scale. |
| `M03D` | suspended | Joint constrained M0/M1 energy + intensity inference; существующий design сохранён, но execution приостановлен. |
| `M05` | planned | Независимая магнитная validation и, при необходимости, CEF + magnetic exchange. |
| `M06` | later | Более глубокая structural/microscopic interpretation и перенос по ряду RFeO3. |
| `M07` | ongoing | Накопление результатов, пригодных для статьи и диссертации, с явным provenance. |


# 2. Текущая очередь

| Task ID | Status | Задача |
|---|---|---|
| `T-00C-01` | completed | Нормализовать scientific vocabulary и разделение measurement / evidence / result / hypothesis / model / decision. |
| `T-00C-02` | completed | Определить и внедрить provenance schema для experiment, literature и model-derived knowledge. |
| `T-00C-03` | completed | Провести evidence matrix / experimental landmark audit и отделить наблюдения от физических assignments. |
| `T-00C-04` | completed | Провести model-purpose audit и сформировать canonical model cards / MODEL_REGISTER. |
| `T-00C-05` | completed | Переписать `PROJECT_STATE` в соответствии с scientific re-baselining. |
| `T-00C-06` | completed | Переписать `README` и привести repository entry point в соответствие с новой KB architecture. |
| `T-00C-07` | completed | Обновить `PROJECT_METADATA`, `PROJECT_CONTROL`, `PROJECT_MANIFEST` и project protocols. |
| `T-00C-08` | completed | Обновить `kb_refresh.py`, `kb_validate.py` и связанную KB automation. |
| `T-00C-09` | completed | Провести consistency review, refresh, strict validation, diff audit и завершить Stage 00C commit/push. |
| `T-02R-01` | completed | Зафиксировать canonical Stage 02R analysis contract до повторной обработки raw TAIPAN data. |
| `T-02R-02` | completed | Создать чат `02 - TAIPAN Data Reduction`, выполнить canonical re-entry и завершить design review T-02R-03. |
| `T-02R-03` | completed | Построить независимые raw file / logical scan inventories, восстановить TAIPAN acquisition semantics и классифицировать acquisition / instrument configuration / provisional normalization blocks. |
| `W02-02R-A-001` | completed | Fresh TAIPAN/TAS-aware raw census и format/acquisition reconnaissance завершены; 20/20 tests PASS, scientific review accepted, STOP_CONDITION соблюдён. |
| `W02-02R-A-002` | completed | Verified production parser + canonical file/scan inventories завершены; 38/38 tests PASS, scientific review ACCEPT, STOP_CONDITION соблюдён. |
| `W02-02R-A-003` | completed | Acquisition/configuration and normalization-compatibility classification completed; scientific review ACCEPT, 16/16 tests PASS, STOP_CONDITION satisfied. |
| `T-02R-04` | completed | Слепое обнаружение и рецензирование B-001 завершены; результат принят с ограничениями, без физического назначения. |
| `W02-02R-B-001` | completed | Выполнение завершено; scientific review: reviewed; outcome: accepted_with_limitations. Восемь monitor-controlled Tier-1 BF, 16/16 тестов PASS; каталог заморожен, holdout закрыт. |
| `T-02R-05` | completed | C-001 v1.1 и terminal C002 review завершены; Stage02R принят как `completed_with_limitations`. Все три C002 hypotheses имеют `numerical_failure`, без physical absence inference. |
| `W02-02R-C-001` | completed | Corrected rerun принят по Decision A: `accepted_with_limitations`, canonical result established. Первый production result остаётся `correction_required`, diagnostic и noncanonical. |
| `W02-02R-C-002` | completed | Единственный remediation rerun завершён conformingly; три hypotheses имеют `numerical_failure`, branch закрыта, дополнительные reruns не авторизованы. |
| `W02-02R-C-003` | deferred_not_authorized | Optional post-confirmatory combined discovery+holdout re-estimation; automatic continuation rejected, отдельный Project Control review обязателен для любого reopening. |
| `DYFEO3-XRD-PRIVATE-IMPORT-001` | completed | Восстановлены и byte-verified восемь уникальных DyFeO3 powder-XRD raw acquisitions и historical `nov19`/`mar21` FullProf provenance; normalized private campaign materialized at `oregu93/cef-dy-private` commit `c5286a0076d01ab4067655eff0102b31a7466a39`. Новый refinement не выполнялся. |
| `STRUCTURE-A-RECOVERY-REVIEW-001` | completed | STRUCTURE-A admitted for diagnostic structural use only; canonical `MOD-PCM-FORMAL` H0 and quantitative production structural use remain blocked pending controlled full-range re-refinement and review. |
| `STRUCTURE-A-REREFINEMENT-AUTOMATION-REVIEW-001` | completed | D-016 remains the active architecture authority: pinned FullProf core with a thin project-specific controller; high-level Automatic Refinement Protocol is forbidden as authoritative workflow. Real STRUCTURE-A refinement remains unauthorized. |
| `STRUCTURE-A-REREFINEMENT-ORCHESTRATION-IMPLEMENTATION-001` | completed | Bounded implementation/preflight authority is exhausted and retained as historical evidence. FullProf core and project OUT/SUM/PRF parsers are qualified for bounded campaign use; the reviewed PCR Pcr=1/Pcr=2 output/provenance contract is accepted. Real 4 K execution was and remains unauthorized. |
| `STRUCTURE-A-FULLPROFAPP-PARSER-COMPATIBILITY-REVIEW-001` | completed | Accepted prerequisite for Option C: FullProfAPP 1.3.3 PcrIO and PrfIO are incompatible/non-authoritative for canonical runtime use; SumIO is not independently qualified through its documented route and is not a mandatory gate. FullProfAPP remains optional diagnostic infrastructure only. |
| `STRUCTURE-A-OPTION-C-FORMALIZATION-DESIGN-BATCH-001` | completed | Architecture Option C accepted as D-018: pinned FullProf numerical core + thin project controller + authoritative project OUT/SUM/PRF verification and PCR output/provenance contract. No adapter, alternative parser/build, scientific execution or stage transition is admitted. |


## 2.1. Parallel structural support lane

Текущий structural support action:

- `STRUCTURE-A-RECOVERY-REVIEW-001` завершён и принят;
- STRUCTURE-A разрешена для явно diagnostic structural calculations;
- STRUCTURE-A не допущена как canonical `MOD-PCM-FORMAL` H0;
- перед таким допуском требуется controlled full-range re-refinement;
- техническая архитектура re-refinement сохраняется по D-016: pinned FullProf
  core + thin project-specific controller;
- `STRUCTURE-A-REREFINEMENT-ORCHESTRATION-IMPL-SPEC-001` принят;
- bounded implementation/preflight завершён; D-017 superseded D-018 для
  будущих qualification/gating semantics и не является reusable authority;
- FullProf core и project OUT/SUM/PRF parsers квалифицированы для bounded
  campaign use; PCR Pcr=1/Pcr=2 output/provenance contract принят;
- FullProfAPP low-level I/O не квалифицирован как canonical runtime layer;
  FullProfAPP остаётся только optional diagnostic infrastructure;
- failure или отсутствие FullProfAPP low-level I/O не блокирует pinned
  campaign при выполнении frozen contract accepted project parsers;
- FullProfAPP Automatic Refinement Protocol запрещён как authoritative
  controller; adapters, monkey patches и alternative parsers не допущены;
- FullProf execution на real 4 K pattern остаётся запрещённым;
- Stage03R execution этим решением не авторизуется.

Восстановление `EXP-XRD-DYFEO3-CAMPAIGN-001` устранило прежний gap по
наличию primary raw XRD и historical refinement provenance.

Остаётся отдельный scientific question: достаточно ли качества historical
refinement для ограниченного diagnostic structure-to-CEF use или перед
structural admission требуется новый uniform full-range refinement.

Эта ветвь может выполняться параллельно Stage03R governance design, но
structural input не должен повышаться до accepted production authority без
review `04 - Structure & Conventions`.

# 3. Roadmap после Stage 00C

```text
Stage 00C
scientific re-baselining
        ↓
Stage 02R
independent TAIPAN re-analysis
        ↓
Stage 03R
CEF landscape / identifiability re-analysis
        ↓
Stage 03D
joint constrained energy + intensity inference
        ↓
Stage 05
independent magnetic validation
        ↓
later structural / microscopic interpretation
```

Ключевой принцип:

> Новый experimental pipeline не должен начинаться с требования найти
> historical energies 6.45, 18.2, 27.9 или 44.4 meV.

Сначала выполняется model-independent feature discovery.
Historical energies могут использоваться только после этого как отдельные
hypotheses или targeted tests.


# 4. Граница Stage 02R

Stage 02R должен начинаться с raw TAIPAN data и instrument metadata.

Минимальная последовательность:

```text
raw TAIPAN
    ↓
scan inventory
    ↓
instrument / geometry classification
    ↓
model-independent feature discovery
    ↓
candidate feature table
    ↓
global/shared line-shape analysis
    ↓
experimental observation contract
    ↓
physical assignments
```

Stage 02R не выполняет production CEF fit.

Основные outputs:

- воспроизводимый scan inventory;
- acquisition / instrument block classification;
- canonical observation tables;
- peak centroids / areas / widths с uncertainty semantics;
- non-detections и upper limits;
- явный provenance каждого observation;
- явное разграничение текущего BF observation vocabulary и сохранённых historical labels;
- оценка instrument-energy uncertainty;
- specification данных для Stage 03R/03D.


# 5. Граница Stage 03R

Stage 03R должен ответить на вопрос:

> Какие свойства CEF Hamiltonian реально ограничиваются очищенным
> experimental observation set до введения production structural fit?

Разрешены:

- energy-only landscape как diagnostic;
- joint energy/intensity landscape exploration;
- comparison assignment families;
- identifiability diagnostics;
- convention/frame regression tests;
- проверка, какие наблюдаемые действительно различают wavefunctions.

Не является целью:

- выбрать один minimum как финальную модель;
- автоматически возобновить старую Stage 03D objective;
- вводить magnetic exchange без отдельного решения.

Текущий implementation-only kernel принят по
`STAGE03R-IMPL-REREVIEW-001` (decision A). Замороженные
[inference specification](../03_Protocols/STAGE03R_INFERENCE_SPEC_V1_0.md) и
[implementation specification](../03_Protocols/STAGE03R_IMPLEMENTATION_SPEC_V1_0.md)
остаются authority. Это acceptance реализации, а не допуск реальных входов или
Stage03R scientific execution. Следующий governance-вопрос: real-input
admission и design первого controlled compatibility execution.


# 6. Статус Stage 03D

Существующая Stage 03D specification сохраняется как результат design work.

Текущий статус:

```yaml
design_status: preserved
execution_status: suspended_pending_rebaseline
```

Модельная ветвь:

- `MOD-PCM-M0`;
- `MOD-PCM-M1`.

Она может быть возобновлена только после:

1. завершения Stage 00C;
2. формирования нового experimental observation contract в Stage 02R;
3. Stage 03R review идентифицируемости;
4. проверки того, что assumptions прежней Stage 03D specification всё ещё применимы.

Ни один старый experimental label не должен автоматически переноситься
в новый likelihood только потому, что он использовался в Stage 03C/03D.


# 7. Модельная стратегия

Канонический реестр:

[MODEL_REGISTER](MODEL_REGISTER.yaml).

Текущая иерархия:

```text
MOD-PCM-FORMAL
    structural electrostatic baseline
        ↓
MOD-PCM-M0
    uniform scale / fingerprint test
        ↓
MOD-PCM-M1
    minimal structured effective-charge deformation

MOD-CEF-CS15
    general phenomenological effective Hamiltonian

MOD-CEF-EXCHANGE
    CEF + magnetic exchange
    deferred

MOD-SUPERPOSITION
    deferred

MOD-ECM-MALKIN
    conceptual reference only / deferred
```

Модели не образуют простую последовательность «чем больше параметров,
тем лучше». Каждая отвечает на отдельный физический вопрос.


# 8. Основные научные риски

| Risk ID | Level | Риск | Контроль |
|---|---|---|---|
| `RSK-001` | high | Numerical optimizer создаёт иллюзию идентифицируемости или скрывает non-identifiability. | Landscape analysis, profile diagnostics, ensembles и независимые observables. |
| `RSK-002` | high | Nuisance normalization поглощает физическую информацию об интенсивности. | Физически обоснованные shared normalization groups и explicit nuisance treatment. |
| `RSK-003` | high | Ошибка convention/frame незаметна по энергиям, но портит интенсивности. | Regression tests Hamiltonian + transition tensors. |
| `RSK-004` | medium | Ошибочное CEF-назначение особенности около 44.4 meV смещает CEF inference. | Сохранять F004 как unassigned/diagnostic до независимого подтверждения. |
| `RSK-005` | medium | Low-temperature magnetic exchange ошибочно интерпретируется как lattice CEF. | Явно разделять single-ion CEF и magnetic-exchange layer; вводить exchange только отдельным model decision. |
| `RSK-006` | medium | Work budget расходуется на uncontrolled reasoning, repeated trial-and-error или вычисления без checkpoint boundaries. | Pre-specified Work jobs, resumable execution и explicit STOP_CONDITION. |
| `RSK-007` | medium | Публичный Git содержит raw/private или machine-local data. | External raw-data tree, `.gitignore`, path-leak checks и pre-commit audit. |
| `RSK-008` | high | Historical target energies, feature locations или assignments загрязняют blind Stage 02R analysis. | CEF-blind raw-to-observation pipeline, static independence audit и post-blind historical crosswalk. |
| `RSK-009` | medium | Non-electrostatic microscopic CEF contributions или structural physics чрезмерно интерпретируются через effective-charge PCM parameters. | Считать effective-charge PCM феноменологической structural model; не трактовать fitted charge scales как буквальные ionic charges или уникальный microscopic mechanism. |
| `RSK-010` | medium | Structural uncertainty смешивается со statistical fit uncertainty. | Раздельные uncertainty layers и structural ensembles / sensitivity analysis. |


# 9. Open questions

Для будущего Stage03D re-entry действует
[historical energy admissibility addendum](../03_Protocols/STAGE03D_HISTORICAL_ENERGY_ADMISSIBILITY_ADDENDUM_V1_0.md).
6.447/27.896 meV исключены из baseline likelihood/ranking; historical/LaForge
18.226 meV — external consistency check only. Двойной учёт с TAIPAN запрещён
без отдельно reviewed common-transition identity и independent-measurement
likelihood contract. Совпадение всех 52/147/225 cm^-1 не даёт model preference.
Это наследование принятой интерпретации, не возобновление Stage03D.

| ID | Priority | Вопрос | Контекст |
|---|---|---|---|
| `Q-001` | deferred | Какова корректная форма censored likelihood для недетектированных spectral components? | Stage 03R / 03D |
| `Q-002` | deferred | Следует ли nuisance normalization профилировать аналитически или численно? | Stage 03R / 03D |
| `Q-003` | deferred | Какие физически и статистически оправданные bounds / priors использовать для M0/M1? | Stage 03R / 03D |
| `Q-004` | deferred | Какой statistic корректно использовать для сравнения nested M0/M1 с учётом bounds / boundary effects? | Stage 03R / 03D |
| `Q-005` | deferred | Какие profile thresholds и правила определяют accepted-solution ensemble? | Stage 03R / 03D |
| `Q-006` | medium | Какова физическая природа особенности около 44.4 meV? | TAIPAN / Physics |
| `Q-007` | deferred | Каково минимальное exchange-aware расширение CEF model после single-ion baseline? | Stage 05 |
| `Q-008` | deferred | Как переносить structural-coordinate uncertainty в CEF inference? | Structure / Modelling |
| `Q-009` | deferred | Как переносить structural CEF trends по Dy/Ho/Tb/Tm через $A_l^m$ и local multipoles? | Stage 06 / Structure |
| `Q-010` | deferred | Как закрыть полную постраничную проверку Schuchert et al. 1969 для historical 6.447/27.896 meV при уже прослеженном lineage? | `01 - Literature & Physics` |
| `Q-012` | high | Какова полная uncertainty энергии особенности около 18.25 meV с учётом calibration systematic? | Stage 02R |
| `Q-013` | high | Какие относительные INS-интенсивности могут использоваться как независимые CEF constraints? | Stage 02R / 03R |
| `Q-014` | high | Требуют ли очищенные данные изменения CEF wavefunctions относительно M0? | Stage 03R |
| `Q-015` | high | Какие из BF-001...BF-008 соответствуют различным физическим возбуждениям или неразрешённым спектральным структурам, и какие BF могут представлять одну и ту же физическую структуру? | Stage 03R / TAIPAN / Physics |

**Закрытый / superseded вопрос.** `Q-011` — какие спектральные особенности воспроизводимо возникают в независимом слепом Stage 02R — закрыт результатом `W02-02R-B-001` (`R-012` / `EV-007`): установлен каталог `BF-001...BF-008`. Этот результат не устанавливает число различных физических возбуждений и не выполняет физическое назначение. `Q-011` superseded by `Q-015`.


# 10. Контексты чатов

| Chat | Role |
|---|---|
| `00 - Project Control` | Scientific governance, roadmap, review, promotion и Work authorization. |
| `Orthoferrite CF Watch` | Broad recurring literature discovery and triage. |
| `01A - Literature Discovery & Provenance` | Targeted discovery, provenance recovery, search logging and v1 literature materialization-packet preparation. |
| `01 - Literature & Physics` | Curated deep literature analysis, theoretical integration and scientific evidence review. |
| `02 - TAIPAN Data Reduction` | Scientific design/review of independent TAIPAN reduction, blind feature discovery and experimental observation contract. |
| `W02 - TAIPAN Data Reduction` | Controlled local execution of approved TAIPAN raw-data, parsing and reduction jobs. |
| `03 - CEF Modelling & Fit Design` | CEF inference/model design before Work execution. |
| `W03 - CEF Compute` | Approved CEF numerical execution only. |
| `04 - Structure & Conventions` | Structure, coordinate frames and operator conventions. |
| `05 - Validation & McPhase` | Independent magnetic / cross-code validation and exchange-aware modelling. |
| `06 - Paper & Dissertation` | Publication/dissertation layer using reviewed provenance. |

Нормальная literature-маршрутизация:

```text
Watch -> 01A -> Git Literature KB -> 01 -> Project Control
```

Project Control может направить известный источник непосредственно в `01` для
targeted review; если нужны новые canonical objects, результат затем проходит
через `01A`. HIGH-находка Watch может быть направлена специалисту или Project
Control, но не обходит provenance и materialization requirements.


# 11. Parallel lanes and synchronization

Существенная параллельная работа классифицируется как:

```text
PARALLEL_SAFE
PARALLEL_WITH_SYNC_GATE
SERIAL_REQUIRED
```

Project Control синхронизирует consequential decisions и authorization; он не
является обязательным relay для каждой промежуточной аналитической операции.
Конфликтующие canonical writes не выполняются параллельно. При межветочном
эффекте используется `CROSS_LANE_IMPACT`: `NONE`, `ADVISORY`,
`REVIEW_BEFORE_NEXT_STAGE` или `BLOCKING`.

Device declaration, Work/local routing, publication, Termux, exact-head sync и
staging safety определены в
[RESEARCH_INFRASTRUCTURE_GUIDE](../03_Protocols/RESEARCH_INFRASTRUCTURE_GUIDE.md).
Bootstrap refresh и task-envelope vocabulary определены в
[CHAT_BOOTSTRAPS](../03_Protocols/CHAT_BOOTSTRAPS.md). Повторяющиеся operational
rules не должны оставаться только в chat context.


# 12. Правила перехода между этапами

Новый stage начинается только после явного review предыдущего.

Production Work не должен самостоятельно:

- менять scientific question;
- добавлять observables;
- изменять physical model;
- повышать статус result;
- переходить к следующему вычислительному этапу.

Каждый Work job должен иметь:

```text
GOAL
INPUTS
MODEL
ALGORITHM
TESTS
OUTPUTS
PASS_CRITERIA
STOP_CONDITION
```


## 12.1. Научная целесообразность вычислений (2026-11-14)

Главный критерий прогресса — экспериментально обоснованные и воспроизводимые
наборы CEF-параметров Dy3+ в DyFeO3 с честной оценкой неопределённости, а не
количество расчётов, ячеек, стадий или построенных графиков.

Перед новой вычислительной задачей достаточно кратко указать: (1) какую
научную неопределённость она устраняет; (2) какой исход изменит вывод или
план; (3) почему существующих результатов недостаточно. Если ответы не
содержательны, задачу не запускают. Предпочитать прямое сопоставление с
экспериментом техническим улучшениям, не влияющим на научное решение.

Совпадение PyCrystalField/CFE/McPhase доказывает согласие реализаций для
заданного гамильтониана, но не физическую правильность этого гамильтониана.
Повторная проверка наблюдаемых, включённых в целевую функцию подгонки,
не является независимой экспериментальной валидацией. Локальные Monte Carlo
оболочки параметров не считать доверительными интервалами без явно заданной
статистической модели.

Текущий приоритет: ограниченная независимая проверка кандидатов D4/D6/D7
на экспериментальных ограничениях TAIPAN и магнитных наблюдаемых, с учётом
областей применимости одноионного CEF. При отсутствии различающей
экспериментальной информации фиксировать неидентифицируемость и определять,
какое новое измерение ценно, вместо бесконечной оптимизации.

Условная резервная ветвь, НЕ активная задача: если D4/D6/D7 противоречат
надёжным данным, допустим воспроизводимый ограниченный multistart поиск в
15D C_s пространстве (CrysFieldExplorer, CMA-ES / L_Spectrum; Q. Ma et al.,
J. Appl. Cryst. 56, 1229–1241, 2023; DOI: 10.1107/S1600576723005897).
Начальные области должны включать независимые старты, не только окрестности
D4/D6/D7; отбор — по заранее определённым экспериментальным критериям,
с последующим сравнением семейств в пространстве энергий, нейтронных
переходов и магнитных наблюдаемых. Расширенный поиск не может заменить
отсутствующую экспериментальную информацию.



# 13. Definition of Done — Stage 00C

Stage 00C завершён, когда:

- [x] определена каноническая scientific terminology;
- [x] введено явное разделение evidence / result / hypothesis / decision;
- [x] проведён provenance audit основных experimental landmarks;
- [x] F002/F004 получили однозначную семантику feature IDs;
- [x] проведён model-purpose audit;
- [x] PROJECT_STATE переписан на evidence-first основе;
- [x] PROJECT_METADATA и PROJECT_CONTROL синхронизированы;
- [x] PROJECT_MANIFEST отражает новые authoritative registers;
- [x] protocols отражают GitHub canonical-state policy и новую chat architecture;
- [x] kb_refresh поддерживает новый metadata contract;
- [x] kb_validate проверяет новые registers;
- [x] generated re-entry blocks синхронизированы;
- [x] `kb_validate.py --strict` проходит без ошибок и предупреждений;
- [x] review Git diff не показывает accidental/legacy contamination;
- [x] выполнен Stage 00C commit и push.


# 14. Канонические управляющие объекты

- [PROJECT_STATE](PROJECT_STATE.md)
- [PROJECT_METADATA](PROJECT_METADATA.yaml)
- [EVIDENCE_REGISTER](EVIDENCE_REGISTER.yaml)
- [RESULT_REGISTER](RESULT_REGISTER.yaml)
- [HYPOTHESIS_REGISTER](HYPOTHESIS_REGISTER.yaml)
- [MODEL_REGISTER](MODEL_REGISTER.yaml)
- [DECISION_REGISTER](DECISION_REGISTER.yaml)
- [RESEARCH_LOGBOOK](../01_Logbook/RESEARCH_LOGBOOK.md)
- [SCIENTIFIC_TERMINOLOGY](../03_Protocols/SCIENTIFIC_TERMINOLOGY.md)
