# Lead Prioritization with Time-Aware Validation

Проект решает задачу приоритизации обращений: для каждого обращения модель оценивает вероятность успешного целевого действия в течение пяти дней после назначения. Полученный `score` используется для ранжирования обращений внутри каждого дня.

## Ключевые особенности

- временная walk-forward валидация вместо случайного разбиения;
- защита от утечки: при построении признаков используются только события с `event_ts < assignment_ts`;
- feature engiповеденческие признаки из истории просмотров, поиска, добавлений в избранное, открытия чата и кликов по номеру;
- сравнение Logistic Regression и нескольких вариантов CatBoost;
- ограниченный подбор гиперпараметров с отдельной контрольной проверкой;
- полностью воспроизводимое создание `submission.csv`.

## Результат

Лучшей стала модель CatBoost с готовыми табличными и событийными признаками. После ограниченного подбора параметров средний **Daily Average Precision** на трёх временных фолдах составил около **0.7048**.

Выбранная конфигурация:

- `depth=6`;
- `l2_leaf_reg=12`;
- `random_strength=1.5`;
- итоговое число деревьев — `934`.

Подробный EDA, feature engineering, схема валидации, сравнение моделей и обоснование решений находятся в [`solution.ipynb`](solution.ipynb).

## Структура проекта

```text
.
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── events.csv
├── quickstart.ipynb       # базовое решение для точки отсчёта
├── solution.ipynb         # полный исследовательский и ML-пайплайн
├── sample_submission.csv  # шаблон и требуемый порядок lead_id
├── submission.csv         # воспроизведённые прогнозы финальной модели
└── requirements.txt       # зафиксированные версии зависимостей
```

## Запуск

Проект проверен на Python 3.11.

```bash
git clone https://github.com/Nkitocik/lead_prioritization_challenge.git
cd lead_prioritization_challenge
python -m venv .venv
```

Активация окружения в Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Установка зависимостей и запуск Jupyter:

```bash
pip install -r requirements.txt
jupyter notebook solution.ipynb
```

После выполнения всех ячеек `solution.ipynb` файл `submission.csv` создаётся заново. Файл `sample_submission.csv` должен находиться в корне проекта: он используется для проверки состава и порядка `lead_id`.

## Технологии

Python, pandas, NumPy, scikit-learn, CatBoost, Matplotlib и Jupyter.
