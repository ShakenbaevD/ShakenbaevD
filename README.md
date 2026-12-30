![Diyar Shakenbayev · Statistics and Data Science · Narxoz University, Almaty, Kazakhstan](./assets/normal-distribution.svg)

### Hi, I'm Diyar 👋

I'm a third-year Statistics and Data Science student at **Narxoz University** in Almaty, Kazakhstan. I use **Python and SQL** to analyze product experiments and build predictive models. In **Power BI**, I build dashboards that let people explore the data and see how assumptions affect the results.

[LinkedIn](https://www.linkedin.com/in/diyar-shakenbayev-8805b2418/) · [GitHub repositories](https://github.com/ShakenbaevD?tab=repositories)

## Featured projects

### [Nike Sales Analysis · Power BI and Python](https://github.com/ShakenbaevD/nike-sales-analysis)

**Should a retailer cut discounts on basketball products?** I used Python to prepare **1,367 orders** from a synthetic retail dataset and built a Power BI report with **15 DAX measures**. Only 92 of 295 basketball orders had a recorded discount. In those orders, the correlation between discount and profit was weak (r = 0.055), so I recommended testing a smaller discount before changing the policy.

[Dashboard preview](https://github.com/ShakenbaevD/nike-sales-analysis/blob/main/results/overview.svg) · [Download the interactive dashboard](https://github.com/ShakenbaevD/nike-sales-analysis/raw/refs/heads/main/dashboard.html) · [Power BI project](https://github.com/ShakenbaevD/nike-sales-analysis/tree/main/powerbi)

### [Delivery A/B test](https://github.com/ShakenbaevD/delivery-ab-testing)

**Should we change how couriers are assigned?** Ibrakhim Olzhabai and I analyzed **2,774 orders from 719 customers**. I found that web users, who waited longer for deliveries, were three times as common in the control group. After I adjusted for device type, the estimated time saving fell from **4.05 minutes to 20 seconds** per delivery. We recommended keeping the current rule and checking the assignment logs.

[Analysis notebook](https://github.com/ShakenbaevD/delivery-ab-testing/blob/main/notebooks/dispatch_analysis.ipynb) · [Results chart](https://github.com/ShakenbaevD/delivery-ab-testing/blob/main/reports/decision.png)

### [Video recommendation research](https://github.com/ShakenbaevD/kuairand-exposure-completion)

**How often do viewers finish a recommended video?** Azamat Zhumanov and I analyzed **6.17 million views** from KuaiRand-1K. Viewers watched at least 90% of the video in **19.35%** of personalized views and **4.08%** of random views. We used logistic regression and bootstrap confidence intervals to study the association.

[Research paper](https://github.com/ShakenbaevD/kuairand-exposure-completion/blob/main/paper/paper_final.pdf) · [Results](https://github.com/ShakenbaevD/kuairand-exposure-completion/blob/main/data/processed/metrics_summary.csv) · [Reproduce the analysis](https://github.com/ShakenbaevD/kuairand-exposure-completion/blob/main/run_all.py)

### [Life expectancy across 171 countries](https://github.com/ShakenbaevD/global-life-expectancy-analysis)

**Where did our regression model struggle?** Zeinep Egemkul, Azamat Zhumanov and I compared seven models. I flagged unusually low adult mortality values and checked predictions on 43 held-out countries. Our selected model’s root mean squared error was **4.83 years** for the eight flagged countries and **2.23 years** for the other 35.

[Research paper](https://github.com/ShakenbaevD/global-life-expectancy-analysis/blob/main/reports/research-paper.pdf) · [Analysis notebook](https://github.com/ShakenbaevD/global-life-expectancy-analysis/blob/main/code/analysis.ipynb) · [Offline map](https://github.com/ShakenbaevD/global-life-expectancy-analysis/blob/main/reports/Life-Expectancy-Map.html)

### [QazaqCine · Cinema booking and sales analytics](https://github.com/ShakenbaevD/qazaqcine-cinema-management)

**What happens when eight people try to book the same seat at once?** I built a PostgreSQL and Flask booking system with a 3D seat preview and a sales dashboard. A unique index prevents double bookings. In a test with eight simultaneous requests, **exactly one reservation succeeded**.

[Booking demo](https://github.com/ShakenbaevD/qazaqcine-cinema-management/blob/main/docs/demo.md) · [Database diagram](https://github.com/ShakenbaevD/qazaqcine-cinema-management/blob/main/docs/images/schema.png) · [Concurrency test](https://github.com/ShakenbaevD/qazaqcine-cinema-management/blob/main/tests/test_booking.py)

## More projects

| Project | What I found |
| --- | --- |
| [Telecom customer analytics](https://github.com/ShakenbaevD/telecom-customer-analytics) | **62 of the 120** customers my random forest ranked at highest risk left the service. I also identified four customer segments and classified support tickets by topic. [Evaluation](https://github.com/ShakenbaevD/telecom-customer-analytics/blob/main/REPORT.md) |
| [Bank marketing prediction](https://github.com/ShakenbaevD/bank-marketing-prediction) | With a contact budget of **10%**, my model identified **330 of 742** subscribers in a holdout of 6,588 clients. [Evaluation](https://github.com/ShakenbaevD/bank-marketing-prediction/blob/main/REPORT.md) |
| [Almaty housing analysis](https://github.com/ShakenbaevD/almaty-housing-analysis) | Across **1,080 listings** in eight districts, the median asking price per square metre in Medeu was **2.28 times** the median in Nauryzbay. [Notebook](https://github.com/ShakenbaevD/almaty-housing-analysis/blob/main/shakenbayev_ML_task_1.ipynb) |

## Technical skills

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" height="32" alt="Python" title="Python"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" height="32" alt="PostgreSQL" title="PostgreSQL"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" height="32" alt="pandas" title="pandas"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" height="32" alt="NumPy" title="NumPy"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" height="32" alt="scikit-learn" title="scikit-learn"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" height="32" alt="Jupyter" title="Jupyter"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" height="32" alt="Git" title="Git">

| Area | Tools and methods |
| --- | --- |
| Programming and databases | Python, SQL, PostgreSQL, PL/pgSQL |
| Business intelligence | Power BI, DAX, Power Query, star schema modeling |
| Data analysis | Microsoft Excel (Intermediate), pandas, NumPy, SciPy |
| Visualization | Matplotlib, Seaborn, Power BI |
| Statistical analysis | Hypothesis testing, A/B testing, bootstrap confidence intervals, regression, statsmodels |
| Machine learning | Classification, clustering, cross-validation, scikit-learn |
| Web development | Flask, HTML (Basic) |
| Development tools | Git, GitHub, Jupyter, VS Code |

## Mathematics and computer science

Selected coursework at **Narxoz University**

| Area | Coursework |
| --- | --- |
| Mathematics | Calculus I–IV, linear algebra and analytic geometry, discrete mathematics |
| Probability and statistics | Probability theory, mathematical statistics, introductory and applied statistics, regression analysis |
| Applied mathematics | Differential equations, numerical methods |
| Algorithms and data structures | Trees and sorting algorithms in Python |
