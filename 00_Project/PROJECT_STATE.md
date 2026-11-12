---
title: "DyFeO3 — Project State"
type: project_state
project_id: CEF-Dy
status: active
version: "5.2"
updated: 2026-11-12
review_status: working
---

# DyFeO3 — Project State

## Exploratory CEF checkpoint (2026-11-12)

The user-executed 10 K Cs15 search and downstream diagnostics are retained as an
**exploratory landscape study**, not as final CEF inference. No current candidate
is promoted to an accepted `B_l^m` set.

Key results:

- 56 retained candidates demonstrate substantial non-uniqueness of the present
  INS-only objective.
- Frozen M(H), g-tensor/wavefunction analysis and independent McPhase checks are
  useful discriminants, but do not validate a final family.
- The shortlisted D6/D7 representatives predict a strong low-energy CEF signal in
  BF-002 that is not seen in the frozen-background diagnostic. This is a material
  model mismatch, not yet a calibrated statistical exclusion.
- A simple uniform effective exchange term along b does not rescue that mismatch
  while preserving the 18–20 meV feature; exchange remains deferred.
- Literature CEF energies/Blm/magnetic observables are reserved primarily for
  post-fit validation, not inserted as hidden targets.

The next global search is **not authorized by this checkpoint**. First construct:
(1) a symmetry/single-ion constraint map and (2) a TAIPAN observability map.
Only then re-open PCM/effective-charge and bounded CrysFieldExplorer searches.
The current 56-candidate ensemble remains a diagnostic benchmark, not a privileged
search space.

Detailed strategy and stopping criteria:
[CEF_FIT_STRATEGY_REBASELINE_2026-11-12](../04_Results/ManuscriptCEF/CEF_FIT_STRATEGY_REBASELINE_2026-11-12.md).


## Science-first update (2026-10-12)

Issues #65–#67 выполнены на canonical input HEAD
`45fcf89f5a2571d534da6cf3f70018d3de620d7e` и имеют опубликованные
operational RESULT previews. Они ещё ожидают Project Control review;
`TASK SUCCEEDED` не эквивалентен принятой научной истине.

| Issue | Operational result | Консервативное текущее значение |
|---|---|---|
| #65 | `7b9cef1bc5af55c9aff41c62135bf82475d8f067a16d465a33e7c94561c86c64` | Наблюдаемой остаётся энергия 18.247178 ± 0.119021 meV. Q, corrected intensity, T, field/phase, linewidth и splitting остаются unknown. Статус — CEF candidate with magnetic caveat. |
| #66 | `b2ee572109390095ea1f5424a9f26e1290cd66cf2d88aa0256784dd5fd2c7749` | R7/R5/R3 — близкие, но не идентичные parameter states; это поддерживает weak/non-unique energy-only identifiability, но не доказывает отдельные optimizer basins или distinct physical families. |
| #67 | `481c09916d1d225e087f6843c2a3af8457420b696329a413c21ea83b36afeb88` | Новый primary full text не восстановлен; новых DyFeO3 claims не продвигать. |

Научная граница не изменилась: M03R LEVEL_2 established; LEVEL_3/LEVEL_4
absent; Stage03D suspended; exchange deferred; raw/holdout unauthorized;
Structure-A paused и production unauthorized; McStas/RESTRAX production
unauthorized; F004/~44.4 meV diagnostic/open assignment; 54–55 meV deferred.

## Принятый checkpoint Stage03R r2 (2026-09-16)

Актуальное состояние задано
[SCIENTIFIC_DECISION_TRAIL](../04_Results/Stage03R/STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001/SCIENTIFIC_DECISION_TRAIL.md)
и [CHECKPOINT.yaml](../04_Results/Stage03R/STAGE03R-R2-SCIENTIFIC-CHECKPOINT-MATERIALIZATION-001/CHECKPOINT.yaml).
[Checkpoint r1](../04_Results/Stage03R/STAGE03R-R1-CHECKPOINT-MATERIALIZATION-001/SCIENTIFIC_DECISION_TRAIL.md)
сохраняет предшествующую compatibility/Q/null-result историю без изменений.

Для области около 38 meV LEVEL_0 experimental coverage, LEVEL_1 fixed-window
null и LEVEL_2 experimental-observable sensitivity установлены. Point estimate
равен -9.263645033151e-05, standard error - 3.839081288474e-05, zero-signal
expected one-sided 95% sensitivity - 6.314726781508e-05. Эта sensitivity не
является physical upper limit или автоматическим model-rejection threshold.

`CS15-HIST-B2-MINI-001` является historical exploratory probe ensemble.
R3/R5/R7 не являются current/preferred candidates, posterior ensemble или
representative allowed parameter-space population. Forward comparison BLOCKED:
LEVEL_3/LEVEL_4 не установлены, поскольку experiment-specific TAIPAN
resolution/acceptance и cross-section-to-detector/monitor scale не закрыты.

TAIPAN HKL contract остаётся Pbnm identity; publication Pnma mapping и
single-ion Dy-site tensor transport зафиксированы в checkpoint. Structure-A
для этого не возобновляется. Stage03D suspended; exchange, 54-55 meV и
Structure-A deferred/paused; holdout unauthorized. McStas/RESTRAX production
не авторизована.

Запрос archived experiment-1296 instrument setup/log/SICS configuration в ANSTO
отправлен: `request_sent: true`, `status: awaiting_response`; архивный ответ не допущен. Если records недоступны, возможен отдельный
preregistered design assumption-transparent resolution sensitivity envelope.

> [!abstract] Назначение
> Этот файл содержит текущее научное состояние исследования кристаллического
> поля Dy3+ в DyFeO3.
>
> Здесь фиксируется прежде всего:
>
> - что непосредственно следует из эксперимента;
> - что получено обработкой экспериментальных данных;
> - какие физические назначения являются рабочими гипотезами;
> - какие модели рассматриваются и зачем;
> - какие выводы в настоящее время считаются установленными;
> - какие вопросы остаются открытыми.
>
> История исследования находится в
> [RESEARCH_LOGBOOK](../01_Logbook/RESEARCH_LOGBOOK.md),
> управление следующими действиями — в
> [PROJECT_CONTROL](PROJECT_CONTROL.md),
> экспериментальные свидетельства — в
> [EVIDENCE_REGISTER](EVIDENCE_REGISTER.yaml),
> а модельная иерархия — в
> [MODEL_REGISTER](MODEL_REGISTER.yaml).

> [!important] Экспериментальное свидетельство ≠ физическая интерпретация
> Экспериментальная спектральная особенность, её параметры после подгонки и её
> назначение конкретному CEF-переходу являются разными уровнями знания.
>
> Терминология проекта зафиксирована в
> [SCIENTIFIC_TERMINOLOGY](../03_Protocols/SCIENTIFIC_TERMINOLOGY.md).

<!-- AUTO:STATE_REENTRY:START -->
# Научное состояние за 60 секунд

**Научная задача.** Определить воспроизводимый и физически интерпретируемый эффективный гамильтониан кристаллического поля Dy3+ в DyFeO3, согласованный прежде всего с энергиями и интенсивностями INS-переходов, а затем проверенный независимыми магнитными наблюдаемыми.

**Текущий научный вопрос.** Какие выводы из опубликованных operational RESULT #65-#67 выдержат Project Control review и какой один bounded scientific successor оправдан, при сохранении unresolved TAIPAN resolution/acceptance и intensity-scale bridge?

**Stage03R.** [`STAGE03R-INFERENCE-SPEC`](../03_Protocols/STAGE03R_INFERENCE_SPEC_V1_0.md) и [`STAGE03R-IMPLEMENTATION-SPEC`](../03_Protocols/STAGE03R_IMPLEMENTATION_SPEC_V1_0.md) заморожены; implementation имеет статус `accepted`; Stage03R scientific execution не авторизована.

**Зачем выполняется Stage 02R.** Stage 02R формирует независимый от CEF-модели слой экспериментальных свидетельств до нового цикла физического назначения и CEF-моделирования. Это уменьшает риск замкнутого анализа, при котором ожидаемые энергии или предсказания модели одновременно задают искомые признаки и служат основанием для проверки той же модели.

**Что непосредственно поддерживают экспериментальные данные.** В B-001 из 75 пригодных энергетических сканов 57 использованы для поиска, а 18 заранее отнесены к отложенной выборке. Замороженный каталог содержит восемь monitor_controlled BF с Tier-1; Tier-2 и межрежимной повторяемости положения нет. Один скан для поиска (`discovery`) исключён по замороженному численному правилу nuisance_field_fit_failure без повторного расчёта и замещения. Для accepted 21-scan population около 38 meV установлен fixed-window null (LEVEL_1) и zero-signal expected one-sided 95% sensitivity 6.314726781508e-05 в native normalized count-rate/excess units (LEVEL_2).

**Что является физической интерпретацией.** BF-ID являются алгоритмическими кластерами воспроизводимости, а не физическими назначениями. B-001 не устанавливает число различных возбуждений и не выполняет CEF-назначение. Legacy-идентификаторы F002/F004 принадлежат прежнему слою анализа; их связь с BF-* не установлена. LEVEL_2 sensitivity не является physical upper limit или автоматическим model-rejection threshold. R3/R5/R7 являются historical exploratory probes, а не current/preferred model ensemble. Operational RESULT #65 сохранил 18.247178 ± 0.119021 meV как local-CEF candidate with magnetic caveat: Q, corrected intensity, temperature, field/phase, linewidth и splitting остаются unknown. SUCCEEDED не означает ACCEPTED scientific truth.

**Что показывает текущая модельная картина.** Formal-charge PCM и M0/M1 сохраняются как ограниченные структурно мотивированные модельные семейства. Пятнадцатипараметрическая обратная CEF-задача при подгонке только по энергиям существенно недоопределена. Quantitative model-to-TAIPAN bridge (LEVEL_3) не установлен: требуются experiment-specific resolution/acceptance и cross-section-to-detector/monitor scale. Operational RESULT #66 описывает R7/R5/R3 как близкие, но не идентичные parameter states и поддерживает weak/non-unique energy-only identifiability; отдельные optimizer basins не доказаны. Stage03D suspended; McStas/RESTRAX production не авторизована.

**Результат B-001.**
- Каталог: `8` BF-записей; все относятся к `monitor_controlled`; `8` Tier-1, `0` Tier-2; межрежимная повторяемость положения -- `0`.
- Отложенная выборка: `18` сканов; детекторные данные не использовались на поисковом этапе.
- Численная оговорка: `1` скан для поиска (`discovery`) исключён по правилу `nuisance_field_fit_failure` без повторного расчёта и замещения.
- BF-ID обозначают алгоритмические кластеры воспроизводимости; они не устанавливают число различных физических возбуждений; CEF-назначение не выполнялось.

**Основные неопределённости.**
- Operational RESULT #65-#67 опубликованы, но ещё не являются принятой научной истиной до Project Control review.
- Не установлен уникальный полный 15-параметрический CEF-гамильтониан и соответствующие волновые функции.
- Окончательное CEF-назначение особенности около 18.25 meV не подтверждено интенсивностями и другими независимыми наблюдаемыми.
- Provenance исторических энергий прослежен до Schuchert et al. 1969; полная постраничная проверка Schuchert недоступна. Это не прямые экспериментальные constraints проекта; природа особенности около 44.4 meV остаётся открытой.
- Не установлена эпистемическая связь legacy-идентификаторов F002/F004 с новым каталогом BF-*.
- Перекрывающиеся BF-интервалы не разрешены на отдельные физические линии; Tier-2 отсутствует, один скан для поиска исключён численно, а отказы отдельных окон ограничивают выводы об устойчивости B-001.
- Не определены окончательная систематическая неопределённость энергетической шкалы и модель разрешения TAS; достаточность CEF-only описания низкотемпературных данных не установлена.
- Не установлены experiment-specific TAIPAN resolution/acceptance, intensity-scale bridge и physical nonnegative signal upper limit около 38 meV.

**Текущий этап.** `M03R` (`LEVEL_2_established_LEVEL_3_blocked`): Stage03R - compatibility и sensitivity bridge

**Следующий шаг.** `review_science_first_results_and_continue_boundedly`: Провести Project Control review опубликованных operational RESULT #65-#67 и выбрать не более одного обоснованного bounded scientific successor для каждой независимой ветви. Параллельно сохраняется ожидание архивных experiment-1296 setup/log/SICS records; McStas/RESTRAX production не авторизована.

**Не следует предполагать.**
- Восемь BF-ID соответствуют восьми различным физическим возбуждениям.
- Любая BF-запись уже сопоставлена с legacy-идентификатором F002 или F004.
- Особенность около 18.25 meV уже окончательно доказана как CEF-переход Dy3+.
- Энергии 6.45 и 27.90 meV являются результатами слепого обнаружения или подтверждёнными CEF-уровнями.
- F002 и F004 являются индексами кристаллографических отражений.
- Особенность около 44.4 meV является чистым локализованным Dy CEF-переходом.
- Один energy-only optimum определяет физическую CEF-модель.
- Параметры effective-charge PCM являются непосредственно измеренными ионными зарядами.
- Magnetic exchange уже включён в текущий CEF baseline.
- Exchange-charge model Малкина является активной моделью текущего цикла.
- LEVEL_2 sensitivity является physical upper limit или автоматическим model-rejection threshold.
- R3/R5/R7 являются current, preferred, posterior или representative allowed ensemble.
- SUPPORT_REGION является physical excitation energy.

**Происхождение B-001.** [Научное рецензирование B-001](../04_Results/Stage02R/W02-02R-B-001/SCIENTIFIC_REVIEW.md); [Замороженный каталог BF](../04_Results/Stage02R/W02-02R-B-001/blind_feature_catalogue.yaml); [Контрольная запись B-001](../02_Work_Checkpoints/W02-02R-B-001.md); [R-012](RESULT_REGISTER.yaml); [EV-007](EVIDENCE_REGISTER.yaml); [Активная замороженная спецификация C-001 v1.1](../03_Protocols/STAGE02R_T02R05_C001_V1_1_CONFIRMATORY_MODEL_PREPARATION_SPEC.md); [canonical commit `21506b7`](https://github.com/oregu93/cef-dy/commit/21506b7df9eb8dc4b340aa6e19eb720e07329e8d).
<!-- AUTO:STATE_REENTRY:END -->


# 1. Научная задача

Главная задача проекта — определить эффективный одноионный гамильтониан
кристаллического поля Dy3+ в DyFeO3, который:

1. воспроизводит экспериментально установленные CEF-related возбуждения;
2. описывает относительные INS-интенсивности и их зависимость от
   $\mathbf Q$ и температуры;
3. имеет явно зафиксированное операторное соглашение и систему координат;
4. даёт воспроизводимые уровни, волновые функции и матричные элементы;
5. допускает количественную оценку неопределённости и неоднозначности;
6. проверяется независимо через другие программные реализации;
7. в дальнейшем проверяется по $g$-тензору, $M(H)$,
   магнитной восприимчивости и, при наличии подходящих данных,
   теплоёмкости.

Финальным результатом проекта не должен быть просто один набор
$B_l^m$ с минимальным значением целевой функции.

Необходимо установить, какие свойства CEF действительно
идентифицируются имеющимися экспериментальными наблюдаемыми и насколько
единственна соответствующая физическая модель.


# 2. Физическая система

## 2.1. Dy3+

Для свободного иона Dy3+:

$$
4f^9,\qquad
{}^6H_{15/2},\qquad
J=\frac{15}{2},\qquad
g_J=\frac{4}{3}.
$$

Основной $J$-мультиплет содержит

$$
2J+1=16
$$

состояний.

В CEF-only модели, сохраняющей симметрию обращения времени,
они образуют восемь крамерсовских дублетов.

В магнитоупорядоченном DyFeO3 это утверждение нельзя автоматически
переносить на полный низкотемпературный гамильтониан:
эффективное магнитное обменное поле со стороны магнитной подсистемы
может дополнительно расщеплять и смешивать состояния Dy3+.

## 2.2. Кристаллическая структура

DyFeO3 является редкоземельным ортоферритом с орторомбической
перовскитоподобной структурой.

В проекте встречаются установки `Pbnm` и `Pnma`; при использовании
координат, направлений, локальных осей или параметров CEF конкретная
установка должна быть указана явно.

Локальная симметрия позиции Dy рассматривается как $C_s$.

### Собственная powder-XRD structural provenance

Восстановлена собственная лабораторная powder-XRD серия DyFeO3 на Rigaku
SmartLab. Подтверждены восемь уникальных ненулевых raw `.ras` acquisitions:
семь cryostat measurements основной May 2019 series и отдельный December 2019
standard-geometry follow-up.

Private byte/provenance authority материализована как
`EXP-XRD-DYFEO3-CAMPAIGN-001` в `oregu93/cef-dy-private`, commit
`c5286a0076d01ab4067655eff0102b31a7466a39`.

Восстановлены historical FullProf generations `nov19` и `mar21`.
Их наличие и lineage подтверждены, но они не являются окончательной
structural authority: historical refinements используют разные angular
domains и показывают недостаточно устойчивые O1/O2 coordinates и
thermal/nuisance treatment для безусловного использования в quantitative
structure-to-CEF inference.

Существующий low-temperature `ART-XRD4K-CIF-001` поэтому остаётся
reviewed historical structural candidate, а не final validated low-temperature
structure. Новый refinement в ходе provenance recovery не выполнялся.

Для этой симметрии эффективный CEF-гамильтониан основного
$J=15/2$ мультиплета в принятом проектном соглашении содержит
15 независимых параметров.


# 3. Экспериментальная основа

Основной собственный экспериментальный источник проекта —
INS-данные монокристалла DyFeO3, полученные на трёхосном
спектрометре TAIPAN.

Текущий архив относится к эксперименту `1296`.

## 3.1. Stage 02R A-001: разведочный аудит архива

Stage 02R `W02-02R-A-001` выполнил fresh CEF-blind reconnaissance raw
archive `EXP-TAIPAN-001`. После отдельного scientific review установлены
следующие archive/acquisition facts:

- 201 regular files, все читаемые `.dat`;
- zero exact-content duplicates;
- для данного archive эмпирически подтверждено
  `1 file = 1 logical scan`;
- обнаружена 21 deterministic structural format family;
- во всех 201 files раздельно присутствуют raw
  `detector`, `monitor`, `time`, `h`, `k`, `l`, `e`, `ei`, `vei`, `ef`;
- 103 acquisitions являются monitor-controlled,
  98 — time-controlled;
- записаны TAS angles `M1/M2`, `S1/S2`, `A1/A2` и дополнительные motors;
- `monochromator=PG`, `analyzer=PG`,
  `collimation=o-40-40-o` представлены во всём archive;
- обнаружены 2 lattice states и 4 UB matrices;
- proper acquisition timestamps покрывают период
  2023-08-29 — 2023-09-06;
- pre/post raw census подтвердил byte-identical source archive.

Canonical provenance:

```text
02_Work_Checkpoints/W02-02R-A-001.md
04_Results/Stage02R/W02-02R-A-001/
```

Эти результаты описывают структуру экспериментального archive и acquisition
metadata и не являются CEF interpretation.

A-001 намеренно не закрыл следующие semantics:

```text
mode=0
q
qh versus h
en versus e
filters / higher-order suppression
PG reflection / mosaic
sgl / sgu / stl / stu
PS_* / PA_*
```

Они должны оставаться unresolved до explicit verification в следующем
parser/inventory cycle.

Исторические quantities:

```text
7 761 measured points
основные low-temperature blocks около 3.4–3.5 K и 10 K
типичная fixed final energy около 14.87 meV
```

не повышаются автоматически до fresh Stage 02R facts только на основании
A-001 и должны проверяться последующими jobs.

Lattice, UB, scan geometry и другие instrument metadata должны
считываться из соответствующего acquisition block и не должны
задаваться единым жёстким набором для всего эксперимента.


Роль A-001 — установить состав и структурную неоднородность исходного архива,
не извлекая спектральные признаки и не выполняя физическое назначение.


## 3.2. Stage 02R A-002: канонический слой измерений

Stage 02R `W02-02R-A-002` построил reviewed production parser и canonical
acquisition representation этого archive.

Основные принятые результаты A-002:

- 201 raw files → 201 logical scans → 7 761 measured points;
- production parser покрывает все 21 reviewed structural format families;
- raw relation $e = E_i-E_f$ verified для 7 761 / 7 761 points по
  precision-based test, не использующему spectral assumptions;
- mapping `def_x=en` ↔ point-level `e` verified для всех 85 соответствующих
  scans;
- `h/k/l` acquisition semantics partially verified;
- `mode=0` и raw `q` остаются unresolved;
- подтверждены 103 monitor-controlled и 98 time-controlled scans;
- сохраняются 2 lattice states и 4 UB states;
- raw `detector`, `monitor`, `time` сохраняются отдельно;
- normalization, acquisition/instrument-block inference, resolution
  calculation, spectral feature discovery и CEF analysis не выполнялись.

Canonical provenance:

```text
02_Work_Checkpoints/W02-02R-A-002.md
04_Results/Stage02R/W02-02R-A-002/
00_Project/RESULT_REGISTER.yaml#R-010
```

Большой lossless auxiliary point artifact хранится вне Git и
идентифицируется logical external path, exact byte size и SHA-256.


Роль A-002 — преобразовать все поддержанные форматы в проверенное представление
файлов, сканов и точек измерения с сохранением исходных каналов и provenance.


## 3.3. Stage 02R A-003: совместимость режимов и конфигураций

Scientifically reviewed `W02-02R-A-003` классифицировал все 201 canonical
scans по frozen metadata-only rules:

- 46 recorded acquisition states — acquisition regimes, а не физические
  sample/instrument states;
- 1 recorded verified instrument-config class только по v1 vector
  `monochromator=PG`, `analyzer=PG`, `collimation=o-40-40-o`;
- 85 acquisition boundaries, но 0 verified normalization-relevant boundaries;
- 1 normalization epoch: verified normalization-relevant hardware
  reconfiguration boundary не обнаружена.

Из всех 20 100 unordered scan pairs: 10 094 cross-control-mode pairs имеют
статус `not_supported`, 10 006 same-control-mode pairs —
`conditionally_supported`; `supported: 0`, `unresolved: 0`.
Exact-key partition содержит две `conditionally_supported` группы:
103 monitor-controlled scans и 98 time-controlled scans; full clique audit
прошёл, 16/16 computational tests PASS, STOP_CONDITION соблюдён.

These groups are candidate shared-treatment classes based on available
recorded metadata. They are not numerical normalization parameters.
Numerical normalization не выполнялась. Critical unknown instrument metadata
остаются научно значимыми; один instrument-config ID не доказывает полную
физическую идентичность configuration. Scientific review основан на
reported checkpoint/results, без independent local artifact opening,
independent byte verification или raw reanalysis.

Canonical provenance:

```text
02_Work_Checkpoints/W02-02R-A-003.md
04_Results/Stage02R/W02-02R-A-003/
00_Project/RESULT_REGISTER.yaml#R-011
```

Полная pairwise table хранится вне Git; logical external path, exact byte
size и SHA-256 зафиксированы в A-003 `external_artifacts.yaml`.

Роль A-003 — определить по записанным метаданным, какие сканы допускают
совместное статистическое рассмотрение. Этот этап не выполнял численную
нормировку и не доказывал полной физической идентичности конфигураций.


## 3.4. Stage 02R B-001: рецензированный слепой каталог

W02-02R-B-001 и T-02R-04 завершены; научный результат имеет статус
`reviewed`, исход `accepted_with_limitations`. Из 75 допустимых сканов
метаданными до просмотра детектора выделены 57 discovery и 18 holdout.
Итог: 56 полных bootstrap-исходов B=2048 и одно окончательное численное
исключение без повторного расчёта и без замещения. Все 16 тестов PASS.

Каталог содержит восемь BF, все monitor-controlled Tier-1; Tier-2 и
межрежимной позиционной повторяемости нет. Перекрытия интервалов и отказы
подгонки отдельных окон ограничивают выводы: восемь BF не означают восемь
доказанных физических возбуждений. CEF-назначение не выполнялось.

Роль B-001 — сформировать до обращения к историческим энергиям и CEF-моделям
замороженный набор алгоритмически воспроизводимых областей локального избытка,
который может служить входом для отдельно спроектированного подтверждающего
анализа. BF-ID не являются номерами физических линий.

Канонические записи: R-012 и EV-007. Подробности и постоянное происхождение:
[научный обзор B-001](../04_Results/Stage02R/W02-02R-B-001/SCIENTIFIC_REVIEW.md),
[неизменяемый каталог](../04_Results/Stage02R/W02-02R-B-001/blind_feature_catalogue.yaml),
[контрольная запись](../02_Work_Checkpoints/W02-02R-B-001.md).

Спецификация `W02-02R-C-001 v1.1` для T-02R-05 научно-методологически
принята и заморожена. Она замещает v1 для любого будущего исполнения, но не
стирает его: v1 и диагностическое происхождение A1 сохраняются как
исторические записи.

Первый production execution v1.1 технически завершён, но его научный результат
сохраняет `scientific_result_status: correction_required`,
`canonical_result: false` и роль `diagnostic_noncanonical_execution`.
Corrected rerun завершён и принят по Decision A с
`scientific_result_status: accepted_with_limitations`; он является canonical
результатом C-001. Для CX-01 итоговая феноменология unresolved; CX-02/CX-03
численно неустойчивы и неоднозначны. Надёжные centroid/FWHM не установлены,
K>=2 splits не продвинуты, `resolution_status: resolution_not_established`.
C-002 и детекторный доступ ко всем 18 сканам отложенной выборки не авторизованы.

Canonical C-001 provenance:
[provenance_manifest.yaml](../04_Results/Stage02R/W02-02R-C-001-v1.1/provenance_manifest.yaml).

Диагностическое происхождение A1:
[W02-02R-C-001-A1](../02_Work_Checkpoints/W02-02R-C-001-A1.md).

Активная замороженная спецификация:
[W02-02R-C-001 v1.1](../03_Protocols/STAGE02R_T02R05_C001_V1_1_CONFIRMATORY_MODEL_PREPARATION_SPEC.md).

Историческая спецификация:
[W02-02R-C-001 v1](../03_Protocols/STAGE02R_T02R05_C001_CONFIRMATORY_MODEL_PREPARATION_SPEC.md).


# 4. Текущие экспериментальные свидетельства

В проекте существуют два разных слоя идентификаторов. `F002` и `F004` —
legacy-идентификаторы особенностей прежнего Stage 02/03 analysis. `BF-001`…
`BF-008` — новый нейтральный namespace алгоритмических кластеров B-001.
B-001 намеренно не выполнял исторического сопоставления энергий, поэтому
никакая связь `F002/F004 ↔ BF-*` в текущем состоянии не установлена.
Совпадение или перекрытие энергетических областей само по себе не создаёт
такого соответствия.

## 4.1. Спектральная особенность около 18.25 meV

На прежнем Stage 02 при слепом поиске спектральных особенностей была
выделена глобальная особенность с ID:

```text
F002
```

около $18.2$–$18.3~\mathrm{meV}$.

`F002` является автоматически присвоенным последовательным ID:

```text
feature #002
```

и не связан с кристаллографическим отражением `(002)`.

Последующий Stage 03A joint profile analysis дал рабочую оценку положения:

$$
E_{\mathrm{peak}}
\approx
18.25\pm0.12~\mathrm{meV}.
$$

Legacy machine-readable fit output:

```text
18.247178 ± 0.119021 meV
```

следует сохранять в соответствующем analysis artifact, но не использовать
как физически оправданную точность в основном научном тексте.

Текущая uncertainty включает statistical/profile-fit contribution и
разброс между протестированными локальными background models.
Финальная systematic uncertainty абсолютной energy calibration в эту
оценку не включена.

Текущий статус:

```yaml
origin_type: experiment_derived
review_status: reviewed
provenance_status: partial
```

Независимый повторный fit требуется до повышения результата до
`validated`.

## 4.2. Физическое назначение особенности около 18.25 meV

Рабочая гипотеза проекта:

> Особенность около $18.25~\mathrm{meV}$ связана с переходом между
> CEF-состояниями Dy3+.

Это назначение поддерживается энергетическим масштабом, предыдущими
CEF/PCM расчётами и устойчивостью самой спектральной особенности,
но пока не считается окончательно доказанным.

Для более сильного assignment необходима совместимость как минимум с:

- относительными INS-интенсивностями;
- $\mathbf Q$-зависимостью;
- температурной зависимостью;
- selection rules / transition matrix elements;
- общей CEF level scheme.

Поэтому в текущем тексте используется выражение:

**кандидат на CEF-переход около 18.25 meV**,

а не «установленный CEF level 18.25 meV».

## 4.3. Historical target energies 6.45 и 27.90 meV

Энергии

$$
6.45~\mathrm{meV}
\qquad\text{и}\qquad
27.90~\mathrm{meV}
$$

не были первоначально получены при слепом поиске спектральных особенностей
на Stage 02.

Они использовались в legacy B1/B2 energy-only assignment tracks как
заранее заданные candidate energies и в старом коде обозначались как
литературные priors.

Provenance lineage прослежен до Schuchert et al. 1969, но полная постраничная
проверка Schuchert остаётся недоступной. Независимое прямое подтверждение
6.447 meV / 52 cm^-1 и 27.896 meV / 225 cm^-1 не установлено.
Они имеют только historical/context role и исключены из baseline Stage03D
likelihood и ranking.

Историческое назначение 18.226 meV / 147 cm^-1 имеет независимое, но
модельно-зависимое оптическое corroboration LaForge: только external
consistency check, не второй likelihood term рядом с TAIPAN
18.247178 ± 0.119021 meV. TAIPAN остаётся operative experimental candidate;
окончательное Dy3+ CEF-назначение и тождество с 147 cm^-1 не установлены.
Совместное воспроизведение 52/147/225 cm^-1 не даёт модели преимущества.
Применим [Stage03D addendum](../03_Protocols/STAGE03D_HISTORICAL_ENERGY_ADMISSIBILITY_ADDENDUM_V1_0.md);
Stage03D не возобновлён.

Поэтому их статус:

```yaml
origin_type: literature
review_status: candidate
provenance_status: partial
```

Экспериментальные upper limits, вычисленные в окрестности этих энергий,
являются отдельными `experiment_derived` наблюдаемыми и не превращают
сами target energies в экспериментальные пики.

В текущем inference эти значения не используются как обязательные
экспериментальные уровни DyFeO3. Любой будущий conditional test этих
historical assignments требует отдельного admission/design contract.

## 4.4. Особенность около 44.4 meV

При прежнем слепом анализе TAIPAN также была выделена глобальная
спектральная особенность:

```text
F004
```

около

$$
44.4~\mathrm{meV}.
$$

`F004` означает `feature #004`, а не отражение `(004)`.

В legacy analyses использовались несколько близких численных оценок
положения этой структуры, поэтому до независимого повторного анализа
предпочтительно сообщать только:

$$
E_{\mathrm{feature}}\approx44.4~\mathrm{meV}.
$$

Особенность является экспериментально поддержанной, но её физическое
происхождение остаётся открытым.

Предыдущая $\mathbf Q$-зависимость и CEF diagnostics не дают достаточных
оснований использовать её как обязательный чистый локализованный
Dy3+ CEF-переход.

## 4.5. Энергетическое разрешение

Для elastic scan `104062` исторический fit дал:

$$
\mathrm{FWHM}_{\mathrm{elastic}}
\approx
0.894\pm0.025~\mathrm{meV}
$$

при $Q\approx2.26~\text{\AA}^{-1}$.

Это эмпирическая эффективная ширина конкретного измерения, а не полная
TAS resolution function.

Результат должен быть заново связан с исходным scan и fit artifact
в будущем TAIPAN audit.

## 4.6. Текущие физические гипотезы

Канонические статусы хранятся в
[HYPOTHESIS_REGISTER](HYPOTHESIS_REGISTER.yaml):

- `H-001` (`working`): особенность около 18.25 meV рассматривается как
  основной кандидат на CEF-переход Dy3+; назначение не установлено;
- `H-002` (`candidate`): различение вкладов O1/O2 в M1 может изменить
  волновые функции и картину INS-интенсивностей относительно M0;
- `H-003` (`candidate`): энергии 6.45 и/или 27.90 meV остаются историческими
  кандидатами с невосстановленным первичным литературным происхождением;
- `H-004` (`disfavored`): простое назначение особенности F004 одному чистому
  локализованному Dy3+ CEF-переходу неблагоприятно, но её микроскопическая
  природа остаётся открытой.

Ни одна из этих гипотез не повышается в статусе результатом B-001. Новый
каталог `BF-*` с ними пока не сопоставлен.


# 5. Обратная задача CEF

Для Dy-site с локальной симметрией $C_s$ общий эффективный CEF-гамильтониан
в проектном базисе содержит 15 независимых параметров:

$$
\hat H_{\mathrm{CEF}}
=
\sum_{l,m}
B_l^m \hat O_l^m,
\qquad
l=2,4,6.
$$

Предыдущие глобальные поиски показали, что подгонка только к нескольким
энергиям допускает существенно различные наборы $B_l^m$, схемы уровней
и волновые функции при близких значениях целевой функции.

Следовательно:

> Energy-only оптимизация является полезным exploratory инструментом,
> но не достаточным методом определения физической CEF-модели DyFeO3.

В дальнейшем энергетические и intensity observables должны
рассматриваться совместно.

При этом наличие формального численного optimum не следует
интерпретировать как доказательство идентифицируемости модели.


# 6. Текущая иерархия моделей

Канонический model register:

[MODEL_REGISTER](MODEL_REGISTER.yaml).

## 6.1. `MOD-PCM-FORMAL`

PCM с формальными ионными зарядами используется как простейший
структурно мотивированный electrostatic baseline.

Он отвечает на вопрос:

> Какой CEF предсказывает заданная локальная структура в простейшем
> ионно-электростатическом приближении?

В предыдущем расчёте первый возбуждённый уровень такого baseline
находился приблизительно около

$$
19.9~\mathrm{meV},
$$

что даёт правильный порядок энергетического масштаба относительно
особенности около $18.25~\mathrm{meV}$.

Этот результат не означает, что реальный CEF является чисто
электростатическим.

PCM не включает явным образом все short-range, covalent,
polarization и другие contributions к эффективному CEF.

## 6.2. `MOD-PCM-M0`

`M0` — uniform effective-charge-scaled full-cluster PCM.

Все внешние lattice charges масштабируются одним положительным
коэффициентом $s$.

При фиксированной структуре:

$$
\hat H_{\mathrm{CEF}}(s)
=
s\,\hat H_{\mathrm{CEF}}(1).
$$

Поэтому `M0` преимущественно меняет общий энергетический масштаб,
сохраняя eigenvectors и относительный single-ion transition fingerprint
исходной PCM.

Научное назначение `M0`:

> Проверить, достаточно ли одного общего масштаба исходного
> structural PCM.

`M0` является baseline/falsification model, а не полноценной моделью
уточнения CEF wavefunctions.

## 6.3. `MOD-PCM-M1`

`M1` — минимальное структурно мотивированное расширение `M0`,
в котором два кристаллографически неэквивалентных oxygen sites имеют
разные effective charge-scaling parameters:

$$
s_{\mathrm{O1}},
\qquad
s_{\mathrm{O2}}.
$$

Для сохранения нейтральности используется:

$$
s_{\mathrm{cat}}
=
\frac{s_{\mathrm{O1}}+2s_{\mathrm{O2}}}{3}.
$$

При

$$
s_{\mathrm{O1}}
=
s_{\mathrm{O2}}
$$

модель сводится к `M0`.

Научный вопрос `M1`:

> Достаточно ли минимального различия effective contributions двух
> неэквивалентных кислородных позиций, чтобы улучшить совместное
> описание CEF energies и INS intensity pattern относительно `M0`?

Даже успешный fit `M1` не означает, что найденные параметры являются
физическими ионными зарядами O1/O2 или однозначно определяют механизм
covalency, screening или overlap.

Текущий статус:

```yaml
status: suspended_pending_rebaseline
```

Математическая Stage 03D specification сохранена, но production fit
не запускается до формирования заново проверенного experimental
observation set.

## 6.4. `MOD-CEF-CS15`

Это общий phenomenological CEF-гамильтониан с 15 независимыми
параметрами $B_l^m$.

Его назначение:

> Определить семейства эффективных CEF-гамильтонианов, совместимых с
> экспериментальными наблюдаемыми без жёсткого предположения конкретной
> PCM parameterization.

В текущем проекте free 15D fit не рассматривается как подход
«найти один лучший набор параметров».

Он должен использоваться для:

- global landscape exploration;
- поиска семейств решений;
- анализа идентифицируемости;
- оценки uncertainty;
- сопоставления с более ограниченными structural models.

## 6.5. `MOD-CEF-EXCHANGE`

Следующий физический уровень:

$$
\hat H
=
\hat H_{\mathrm{CEF}}
+
\hat H_{\mathrm{ex}}.
$$

Он предназначен для описания воздействия магнитоупорядоченной
Fe-подсистемы на состояния Dy3+.

Magnetic exchange может менять:

- level splittings;
- wavefunctions;
- transition energies;
- INS intensities;
- магнитные observables.

Он не включён в текущий CEF baseline, чтобы не добавлять новую
неидентифицируемость до более надёжного определения CEF contribution.

## 6.6. Более глубокие модели происхождения CEF

Superposition model и exchange-charge model рассматриваются как
потенциальные последующие уровни structural/microscopic interpretation.

Exchange-charge model в смысле Малкина относится к short-range
ligand-overlap contributions в кристаллическое поле и не имеет
тождественного смысла с magnetic R–Fe exchange field.

На текущем этапе:

```yaml
MOD-SUPERPOSITION:
  status: deferred

MOD-ECM-MALKIN:
  status: deferred
  current_scope: conceptual_reference_only
```

Эти модели используются сейчас только для понимания физических
ограничений простой PCM; их разработка и fit не входят в текущий цикл.


# 7. Соглашения, критические для физической интерпретации

CEF parameters нельзя сравнивать или переносить между программами без
явного указания:

- operator convention;
- normalization;
- local coordinate frame;
- crystallographic setting;
- units.

Канонический внешний project basis для $C_s$ содержит:

$$
\begin{aligned}
& B_2^0,\ B_2^{-2},\ B_2^2,\\
& B_4^0,\ B_4^{-2},\ B_4^2,\ B_4^{-4},\ B_4^4,\\
& B_6^0,\ B_6^{-2},\ B_6^2,\ B_6^{-4},\ B_6^4,\ B_6^{-6},\ B_6^6.
\end{aligned}
$$

Legacy direct PCF/CFE basis использовал другой набор operator labels.
Простое переименование коэффициентов между этими системами запрещено.

Подробности transformation convention должны храниться не здесь, а в
специализированном protocol / `04 - Structure & Conventions`.


# 8. Что в настоящее время считается установленным

На текущем уровне evidence можно утверждать следующее.

1. Dy3+ в низкой локальной симметрии требует многопараметрического
   CEF-гамильтониана и строгого convention/frame bookkeeping.

2. B-001 сформировал замороженный каталог из восьми BF-записей: все относятся
   к режиму `monitor_controlled` и имеют Tier-1; Tier-2 и межрежимной
   повторяемости положения нет. Эти BF-ID являются алгоритмическими кластерами
   воспроизводимости, а не доказанными отдельными физическими возбуждениями.

3. В B-001 18 сканов были заранее выделены в отложенную выборку и не
   использовались для поиска признаков. Один скан для поиска (`discovery`)
   окончательно
   исключён по замороженному правилу `nuisance_field_fit_failure` без
   повторного расчёта и замещения.

4. В legacy-анализе собственных TAIPAN данных выделена воспроизводимая
   спектральная особенность
   около $18.2$–$18.3~\mathrm{meV}$ (`F002`).

5. Профильный анализ этой legacy-особенности даёт рабочее положение около
   **18.25 ± 0.12 meV**, однако полная systematic energy uncertainty ещё
   не установлена.

6. Особенность около $18.25~\mathrm{meV}$ является главным кандидатом
   проекта на CEF-переход Dy3+, но assignment ещё требует проверки
   интенсивностями и другими наблюдаемыми.

7. В legacy-анализе существует широкая спектральная особенность около
   $44.4~\mathrm{meV}$ (`F004`),
   происхождение которой остаётся открытым.

8. Энергии $6.45$ и $27.90~\mathrm{meV}$ не являются результатами слепого
   обнаружения
   текущего TAIPAN experiment и не должны использоваться как подтверждённые
   экспериментальные CEF-levels.

9. Energy-only 15D CEF inverse problem существенно недоопределена для
   имеющегося исторического набора constraints.

10. Formal-charge / uniformly scaled PCM полезна как structural baseline,
   но не является полной microscopic CEF model.

11. INS intensities несут принципиально важную информацию о wavefunctions
   и должны участвовать в следующем основном inference cycle.

12. Magnetic exchange и microscopic exchange-charge contributions являются
    физически отличными механизмами и должны вводиться раздельно.


# 9. Что пока не установлено

На текущем этапе не установлены:

1. число различных физических возбуждений, соответствующих восьми BF-ID;
2. CEF-принадлежность любой BF-записи;
3. эпистемическая связь legacy-идентификаторов `F002/F004` с каталогом `BF-*`;
4. уникальный полный набор CEF-параметров $B_l^m$;
5. уникальная CEF level scheme и волновые функции;
6. окончательное назначение особенности около $18.25~\mathrm{meV}$;
7. полная постраничная проверка Schuchert et al. 1969 и независимое прямое
   подтверждение исторических 6.447/27.896 meV; lineage уже прослежен;
8. физическая природа особенности около $44.4~\mathrm{meV}$;
9. полный экспериментальный absolute/relative intensity contract
   для будущего joint fit;
10. окончательная TAS resolution model и absolute energy-calibration
   systematic;
11. достаточность CEF-only описания низкотемпературных данных;
12. величина и направление magnetic Dy–Fe exchange field;
13. независимо проверенная финальная structural model Dy/O для CEF;
14. ансамбль статистически допустимых CEF-гамильтонианов;
15. независимая magnetic validation по $g$, $M(H)$,
    $\chi(T)$ и другим наблюдаемым.


# 10. Operational state и дальнейшая научная последовательность

Текущий milestone, immediate next step и active Work job не поддерживаются
вручную в этом разделе. Канонический структурированный источник operational
state — [PROJECT_METADATA](PROJECT_METADATA.yaml). Актуальное состояние
автоматически отображается в generated `60-second re-entry` в начале этого
документа и в [PROJECT_CONTROL](PROJECT_CONTROL.md).

Устойчивая дальнейшая научная последовательность:

```text
Stage 02R
    ↓
Stage 03R
    ↓
Stage 03D
    ↓
Stage 05
    ↓
later structural / microscopic interpretation
```


# 11. Канонические источники состояния

Текущее знание и его provenance распределены по следующим объектам:

- [EVIDENCE_REGISTER](EVIDENCE_REGISTER.yaml) —
  экспериментальные и внешние свидетельства;
- [RESULT_REGISTER](RESULT_REGISTER.yaml) —
  результаты выполненного анализа и вычислений;
- [HYPOTHESIS_REGISTER](HYPOTHESIS_REGISTER.yaml) —
  физические интерпретации, требующие проверки;
- [MODEL_REGISTER](MODEL_REGISTER.yaml) —
  модельная иерархия, назначение и ограничения моделей;
- [DECISION_REGISTER](DECISION_REGISTER.yaml) —
  принятые методологические решения;
- [PROJECT_CONTROL](PROJECT_CONTROL.md) —
  roadmap и текущие задачи;
- [SCIENTIFIC_TERMINOLOGY](../03_Protocols/SCIENTIFIC_TERMINOLOGY.md) —
  каноническая научная терминология;
- [RESEARCH_LOGBOOK](../01_Logbook/RESEARCH_LOGBOOK.md) —
  хронология исследования;
- `02_Work_Checkpoints/` —
  воспроизводимые вычислительные checkpoints;
- `Archive/legacy/` —
  архив предыдущих состояний и historical provenance.
