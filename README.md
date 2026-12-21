# Препораки на филмови со Apache Spark ALS (MovieLens 100k)

Втора домашна задача: систем за препораки на филмови со алгоритмот **Alternating Least Squares (ALS)** од Spark MLlib, врз податочното множество [MovieLens 100k](https://grouplens.org/datasets/movielens/100k/). Како бонус, резултатите се споредени со алгоритмите од библиотеката [Surprise](https://surpriselib.com/).

## Структура

```
hw_2/
├── data/ml-100k/          # податочното множество (се симнува, види подолу)
├── notebooks/
│   ├── eda.ipynb          # 1. анализа на податоците
│   ├── spark_als.ipynb    # 2. Spark ALS: евалуација и експерименти
│   └── surprise.ipynb     # 3. бонус: алгоритми од Surprise и споредба со Spark
├── results/               # графици (PNG) и табели (CSV) што ги создаваат notebook-ите
├── report/                # пишан документ
├── pyproject.toml         # зависности
└── uv.lock                # точни верзии на зависностите
```

## Барања

| | Верзија |
|---|---|
| Python | 3.12 |
| Java | 17 или понова (потребна за Spark 4) |
| [uv](https://docs.astral.sh/uv/) | за управување со околината |

Главни библиотеки: `pyspark 4.3`, `scikit-surprise 1.1.5`, `pandas 2`, `matplotlib`, `jupyter`.

Spark работи во локален режим (`local[*]`) и не бара посебна инсталација: доаѓа со пакетот `pyspark`.

## Инсталација

```bash
cd hw_2
uv sync
```

Ако Spark не ја најде Java, поставете `JAVA_HOME`:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)   # macOS
```

## Податоци

```bash
mkdir -p data && cd data
curl -O https://files.grouplens.org/datasets/movielens/ml-100k.zip
unzip ml-100k.zip
cd ..
```

Се користат `u.data` (100.000 оценки), `u.item` (наслови и жанрови) и готовите поделби `u1.base`/`u1.test` … `u5.base`/`u5.test` (5-fold кросвалидација, 80/20).

## Стартување

```bash
uv run jupyter lab
```

Notebook-ите се извршуваат **по овој редослед**, затоа што `surprise.ipynb` ги чита резултатите од `spark_als.ipynb`:

| Notebook | Содржина | Време* |
|---|---|---|
| `eda.ipynb` | Статистики, распределби, долга опашка, жанрови, проверка на поделбите, Spark SQL | ~30 s |
| `spark_als.ipynb` | Baseline модели, ALS, експерименти со `rank`, `regParam` и `maxIter`, вгнездена кросвалидација (`CrossValidator`), implicit ALS, препораки, слични филмови, скалабилност | ~10 min |
| `surprise.ipynb` | 11 алгоритми од Surprise, `GridSearchCV` за SVD, споредба со Spark ALS | ~3 min |

\* Измерено на MacBook Air со 10 јадра и 16 GB RAM.

Последната ќелија во `spark_als.ipynb` ја рестартира Spark сесијата со различен број јадра. Ако потоа сакате повторно да извршувате ќелии, почнете од првата.

## Евалуација

- **Поделби:** u1–u5 (5 fold-а), исти за Spark и Surprise.
- **Предвидување на оценки:** RMSE и MAE.
- **Top-10 препораки:** Precision@10, Recall@10, NDCG@10, MAP@10 и покриеност на каталогот. Релевантен филм е оној со оценка ≥ 4 во тест множеството. Филмовите што корисникот веќе ги оценил се исклучени од препораките.
- **Подесување на хиперпараметри:** само врз тренинг делот од секој fold (вгнездена кросвалидација), за тест резултатот да биде непристрасен.
- **Baseline модели:** глобален просек, пристрасност на корисник и филм (bias baseline) и популарност.

## Главни резултати

Просек на 5 fold-а (u1–u5):

| Модел | RMSE | NDCG@10 |
|---|---|---|
| Глобален просек | 1,126 | – |
| Bias baseline (Spark) | 0,947 | 0,101 |
| Популарност | – | 0,198 |
| Spark ALS, подесен (rank=100, regParam=0,1) | 0,924 | 0,095 |
| **Spark ALS, implicit (alpha=0,25)** | – | **0,388** |
| **Surprise SVD, подесен** | **0,912** | 0,088 |
| Surprise SVD++ | 0,922 | – |
| Surprise KNNBaseline (item) | 0,920 | – |

- Експлицитниот ALS ги предвидува оценките подобро од baseline моделите, но неговите top-10 листи се полоши од едноставната популарност.
- Имплицитниот ALS дава околу 2 пати подобро NDCG@10 од популарноста.
- Surprise SVD има најдобар RMSE, а Spark ALS е меѓу четирите најдобри модели.

Деталите, графиците и дискусијата се во notebook-ите, во `results/` и во пишаниот документ во `report/`.
