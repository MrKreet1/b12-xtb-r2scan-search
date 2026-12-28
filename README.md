<div align="center">

# Поиск структур кластера B12: GFN2-xTB, r2SCAN-3c и NumFreq в ORCA 6.1

![ORCA 6.1](https://img.shields.io/badge/ORCA-6.1-1f6feb?style=flat-square) ![GFN2-xTB](https://img.shields.io/badge/GFN2--xTB-8250df?style=flat-square) ![r2SCAN-3c](https://img.shields.io/badge/r2SCAN--3c-8250df?style=flat-square) ![NumFreq](https://img.shields.io/badge/NumFreq-8250df?style=flat-square) ![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

[Документация](#документация) · [Результаты](#результаты) · [Что в репозитории](#что-в-репозитории) · [Настройки](#настройки) · [Как повторить](#как-повторить)

</div>

Скрипты и результаты поиска низкоэнергетических структур нейтрального кластера B12. Расчёт идёт в несколько этапов: набор стартовых геометрий оптимизируется на `GFN2-xTB`, из сошедшихся структур отбираются уникальные минимумы, они переоптимизируются на `r2SCAN-3c` и проверяются расчётом частот `NumFreq`.

Самой стабильной в исследованной выборке оказалась синглетная структура из двух колец `double_ring_6_6` с энергией `-297.805239027148 Eh`. Мнимых частот у неё нет.

## Документация

| Документ | О чём |
|---|---|
| [Методика расчёта](docs/methodology.md) | Три этапа расчёта, стартовые геометрии, правила отбора и проверка минимума |
| [Настройки](docs/configuration.md) | Все ключи settings.json: значение, кто читает, что меняет |
| [Данные в репозитории](docs/data-format.md) | Имена расчётов, файлы по этапам и колонки итоговых таблиц |
| [Как повторить расчёт](docs/reproduce.md) | Порядок команд, работа run_jobs.sh, время счёта и сверка результата |
| [Большой итоговый отчет по расчетам кластера B12](results/calculation_report_ru.md) | Расчётный отчёт с таблицами по каждому этапу |
| [Академический отчет по расчетам кластера B12](results/academic_report_ru.md) | Академический отчёт с графиками |

## Результаты

| Ранг | Структура | Мультиплетность | Энергия DFT, Eh | ΔE, кДж/моль | Мин. частота, см^-1 | Статус |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | `double_ring_6_6_d1.90_m1_r2scan` | 1 | -297.805239027148 | 0.00 | 0.0 | `OK_NO_IMAG` |
| 2 | `ring12_d1.70_m1_r2scan` | 1 | -297.564484568076 | 632.10 | 0.0 | `OK_NO_IMAG` |
| 3 | `zigzag_chain12_d1.50_m3_r2scan` | 3 | -297.451682484110 | 928.26 | -2022.99 | `REJECT_IMAG` |

Значение `0.0` в столбце «Мин. частота» у структур без мнимых частот относится к нулевой моде, а не к наименьшему колебанию: так `pipeline.py` разбирает вывод ORCA. Подробности в [описании данных](docs/data-format.md).

Стартовых геометрий 52: 12 регулярных (`ring12`, `double_ring_6_6`, `zigzag_chain12` при четырёх расстояниях) и 40 случайных. Для двух мультиплетностей это 104 расчёта xTB. Нормально завершился 101, оптимизация сошлась в 16. После удаления дублей до DFT дошли 3 структуры, частотную проверку прошли 2. У триплета `zigzag_chain12` 6 мнимых частот, в итоговый список он не попал.

Подробности:

- [results/calculation_report_ru.md](results/calculation_report_ru.md): расчётный отчёт с таблицами по каждому этапу.
- [results/academic_report_ru.md](results/academic_report_ru.md): академический отчёт с графиками.
- [results/final_good_no_imag.csv](results/final_good_no_imag.csv): структуры без мнимых частот.
- [results/final_numfreq_report.csv](results/final_numfreq_report.csv) и [results/final_dft_ranked.csv](results/final_dft_ranked.csv): частоты и энергии всех трёх структур.
- Графики: [plotly_charts/out/index.html](plotly_charts/out/index.html), [seaborn_charts/out/index.html](seaborn_charts/out/index.html), [numfreq_charts/out/index.html](numfreq_charts/out/index.html).

## Что в репозитории

| Путь | Что внутри |
| --- | --- |
| `pipeline.py` | Все шаги расчёта: стартовые геометрии, входные файлы ORCA, ранжирование, итоговые таблицы |
| `run_jobs.sh` | Запускает все `.inp` из указанной папки |
| `settings.json` | Настройки расчёта и путь к ORCA |
| `starts/` | Стартовые геометрии |
| `jobs/01_xtb/`, `jobs/02_r2scan/`, `jobs/03_numfreq/` | Входные и выходные файлы ORCA по этапам |
| `results/` | Итоговые таблицы, геометрии после xTB и DFT, два отчёта |
| `plotly_charts/`, `seaborn_charts/`, `numfreq_charts/` | Скрипты графиков и результат их работы в `out/` |
| `dispersion_style_charts/` | Заготовки рисунков в стиле дисперсионных кривых с примерами данных |
| `template_goat_explore.inp` | Шаблон для ручного запуска GOAT-EXPLORE, в основной схеме не используется |
| `*.log` | Журналы запусков |

## Настройки

Всё задаётся в [settings.json](settings.json):

| Параметр | Значение |
| --- | --- |
| `orca_path` | Путь к исполняемому файлу ORCA |
| `charge`, `n_atoms` | `0`, `12` |
| `multiplicities` | `1`, `3` |
| `seed_distances_ang` | `1.5`, `1.7`, `1.9`, `2.1 A` |
| `n_random_starts_per_distance` | `10` |
| `xtb_method` | `GFN2-xTB`, во входном файле `GFN2-xTB TightSCF TightOpt` |
| `dft_method` | `r2SCAN-3c`, оптимизация `r2SCAN-3c TightSCF TightOpt`, частоты `r2SCAN-3c TightSCF NumFreq` |
| `top_n_xtb_for_dft`, `top_n_dft_for_numfreq` | `10`, `5` |
| `imag_threshold_significant_cm1` | `-20.0 см^-1` |

## Как повторить

Нужны Linux, ORCA 6.1 и Python 3. ORCA в репозиторий не входит, путь к ней укажите в `orca_path`, например `/opt/orca/orca`. Расчёты выполнялись на 8 CPU и 24 GB RAM.

```bash
chmod +x run_jobs.sh

python3 pipeline.py make-starts
python3 pipeline.py make-xtb-inputs
./run_jobs.sh jobs/01_xtb

python3 pipeline.py rank-xtb
python3 pipeline.py make-dft-inputs
./run_jobs.sh jobs/02_r2scan

python3 pipeline.py make-numfreq-inputs
./run_jobs.sh jobs/03_numfreq

python3 pipeline.py final-report
```

У `run_jobs.sh` есть два необязательных аргумента: число одновременных задач и имя журнала. Расчёты xTB занимают по одному ядру, их можно запускать по восемь:

```bash
./run_jobs.sh jobs/01_xtb 8 xtb_master.log
```

Завершённые расчёты при повторном запуске пропускаются.

`rank-xtb` пишет `results/xtb_ranked_all.csv`, `results/xtb_ranked_unique.csv` и `results/xtb_top_for_dft.csv`. Дубли определяются по отсортированным попарным расстояниям между атомами. `final-report` пишет `results/final_dft_ranked.csv`, `results/final_numfreq_report.csv` и `results/final_good_no_imag.csv`.

Графики перестраиваются отдельно, для них нужны `pandas`, `plotly`, `matplotlib` и `seaborn`:

```bash
python plotly_charts/generate_charts.py
python seaborn_charts/generate_charts.py
python numfreq_charts/generate_charts.py
```

## Примечания

- В `final_numfreq_report.csv` два счётчика мнимых частот: `n_imag_strict` считает частоты `< 0.0 cm^-1`, `n_imag_significant` считает частоты ниже `imag_threshold_significant_cm1`. В `final_good_no_imag.csv` попадают только структуры с `n_imag_strict == 0`.
- В `results/xtb_ranked_all.csv` есть две технические записи `test_xtb_fix` и `test_xtb_fix2`. Основной набор состоит из `104` расчётов xTB.
- Если у лучших структур появились мнимые частоты, в итог их брать нельзя. Нужно перезапустить `r2SCAN-3c TightOpt` или исказить геометрию вдоль мнимой моды и оптимизировать заново.
- Результат относится к этому набору стартов, мультиплетностям `1` и `3` и уровню теории `r2SCAN-3c`.
