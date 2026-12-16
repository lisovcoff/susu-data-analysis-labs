# Сбор, анализ и предобработка данных в машинном обучении

**Иноземцев Сергей Викторович · ЕТ-216**
Преподаватель: Гончаров Никита Сергеевич.

| Работа | Ноутбук | Содержание |
|---|---|---|
| [Лабораторная 2](lab2/README.md) | [lab2.ipynb](lab2/lab2.ipynb) | NumPy, статистика, Pandas и анализ заказов |
| [Лабораторная 3](lab3/README.md) | [lab3.ipynb](lab3/lab3.ipynb) | Визуализация и разведочный анализ |
| [Лабораторная 4](lab4/README.md) | [lab4.ipynb](lab4/lab4.ipynb) | Нормальность и t-тесты Уэлча |
| [Лабораторная 5](lab5/README.md) | [lab5.ipynb](lab5/lab5.ipynb) | Масштабирование, кодирование, ColumnTransformer, выборки и пропуски |
| [Лабораторная 6](lab6/README.md) | [lab6.ipynb](lab6/lab6.ipynb) | Лемматизация, биграммы и TF-IDF |
| [Лабораторная 7](lab7/README.md) | [lab7.ipynb](lab7/lab7.ipynb) | Чанки, эмбеддинги, расстояния и PCA |
| [Лабораторная 8](lab8/README.md) | [pca_research.ipynb](lab8/pca_research.ipynb) | PCA, восстановление изображений и шум |
| [Лабораторная 9](lab9/README.md) | [image_eda.ipynb](lab9/image_eda.ipynb) | EDA изображений, хеши и COCO |
| [Лабораторная 10](lab10/README.md) | [journal_eda.ipynb](lab10/journal_eda.ipynb) | Электронные журналы, качество данных и сравнение успеваемости |


## Запуск

Для лабораторной 10 перед запуском скачайте и распакуйте [исходные журналы по инструкции в README](lab10/README.md#запуск). Готовые графики и расчёты можно посмотреть прямо в [ноутбуке](lab10/journal_eda.ipynb).

Создать окружение вне репозитория и установить библиотеки:

```bash
python -m venv ../susu-labs-env
../susu-labs-env/bin/python -m pip install -r requirements.txt
../susu-labs-env/bin/python -m jupyter lab
```

В Windows вместо `bin/python` используется `Scripts/python.exe`. Выбрать ядро созданной среды, открыть нужный ноутбук и выполнить **Restart Kernel and Run All Cells**. Чтение таблиц поддерживает запуск из корня репозитория и из папки соответствующей лабораторной.

