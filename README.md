# Anemia Classification

Мультиклассовая классификация типов диагнозов по показателям общего анализа крови с помощью классических алгоритмов машинного обучения.

## Задача

По 14 числовым признакам предсказать тип диагноза (`Diagnosis`) — одну из 9 категорий (анемии, здоровое состояние, лейкоз, тромбоцитопения и др.).

## Данные

- **Источник:** [Anemia Types Classification (Kaggle)](https://www.kaggle.com/datasets/ehababoelnaga/anemia-types-classification)
- **Файл:** `data/diagnosed_cbc_data_v4.csv` (не включён в репозиторий — скачать с Kaggle)
- **Размер:** 1281 наблюдение × 15 столбцов (14 признаков + целевая переменная)
- **Признаки:** WBC, LYMp, NEUTp, LYMn, NEUTn, RBC, HGB, HCT, MCV, MCH, MCHC, PLT, PDW, PCT
- **Целевая переменная:** `Diagnosis` (9 классов)


| Класс                          | Количество |
| ------------------------------ | ---------- |
| Healthy                        | 336        |
| Normocytic hypochromic anemia  | 279        |
| Normocytic normochromic anemia | 269        |
| Iron deficiency anemia         | 189        |
| Thrombocytopenia               | 73         |
| Other microcytic anemia        | 59         |
| Leukemia                       | 47         |
| Macrocytic anemia              | 18         |
| Leukemia with thrombocytopenia | 11         |


## Структура проекта

```
classification-anemia/
├── data/
│   └── diagnosed_cbc_data_v4.csv
├── classification_anemia.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Запуск

```bash
cd classification-anemia
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt
jupyter notebook classification_anemia.ipynb
```

В ноутбуке: **Cell → Run All**.

## Подход

1. EDA: описательная статистика, корреляции, распределения признаков по классам
2. Подготовка: `LabelEncoder`, stratified train/test split (80/20), `StandardScaler`
3. Модели: KNN, Decision Tree, Random Forest, MLP, SVC (+ GridSearch для MLP и SVC)
4. Оценка: **recall_macro** как основная метрика (редкие диагнозы весят столько же, сколько частые), accuracy — вспомогательно; confusion matrix и classification_report по классам. GridSearchCV для MLP и SVC оптимизирует `recall_macro`.

## Результаты

Основная метрика — **recall_macro** (средний recall по 9 классам). Accuracy оставляем справочно: на этом датасете `recall_weighted` совпадает с accuracy и маскирует пропуски редких диагнозов.

Test set, `random_state=101`, stratified split (после смены метрики перезапустите ноутбук, чтобы обновить GridSearch):


| Модель        | Accuracy | Recall_macro | Комментарий                                      |
| ------------- | -------- | ------------ | ------------------------------------------------ |
| Decision Tree | 0.996    | 0.991        | почти не теряет редкие классы                    |
| Random Forest | 0.977    | 0.885        | accuracy высокая, но Macrocytic anemia recall = 0 |
| MLP           | ~0.89    | ~0.76        | хуже деревьев на редких диагнозах                |
| SVC (linear)  | 0.837    | 0.668        |                                                 |
| KNN           | 0.763    | 0.611        |                                                 |


Лучший результат по полноте — **Decision Tree**. Древовидные модели хорошо подходят для задачи с пороговыми клиническими критериями (HGB, MCV, MCHC, PLT). Random Forest по accuracy выглядит почти как дерево, но по recall_macro заметно слабее.

## Стек

Python, pandas, scikit-learn, matplotlib, seaborn, JupyterNotebook

## **Автор**

**Туйматова Надежда**

- GitHub: ++[https://github.com/ntuimatova](https://github.com/ntuimatova)++
- Email: ++[n.tuimatova@yandex.ru](mailto:n.tuimatova@yandex.ru)++

