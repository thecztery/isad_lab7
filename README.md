# Steel Plates Faults — лабораторная работа №7

Проект посвящён первичному исследованию набора данных Steel Plates Faults из UCI Machine Learning Repository. Набор содержит характеристики дефектов стальных листов и семь бинарных признаков, обозначающих типы дефектов.

Источник данных: https://archive.ics.uci.edu/dataset/198/steel+plates+faults

## Структура проекта

- `data/` — исходные данные в формате CSV
- `notebooks/analysis.ipynb` — загрузка данных и первичный обзор структуры
- `.gitignore` — файлы и каталоги, исключённые из Git

## Запуск

Установить зависимости:

```bash
python -m pip install pandas jupyter
```

Открыть Jupyter Notebook:

```bash
jupyter notebook
```

Затем открыть `notebooks/analysis.ipynb` и выполнить ячейки сверху вниз.

## DVC

После создания Git-репозитория и клонирования его локально выполнить:

```bash
dvc init
dvc add data/raw_dataset.csv
git add .dvc .dvcignore data/raw_dataset.csv.dvc .gitignore
git commit -m "chore: initialize DVC and track dataset"
```

Файл данных не хранится непосредственно в Git, поскольку большие файлы данных увеличивают размер репозитория и делают историю версий громоздкой. DVC хранит в Git небольшой метафайл с информацией о версии данных, а сами данные помещает в отдельное хранилище.
