# 🐄 ML Models for Cow Selection (Volny Lug Farm) / Разработка моделей машинного обучения для выбора коров (ферма «Вольный луг»)

## Project Overview / Обзор проекта
**EN:**  
The project was conducted for *Volny Lug Farm* to support decision-making in purchasing cows from a supplier (*EcoFarm*).  
The goal was to build **three machine learning models** that help evaluate cows based on two key factors:  
- milk yield (liters per cow),  
- milk taste (binary classification).  

The developed models enable the farm to minimize risks and make data-driven purchase decisions.  

**RU:**  
Проект выполнен для фермы «Вольный луг» с целью поддержки принятия решений о покупке коров у поставщика («ЭкоФерма»).  
Цель — разработать **три модели машинного обучения**, которые помогут оценивать коров по двум ключевым факторам:  
- удой (количество молока),  
- вкус молока (бинарная классификация).  

Созданные модели позволяют минимизировать риски и принимать решения о покупке на основе данных.  

---

## Dataset / Используемые данные
**EN:**  
The project uses three CSV files:  
- `ferma_main.csv` — current herd data  
- `ferma_dad.csv` — fathers of each cow in the herd  
- `cow_buy.csv` — supplier (EcoFarm) cows available for purchase  

**RU:**  
В проекте используются три CSV-файла:  
- `ferma_main.csv` — данные о текущем стаде фермера  
- `ferma_dad.csv` — информация об отцах коров  
- `cow_buy.csv` — данные поставщика («ЭкоФерма»)  

---

## Research Workflow / Ход исследования
**EN:**  
1. **Data Loading & Exploration** — overview of all datasets  
2. **Data Preprocessing** — missing values, duplicates, data types  
3. **Exploratory Data Analysis (EDA)** — descriptive statistics, visualizations, initial insights  
4. **Correlation Analysis** — relationships between milk yield and numeric features  
5. **Model Training** —  
   - Linear regression (milk yield prediction)  
   - Logistic regression (milk taste classification)  
6. **Model Evaluation** — metrics comparison, validation  
7. **Conclusions & Recommendations** — practical advice for farm decision-making  

**RU:**  
1. **Загрузка и изучение данных** — обзор всех датасетов  
2. **Предобработка** — пропуски, дубликаты, типы данных  
3. **EDA (исследовательский анализ)** — статистика, визуализации, выводы  
4. **Корреляционный анализ** — взаимосвязь признаков с удоем  
5. **Обучение моделей** —  
   - Линейная регрессия (прогноз удоя)  
   - Логистическая регрессия (классификация вкуса молока)  
6. **Оценка моделей** — сравнение метрик, проверка качества  
7. **Выводы и рекомендации** — практические советы по выбору коров  

---

## Key Findings / Ключевые выводы
**EN:**  
- Correlation analysis revealed key factors affecting milk yield.  
- Linear regression models provided reliable yield predictions.  
- Logistic regression successfully classified milk taste with a defined threshold.  
- Recommendations were made to select cows with optimal characteristics, reducing purchase risks.  

**RU:**  
- Корреляционный анализ показал ключевые факторы, влияющие на удой.  
- Линейные регрессии обеспечили надёжный прогноз удоя.  
- Логистическая регрессия успешно классифицировала вкус молока при выбранном пороге.  
- Даны рекомендации по выбору коров с оптимальными характеристиками для снижения рисков.  

---

## Technologies / Используемые технологии
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SciPy  
- scikit-learn  
- Jupyter Notebook  

---

## How to Run / Как запустить проект
**EN:**  
1. Clone repository:  
   ```
   git clone https://github.com/7Stanislav/cow-selection-ml
   ```  
2. Install dependencies:  
   ```
   pip install pandas numpy matplotlib seaborn scipy scikit-learn
   ```  
3. Place `ferma_main.csv`, `ferma_dad.csv`, and `cow_buy.csv` in the project directory.  
4. Open `project.ipynb` in Jupyter Notebook/Lab.  
5. Run all cells.  

**RU:**  
1. Клонируйте репозиторий:  
   ```
   git clone https://github.com/7Stanislav/cow-selection-ml
   ```  
2. Установите зависимости:  
   ```
   pip install pandas numpy matplotlib seaborn scipy scikit-learn
   ```  
3. Поместите файлы `ferma_main.csv`, `ferma_dad.csv`, `cow_buy.csv` в директорию проекта.  
4. Откройте `project.ipynb` в Jupyter Notebook или JupyterLab.  
5. Запустите все ячейки по порядку.  