# Sales Plan vs Actual | План-факт продаж

Учебный BI-кейс на синтетических данных. Задача — выявить регионы, которые не выполняют план, и оценить прибыльность.

![Plan attainment](preview.svg)

| KPI | Результат |
|---|---:|
| План | 15050000 KZT |
| Факт | 15120000 KZT |
| Отклонение | 70000 KZT |
| Выполнение | 100.5% |
| Валовая маржа | 34.8% |
| Средний чек | 10442.0 KZT |

Формулы: выполнение = факт / план; отклонение = факт − план; валовая маржа = (выручка − себестоимость) / выручка; средний чек = выручка / заказы.

**Вывод:** Шымкент ниже плана (96.3%). Необходимо отдельно исследовать причины.

**Файлы:** data.csv (12 строк, месяц × регион), analysis.sql, analysis.ipynb (проверки, KPI, 2 графика), preview.svg.

На интервью: объяснить отношение сумм, гранулярность и бизнес-решение. Суммы не являются реальными достижениями. Подготовлено с помощью ИИ для самостоятельной практики.


## Reviewer guide / Как проверить проект

**English overview:** Retail BI demo: compare monthly plan and actual sales by region, weighted gross margin and average order value. Synthetic data in KZT; not commercial results.

**Grain:** One row per month and region; composite business key (month, region).

1. Open `analysis.ipynb` from the repository folder. Each meaningful Python step is commented in English.
2. Run the dependency installation and all notebook cells in order (Python 3 with Jupyter):
   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook analysis.ipynb
   ```
3. The assertions reject inconsistent input and verify the baseline KPI counts. Executing `analysis.sql` inside the notebook returns the SQL summary.
4. Compare the charts and interpretation with the synthetic CSV.

**Data dictionary / Поля источника `data.csv`**

| Field | Meaning |
|---|---|
| month | Calendar month (YYYY-MM) |
| region | Sales region |
| plan_kzt | Planned revenue, KZT |
| actual_kzt | Actual revenue, KZT |
| cost_kzt | Cost of goods, KZT |
| orders | Number of orders |

**Business interpretation:** Compare attainment with the 100% target and inspect underperformance. Traffic, availability and pricing are hypotheses, not proven causes.

The CSV and notebook are machine-readable; comments are inside code cells and SQL rather than embedded in raw data. The original computations have not been changed. The project is an AI-assisted educational example, not a commercial result.
