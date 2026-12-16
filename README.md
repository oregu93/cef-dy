---
title: "CEF DFO — база знаний исследования"
type: project_index
project_id: CEF-Dy
status: active
schema_version: "2.2"
version: "5.5"
updated: 2026-12-16
language_content: ru
language_metadata: en
---

# CEF DFO

Исследовательская база знаний (*knowledge base, KB*) проекта по кристаллическому полю
$\rm{Dy}^{3+}$ в ортоферрите $\rm{DyFeO}_3$.

Проект объединяет анализ INS-данных трёхосного спектрометра [TAIPAN](https://www.ansto.gov.au/facilities/australian-centre-for-neutron-scattering/neutron-scattering-instruments/taipan), моделирование эффективного
CEF-гамильтониана, структурно обусловленные модели кристаллического поля,
проверку соглашений между вычислительными пакетами и последующую
независимую верификацию по данным макроскопических измерений ($M(H), M(T), \chi(T), \dots$).

*KB* рассчитана на обычный Markdown/YAML, Git/GitHub и Obsidian.
ChatGPT используется как рабочий научный интерфейс, но не является
единственным хранилищем состояния проекта.

## Текущее canonical re-entry

**Обновление 2026-12-16:** [R10 audit and refresh](02_Work_Checkpoints/CEF-R10-2026-12-16-KB-REFRESH.md).
Активная exploratory ветвь - native PyCrystalField structure-to-spectrum-to-M(H).
Новые результаты не повышены до validated; принятая граница M03R сохранена.
Неопубликованные numerical payloads остаются закрытыми.


Assessed canonical input HEAD (не SHA этого документа):
`174712a13c2d5dcf2f5d0c00337548efb9cf58a0`. Точная оценка актуальности и
scoped debt находится в
[CANONICAL_STATE_FRESHNESS](00_Project/CANONICAL_STATE_FRESHNESS.yaml), а
полный read-only audit — в
[AUDIT_REPORT](02_Work_Checkpoints/CEF-WKB-CANONICAL-AUDIT-RECOVERY-2026-10-12/AUDIT_REPORT.md),
а проверенный operational delta за 2026-10-13 — в
[CURRENT-STATE REFRESH](02_Work_Checkpoints/CEF-WKB-CURRENT-STATE-REFRESH-2026-10-13/REFRESH_REPORT.md).

[November diagnostic checkpoint](02_Work_Checkpoints/CEF-R9-2026-12-03-NOVEMBER-DIAGNOSTIC.md)
фиксирует ретроспективную работу без scientific promotion. Длительные расчёты
выполняет пользователь локально по проверенной инструкции; см.
[Project Control](00_Project/PROJECT_CONTROL.md). Backup и чистый Run All
не подтверждены.

Science-first режим активен. Issues #65–#67 завершили выполнение и
опубликовали operational RESULT, но эти RESULT ожидают Project Control review
и не являются автоматически `ACCEPTED` scientific truth. Октябрьский operational
record фиксирует `PARTIAL/DEGRADED`, успешный bounded recovery и последующие
automatic cycles; это не новый production probe. Приёмка и deployment #68/#70,
email fallback и 24-hour unattended soak этим checkpoint не подтверждаются.


## Научная задача

Основная цель — определить воспроизводимый и физически интерпретируемый
эффективный гамильтониан кристаллического поля $\rm{Dy}^{3+}$ в $\rm{DyFeO}_3$,
который одновременно согласуется с:

- энергиями наблюдаемых INS-возбуждений;
- относительными INS-интенсивностями и их зависимостью от $\mathbf Q$;
- температурной зависимостью спектров;
- физически корректными правилами отбора и волновыми функциями;
- последующей независимой проверкой по $M(H)$.

Для позиции Dy с локальной симметрией $C_s$ общий феноменологический
CEF-гамильтониан содержит 15 независимых параметров в принятом
операторном соглашении (формализм Стивенса).

Одна из центральных проблем проекта — идентифицируемость такой
низкосимметричной обратной задачи.


<!-- AUTO:README_STATUS:START -->
## Краткое научное состояние

**Научная цель.** Определить воспроизводимый и физически интерпретируемый эффективный гамильтониан кристаллического поля Dy3+ в DyFeO3, согласованный прежде всего с энергиями и интенсивностями INS-переходов, а затем проверенный независимыми магнитными наблюдаемыми.

**Текущий этап.** `M03R` -- Stage03R - compatibility и sensitivity bridge (`LEVEL_2_established_LEVEL_3_blocked`).

**Текущий научный вопрос.** Какие физические свойства устойчивы при последовательном переходе от CIF к PCM, INS и M(H), и какие независимые наблюдаемые различают CEF-модели? Количественный TAIPAN bridge и review #65-#67 остаются открытыми.

**Stage03R.** [`STAGE03R-INFERENCE-SPEC`](03_Protocols/STAGE03R_INFERENCE_SPEC_V1_0.md) и [`STAGE03R-IMPLEMENTATION-SPEC`](03_Protocols/STAGE03R_IMPLEMENTATION_SPEC_V1_0.md) заморожены; implementation имеет статус `accepted`; Stage03R scientific execution не авторизована.

**Зачем выполняется Stage 02R.** Stage 02R формирует независимый от CEF-модели слой экспериментальных свидетельств до нового цикла физического назначения и CEF-моделирования. Это уменьшает риск замкнутого анализа, при котором ожидаемые энергии или предсказания модели одновременно задают искомые признаки и служат основанием для проверки той же модели.

**Что установил B-001.**
- Каталог: `8` BF-записей; все относятся к `monitor_controlled`; `8` Tier-1, `0` Tier-2; межрежимная повторяемость положения -- `0`.
- Отложенная выборка: `18` сканов; детекторные данные не использовались на поисковом этапе.
- Численная оговорка: `1` скан для поиска (`discovery`) исключён по правилу `nuisance_field_fit_failure` без повторного расчёта и замещения.
- BF-ID обозначают алгоритмические кластеры воспроизводимости; они не устанавливают число различных физических возбуждений; CEF-назначение не выполнялось.

**Основные ограничения.**
- Перекрывающиеся BF-интервалы не разрешены на отдельные физические линии.
- Tier-2 отсутствует; временной режим не дал каталожной особенности и не имеет собственной отложенной выборки.
- Один скан для поиска (`discovery`) исключён по замороженному численному правилу, а отказы подгонки отдельных окон ограничивают выводы о численной устойчивости.
- Внутрискановый контроль FWER не задаёт автоматически глобальную частоту ложных открытий для всего каталога.
- Не определены подтверждённые центры, физические ширины, абсолютные интенсивности и общая межрежимная шкала.
- C002 не дал ни одного численно валидного holdout confirmation test; все три hypotheses завершились numerical_failure, что не является отрицательным физическим результатом.
- Resolution остаётся not established; физические linewidth claims и physical assignment не авторизованы.
- LEVEL_2 sensitivity установлена только в experimental observable units; physical upper limit и quantitative model-to-TAIPAN bridge не установлены.

**Что не установлено.**
- Число различных физических возбуждений, соответствующих восьми BF-ID.
- CEF-принадлежность любой BF-записи и схема уровней Dy3+.
- Уникальный набор параметров и волновых функций CEF-гамильтониана.
- LEVEL_3 model-to-TAIPAN quantitative bridge и LEVEL_4 model constraint.
- Experiment-specific resolution/acceptance и absolute detector/monitor scale.

**Следующий научный шаг.** `review_native_pcf_coordination_shells`: Получить сохранённые outputs native PCF notebook 06, проверить эффект координационных сфер и необходимость следующего физического уточнения. Параллельно закрывать provenance debt и review #65-#67. Запрос ANSTO и количественный TAIPAN bridge остаются незакрытыми.

**Дорожная карта.** Stage 02R — независимый повторный анализ TAIPAN → Stage 03R — CEF landscape и идентифицируемость → Stage 03D — совместное ограниченное моделирование энергий и интенсивностей → Stage 05 — независимая магнитная проверка → Последующая структурная и микроскопическая интерпретация.

**Происхождение B-001.** [Научное рецензирование B-001](04_Results/Stage02R/W02-02R-B-001/SCIENTIFIC_REVIEW.md); [Замороженный каталог BF](04_Results/Stage02R/W02-02R-B-001/blind_feature_catalogue.yaml); [Контрольная запись B-001](02_Work_Checkpoints/W02-02R-B-001.md); [R-012](00_Project/RESULT_REGISTER.yaml); [EV-007](00_Project/EVIDENCE_REGISTER.yaml); [Активная замороженная спецификация C-001 v1.1](03_Protocols/STAGE02R_T02R05_C001_V1_1_CONFIRMATORY_MODEL_PREPARATION_SPEC.md); [canonical commit `21506b7`](https://github.com/oregu93/cef-dy/commit/21506b7df9eb8dc4b340aa6e19eb720e07329e8d).

**Метаданные обновлены:** `2026-12-16`.
<!-- AUTO:README_STATUS:END -->


## Экспериментальная основа

Основной собственный experimental dataset — INS измерения монокристалла
$\rm{DyFeO}_3$ на трёхосном спектрометре TAIPAN.

Stage 02R завершён со статусом `completed_with_limitations`. Его текущий
экспериментальный фасад содержит восемь BF-кластеров воспроизводимости;
BF-ID не являются физическими назначениями. CEF-принадлежность и уникальная
схема уровней Dy3+ пока не установлены. Stage03R inference и implementation
specifications заморожены, deterministic compatibility kernel принят. Следующий
governance-вопрос -- допуск реальных входов и design первого controlled
compatibility execution; scientific execution не авторизована.

Ранее использованные project-specific feature labels и исторические target
energies сохранены в checkpoints и specifications, но не входят в текущий
observation vocabulary.

Литературная инфраструктура `LIT-INFRA-01` и `LIT-INFRA-02` принята и закрыта.
`LIT-INFRA-03` Phase 3 read-only integration closed/accepted на baseline
`ef6793cd9c9223f962a5b500a379f5514696867c`; Phase 4, Phase 5 и BBT activation
не авторизованы. Новое подключение или запись в Zotero не выполнялись.

Historical 52/147/225 cm^-1 не являются набором independent likelihood terms:
6.447/27.896 meV — context only; historical/LaForge 18.226 meV — external
consistency check, без двойного учёта с TAIPAN 18.247178 ± 0.119021 meV.
Применим [Stage03D addendum](03_Protocols/STAGE03D_HISTORICAL_ENERGY_ADMISSIBILITY_ADDENDUM_V1_0.md);
Stage03D остаётся suspended.

Подробное текущее научное состояние:
[PROJECT_STATE](00_Project/PROJECT_STATE.md).


## Модельная стратегия

Проект не использует принцип «чем больше параметров, тем лучше».

Каждая модель должна отвечать на отдельный физический вопрос.

| Model ID | Назначение |
|---|---|
| `MOD-PCM-FORMAL` | простейший structural electrostatic baseline |
| `MOD-PCM-M0` | проверка достаточности одного общего scale и исходного intensity fingerprint |
| `MOD-PCM-M1` | минимальное структурированное различение O1/O2 contributions |
| `MOD-CEF-CS15` | общий phenomenological $C_s$ CEF Hamiltonian и анализ identifiability |
| `MOD-CEF-EXCHANGE` | CEF в magnetic environment; deferred |
| `MOD-SUPERPOSITION` | более общая ligand-based structural model; deferred |
| `MOD-ECM-MALKIN` | microscopic short-range exchange-charge model; conceptual reference only |

Полный model-purpose contract находится в
[MODEL_REGISTER](00_Project/MODEL_REGISTER.yaml).


## Knowledge architecture

Проект разделяет разные уровни знания:

```text
measurement
    ↓
experimental / external evidence
    ↓
physical hypothesis / assignment
    ↓
model test or calculation
    ↓
reviewed result
    ↓
current scientific state
```

Это реализовано отдельными объектами:

```text
EVIDENCE_REGISTER
RESULT_REGISTER
HYPOTHESIS_REGISTER
MODEL_REGISTER
DECISION_REGISTER
```

Экспериментальная особенность, fitted parameter и physical assignment
не должны храниться как одна сущность.


## Быстрая навигация

| Задача | Файл |
|---|---|
| За минуту восстановить scientific state | [PROJECT_STATE](00_Project/PROJECT_STATE.md) |
| Понять текущий roadmap и blockers | [PROJECT_CONTROL](00_Project/PROJECT_CONTROL.md) |
| Проверить experimental/external evidence | [EVIDENCE_REGISTER](00_Project/EVIDENCE_REGISTER.yaml) |
| Проверить analysis/model results | [RESULT_REGISTER](00_Project/RESULT_REGISTER.yaml) |
| Проверить physical hypotheses | [HYPOTHESIS_REGISTER](00_Project/HYPOTHESIS_REGISTER.yaml) |
| Проверить model hierarchy | [MODEL_REGISTER](00_Project/MODEL_REGISTER.yaml) |
| Проверить methodological decisions | [DECISION_REGISTER](00_Project/DECISION_REGISTER.yaml) |
| Восстановить историю исследования | [RESEARCH_LOGBOOK](01_Logbook/RESEARCH_LOGBOOK.md) |
| Проверить execution checkpoint | `02_Work_Checkpoints/` |
| Проверить scientific terminology | [SCIENTIFIC_TERMINOLOGY](03_Protocols/SCIENTIFIC_TERMINOLOGY.md) |
| Проверить Knowledge Base rules | [RESEARCH_KB_GUIDE](03_Protocols/RESEARCH_KB_GUIDE.md) |
| Проверить Scientific Understanding schema | [SCIENTIFIC_UNDERSTANDING_SCHEMA_V1_0](03_Protocols/SCIENTIFIC_UNDERSTANDING_SCHEMA_V1_0.md) |
| Восстановить рабочую инфраструктуру на другой машине | [RESEARCH_INFRASTRUCTURE_GUIDE](03_Protocols/RESEARCH_INFRASTRUCTURE_GUIDE.md) |
| Проверить data contracts | [DATA_CONTRACTS](03_Protocols/DATA_CONTRACTS.md) |
| Восстановить роли project chats | [CHAT_BOOTSTRAPS](03_Protocols/CHAT_BOOTSTRAPS.md) |


## Структура репозитория

```text
CEF_Dy/
├── README.md
├── PROJECT_MANIFEST.yaml
├── requirements.txt
│
├── 00_Project/
│   ├── PROJECT_STATE.md
│   ├── PROJECT_CONTROL.md
│   ├── PROJECT_METADATA.yaml
│   ├── EVIDENCE_REGISTER.yaml
│   ├── RESULT_REGISTER.yaml
│   ├── HYPOTHESIS_REGISTER.yaml
│   ├── MODEL_REGISTER.yaml
│   ├── DECISION_REGISTER.yaml
│   └── MIGRATION_NOTES.md
│
├── 01_Logbook/
├── 02_Work_Checkpoints/
│
├── 03_Protocols/
│   ├── SCIENTIFIC_TERMINOLOGY.md
│   ├── KNOWLEDGE_RULES.md
│   ├── RESEARCH_KB_GUIDE.md
│   ├── DATA_CONTRACTS.md
│   ├── MARKDOWN_LATEX_STYLE.md
│   └── CHAT_BOOTSTRAPS.md
│
├── 04_Results/
├── 05_Literature/          # canonical literature knowledge layer
├── 06_Scientific_Understanding/  # reviewed supporting-knowledge notes; not independent scientific authority
├── Templates/
├── scripts/
├── configs/
└── Archive/legacy/
```


## Source of truth

Для Git-tracked project layer каноническим текущим состоянием является:

```text
GitHub repository: oregu93/cef-dy
branch: main
```

после успешной validation и `git push`.

Старые версии `PROJECT_STATE`, registers и protocols в ChatGPT File Library
считаются historical snapshots.

`Archive/legacy/` также сохраняется как неизменяемый исторический слой.

Raw и крупные experimental/computational data не хранятся в Git.


## Воспроизводимость

Python dependency bootstrap:

```powershell
python -m pip install -r requirements.txt
```

Обновление generated re-entry blocks:

```powershell
python scripts/kb_refresh.py
```

Проверка:

```powershell
python scripts/kb_refresh.py --check
python scripts/kb_validate.py --strict
```

Перед существенным commit:

```text
refresh
→ validate
→ git diff --check
→ scientific diff review
→ commit
→ push
```


## Работа на нескольких компьютерах

Каждая машина использует собственный клон репозитория и собственный
игнорируемый Git файл:

```text
configs/local_paths.yaml
```

Абсолютные пути, зависящие от конкретной машины, не входят в каноническую базу знаний.

Типичный цикл:

```text
git pull
    ↓
research / analysis
    ↓
refresh
    ↓
validate
    ↓
review
    ↓
commit
    ↓
git push
```


## External data

Необработанные данные TAIPAN, крупные результаты оптимизации, промежуточные
массивы, приватные материалы и другие большие бинарные артефакты хранятся
отдельно от Git-репозитория.

В базе знаний они идентифицируются устойчивыми `dataset_id`, `artifact_id`
или ссылками на checkpoint вместо абсолютных локальных путей.


## Literature workflow

Literature layer использует три специализированные роли и канонический Git-слой:

```text
Orthoferrite CF Watch
    discovery / triage
            ↓
01A - Literature Discovery & Provenance
    source recovery / provenance / packet preparation
            ↓
Git Literature Knowledge Layer
    canonical sources and evidence
            ↓
01 - Literature & Physics
    curated deep analysis / scientific evidence review
            ↓
00 - Project Control
    consequential scientific governance
```

Подробные границы полномочий, маршрутизация и controlled bypasses определены в
[CHAT_BOOTSTRAPS](03_Protocols/CHAT_BOOTSTRAPS.md).

Основные приоритеты:

- энергетические схемы CEF-уровней и $B_l^m$;
- интенсивности INS-возбуждений и правила отбора;
- low-symmetry inverse-problem methodology;
- magnetic exchange;
- structure–CEF relations;
- используемые программные пакеты.


## Текущий roadmap

```text
Stage 00C
scientific re-baselining
        ↓
Stage 02R
independent TAIPAN re-analysis
        ↓
Stage 03R
CEF landscape / identifiability
        ↓
Stage 03D
joint constrained inference
        ↓
Stage 05
independent magnetic validation
        ↓
later microscopic interpretation
```

Stage 03D M0/M1 design сохранён, но production execution не возобновляется
автоматически после Stage 00C.


## Научные ограничения текущего состояния

В настоящее время не установлены:

- уникальный полный набор $B_l^m$;
- уникальные CEF wavefunctions;
- окончательный CEF assignment особенности около 18.25 meV;
- существование CEF transitions около 6.45 и 27.90 meV;
- чистый Dy CEF origin структуры около 44.4 meV;
- величину magnetic Dy–Fe exchange field;
- microscopic exchange-charge description.

Актуальный список ограничений и открытых вопросов находится в
[PROJECT_STATE](00_Project/PROJECT_STATE.md).


## Методологические правила проекта

Численный output программы не становится научным фактом автоматически.

`reviewed` не означает `validated`.

Совпадение energies не доказывает правильность wavefunctions.

Любая таблица $B_l^m$ без operator convention, normalization, units и
coordinate frame считается неполной.

Любое существенное утверждение должно иметь поддающееся восстановлению происхождение.
