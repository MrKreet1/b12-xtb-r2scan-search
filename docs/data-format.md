# Данные в репозитории

Что лежит в папках `starts/`, `jobs/` и `results/`, как устроены имена расчётов и что означает каждая колонка итоговых таблиц. Нужен тому, кто хочет прочитать результаты или обработать их своим скриптом.

## Структура папок

```text
pipeline.py                 все шаги расчёта
run_jobs.sh                 запуск ORCA для папки с входными файлами
settings.json               настройки
template_goat_explore.inp   отдельная заготовка входного файла, в расчёте не участвует
starts/                     52 стартовые геометрии
jobs/
  01_xtb/mult_1/            этап поиска, синглет
  01_xtb/mult_3/            этап поиска, триплет
  02_r2scan/                уточнение r2SCAN-3c
  03_numfreq/               частоты
results/
  01_xtb_xyz/               геометрии после этапа поиска
  02_r2scan_xyz/            геометрии после уточнения
  *.csv                     шесть таблиц
  calculation_report_ru.md, academic_report_ru.md    отчёты
plotly_charts/, seaborn_charts/, numfreq_charts/     скрипты графиков и готовые графики в out/
dispersion_style_charts/    заготовки рисунков с примерами данных
*.log                       журналы запусков
```

## Имена расчётов

Имя расчёта наращивается от этапа к этапу, поэтому по имени файла видно всю его историю.

| Этап | Вид имени | Пример |
|---|---|---|
| Старт | `<мотив>_d<d>` или `random_d<d>_<NNN>` | `double_ring_6_6_d1.90`, `random_d1.70_010` |
| Поиск | `<старт>_m<M>` | `double_ring_6_6_d1.90_m1` |
| Уточнение | `<старт>_m<M>_r2scan` | `double_ring_6_6_d1.90_m1_r2scan` |
| Частоты | `<старт>_m<M>_r2scan_numfreq` | `double_ring_6_6_d1.90_m1_r2scan_numfreq` |

`<мотив>` принимает значения `ring12`, `double_ring_6_6`, `zigzag_chain12`; `<d>` записано в ангстремах с двумя знаками; `<NNN>` нумерует случайные старты от `001` до `010`; `<M>` обозначает мультиплетность, 1 или 3.

## Файлы по папкам

| Папка | Файлы | Кто создаёт |
|---|---|---|
| `starts/` | `<старт>.xyz`, во второй строке мотив и `d` | `pipeline.py make-starts` |
| `jobs/01_xtb/mult_<M>/` | `<имя>.inp` | `make-xtb-inputs` |
| `jobs/02_r2scan/` | `<имя>.inp` | `make-dft-inputs` |
| `jobs/03_numfreq/` | `<имя>.inp` | `make-numfreq-inputs` |
| те же три папки | `<имя>.out` и служебные файлы ORCA | ORCA через `run_jobs.sh` |
| `results/01_xtb_xyz/` | `<имя>.xyz`, последняя геометрия из выходного файла | `rank-xtb` |
| `results/02_r2scan_xyz/` | `<имя>.xyz`, то же для уточнения | `make-numfreq-inputs`, `final-report` |

Входные файлы ссылаются на геометрию относительным путём, например `../../results/01_xtb_xyz/double_ring_6_6_d1.90_m1.xyz`. При переносе входного файла в другое место ссылка перестанет работать.

Файлы XYZ в `results/` пишет `pipeline.py`: 12 атомов, во второй строке имя расчёта, координаты в ангстремах. Геометрия записывается для любого расчёта, в выводе которого есть координаты, сошёлся он или нет. Пригодность расчёта нужно смотреть по таблицам.

Что ORCA оставляет рядом с каждым входным файлом:

| Файл | Что внутри | Где есть |
|---|---|---|
| `<имя>.out` | полный вывод программы | все этапы |
| `<имя>.xyz`, `<имя>_trj.xyz` | итоговая геометрия и все шаги оптимизации | поиск и уточнение |
| `<имя>.engrad` | энергия и градиент последнего шага | все этапы |
| `<имя>.hess` | гессиан, частоты, нормальные моды | частоты |
| `<имя>.gbw` | волновая функция, двоичный | все этапы |
| `<имя>.densities`, `<имя>.densitiesinfo` | матрицы плотности | уточнение и частоты |
| `<имя>.opt`, `<имя>.property.txt`, `<имя>.bibtex` | данные оптимизатора, свойства в текстовом виде, список литературы | по этапам |
| `<имя>.xtbrestart`, `<имя>.carthess` | служебные файлы `xtb` и оптимизатора | поиск |

У трёх расчётов этапа поиска, завершившихся ошибкой, остались временные файлы: `*.tmp`, `*.bas0` … `*.bas5`, `*.hostnames`, `*.xtberr`, `*_XTB.xyz`. В `jobs/01_xtb/mult_1/` лежат также `test_xtb_fix.out` и `test_xtb_fix2.out`, выходные файлы двух пробных запусков без входных файлов.

## Таблицы этапа поиска

Все три пишет команда `rank-xtb`.

В `results/xtb_ranked_all.csv` по строке на каждый выходной файл из `jobs/01_xtb/`, по возрастанию энергии; расчёты без энергии стоят в конце. Сейчас в таблице 106 строк: 104 расчёта основного набора и два пробных, `test_xtb_fix` и `test_xtb_fix2`.

| Колонка | Единицы | Откуда берётся |
|---|---|---|
| `job_name` | | имя выходного файла без расширения |
| `mult` | | число после `_m` в конце имени; у пробных запусков пусто |
| `energy_hartree` | Eh | последнее значение `FINAL SINGLE POINT ENERGY`; пусто, если значения нет |
| `normal_term` | `True`/`False` | в выводе есть `ORCA TERMINATED NORMALLY` |
| `opt_converged` | `True`/`False` | в выводе есть `THE OPTIMIZATION HAS CONVERGED` или `OPTIMIZATION RUN DONE` |
| `xyz_path` | | путь к геометрии в `results/01_xtb_xyz/`; пусто, если координат в выводе нет |

В `results/xtb_ranked_unique.csv` остаются структуры, прошедшие отбор и проверку на дубли. В `results/xtb_top_for_dft.csv` попадают первые строки той же таблицы, не больше `top_n_xtb_for_dft`. Сейчас обе таблицы совпадают, в каждой три строки.

| Колонка | Единицы | Откуда берётся |
|---|---|---|
| `rank` | | место по энергии среди уникальных структур, начиная с 1 |
| `job_name`, `mult` | | как в `xtb_ranked_all.csv` |
| `energy_hartree` | Eh | энергия GFN2-xTB |
| `xyz_path` | | путь к геометрии в `results/01_xtb_xyz/` |

## Таблицы уточнения и частот

В `results/final_dft_ranked.csv` записаны уникальные структуры после уточнения по возрастанию энергии. Колонки те же, что в `xtb_ranked_unique.csv`: `rank`, `job_name` (уже с окончанием `_r2scan`), `mult`, `energy_hartree` (энергия r2SCAN-3c, Eh), `xyz_path` (путь в `results/02_r2scan_xyz/`). Файл переписывают команды `make-numfreq-inputs` и `final-report`.

В `results/final_numfreq_report.csv` по строке на каждый выходной файл из `jobs/03_numfreq/`, по возрастанию энергии уточнения. Пишет команда `final-report`.

| Колонка | Единицы | Откуда берётся |
|---|---|---|
| `job_name` | | имя расчёта без окончания `_numfreq` |
| `mult` | | из `final_dft_ranked.csv` |
| `dft_energy_hartree` | Eh | энергия после оптимизации r2SCAN-3c |
| `numfreq_energy_hartree` | Eh | последнее значение `FINAL SINGLE POINT ENERGY` в выходном файле расчёта частот |
| `normal_term` | `True`/`False` | расчёт частот завершился нормально |
| `n_freqs_parsed` | | сколько чисел скрипт принял за частоты |
| `min_freq_cm1` | см⁻¹ | наименьшее из этих чисел |
| `n_imag_strict` | | сколько из них меньше `0.0` |
| `n_imag_significant` | | сколько из них меньше порога `imag_threshold_significant_cm1`, сейчас `-20.0` |
| `status` | | `OK_NO_IMAG` при `n_imag_strict = 0`; `TINY_NEG_ONLY` при `n_imag_strict > 0` и `n_imag_significant = 0`; `REJECT_IMAG` при `n_imag_significant > 0`; `NO_FREQS_PARSED`, если чисел не найдено |
| `xyz_path` | | путь к геометрии в `results/02_r2scan_xyz/` |

В `results/final_good_no_imag.csv` остаются только строки со статусом `OK_NO_IMAG`, по возрастанию энергии: `rank`, `job_name`, `mult`, `dft_energy_hartree`, `min_freq_cm1`, `status`, `xyz_path`.

### Как читаются частоты

Скрипт не выделяет раздел `VIBRATIONAL FREQUENCIES`, а берёт из выходного файла каждое число, после которого стоит `cm`. Из этого следует:

- `n_freqs_parsed = 38`, а не 36. В счёт попадают 36 строк раздела частот (шесть нулевых мод и 30 колебательных) и ещё две строки вывода: `Cut-Off Frequency ... 1.00 cm^-1` и `reference frequency of 100.0 cm-1`;
- `min_freq_cm1 = 0.0` у структуры без мнимых частот показывает нулевую моду, а не наименьшее колебание. Наименьшие колебательные частоты по выходным файлам: 272.26 см⁻¹ у `double_ring_6_6_d1.90_m1_r2scan` и 59.11 см⁻¹ у `ring12_d1.70_m1_r2scan`;
- на счётчики `n_imag_strict` и `n_imag_significant` лишние строки не влияют: оба числа в них положительные.

Частоты без этих оговорок есть в `numfreq_charts/out/parsed_numfreq_modes.csv`. Эту таблицу пишет `numfreq_charts/generate_charts.py` и читает только раздел `VIBRATIONAL FREQUENCIES`: 36 строк на структуру, всего 108.

| Колонка | Значение |
|---|---|
| `structure_order` | порядок структуры по энергии расчёта частот |
| `job_name`, `mult`, `status`, `numfreq_energy_hartree`, `min_freq_cm1`, `n_imag_strict`, `normal_term` | перенесены из `final_numfreq_report.csv` |
| `short_label`, `motif_label`, `structure_color` | подписи и цвет для графиков |
| `seed_distance_ang` | `d` из имени расчёта, Å |
| `mode_index` | номер моды в выводе ORCA, от 0 до 35 |
| `mode_number` | `mode_index + 1` |
| `frequency_cm1` | частота, см⁻¹ |
| `mode_class` | `imaginary` при частоте меньше 0, `zero` при модуле не больше 1.0, иначе `real` |

## Журналы

| Файл | Что внутри |
|---|---|
| `xtb_master.log`, `dft_master.log`, `freq_master.log` | журналы `run_jobs.sh` по этапам. Строки с отметкой времени: `START`, `[RUN i/N]`, `[DONE i/N]`, `[SKIP i/N]`, `[FAIL i/N] ... rc=<код>`, `FINISH ... fail=<0 или 1>`. Новые запуски дописываются в конец |
| `xtb_screen.log`, `dft_screen.log`, `freq_screen.log` | то, что скрипт печатал на экран при последнем запуске этапа |
| `xtb.log` | сообщение ORCA об ошибке из раннего неудачного запуска |

В `xtb_master.log` записаны четыре запуска: первые два целиком неудачные, третий рабочий, четвёртый повторный, в нём готовые расчёты пропущены.

## Графики

`plotly_charts/out/index.html`, `seaborn_charts/out/index.html` и `numfreq_charts/out/index.html` открываются в браузере и собирают готовые графики своей папки. Они строятся из таблиц `results/*.csv` и выходных файлов `jobs/03_numfreq/`; какие именно файлы читает каждый скрипт, написано в файле `README.md` его папки. `dispersion_style_charts/` с расчётом не связан: рисунки там строятся из примеров в `dispersion_style_charts/examples/`.
