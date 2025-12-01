# Supply Chain Maturity Assessment  
A survey-based analytical project evaluating four core dimensions of supply-chain operations:  
**Capabilities (SCC), Visibility (SCV), Resilience (SCR), and Performance (SCP).**

## 📌 Overview  
This project analyzes a structured survey collected from participants across different industries, assessing key operational dimensions within the supply chain.  
The analysis includes cleaning, descriptive statistics, correlations, reliability testing, regression modeling, validity checks, and visualizations.

---

## 📂 Project Workflow  

### 1️⃣ Data Loading  
Importing survey data and demographic information (age, gender, industry, position).

### 2️⃣ Data Cleaning  
- Removing unnecessary columns  
- Handling missing values  
- Renaming variables  
- Encoding age ranges and categorical responses  
- Preparing grouped dimensions (SCC, SCV, SCR, SCP)

### 3️⃣ Descriptive Statistics  
Summary of all survey items (mean, SD, min/max, quartiles) to understand response patterns.

### 4️⃣ Correlation Analysis  
- Full correlation matrix for all numeric variables  
- Group-level correlations between SCC, SCV, SCR, and SCP  
- Identifying strong operational relationships

### 5️⃣ Reliability (Cronbach’s Alpha)  
- SCC = 0.69  
- SCV = 0.83  
- SCR = 0.69  
- SCP = 0.86  
→ Acceptable to high internal consistency for all groups.

### 6️⃣ Regression Models  
Predicting **SCP (performance)** from SCC, SCV, and SCR using:  
- Ridge Regression  
- Lasso Regression  
- Random Forest  
- Gradient Boosting  

Best model: **Ridge Regression (R² = 0.128)**

### 7️⃣ Validity Testing  
- KMO = 0.834  
- Bartlett’s Test: p < 0.001  
- Factor loadings confirm construct validity

### 8️⃣ Visualizations  
Includes:  
- Gender, age, and industry distributions  
- Boxplots of group averages  
- Industry-wise comparison  
- Correlation with SCP  
- Per-question performance charts  
- Outlier removal impact

### 9️⃣ Recommendations  
- Improve SCC, SCV, and SCR jointly (high correlation)  
- Focus on SCR to enhance performance  
- Enhance SCV via real-time digital tools  
- Prioritize lowest-scoring questions  
- Offer industry-specific improvement strategies

---

## 🛠️ Tools & Technologies  
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

---

## 👩‍💻 Author  
**Farah Osama**  
Data Analyst | Operations & Survey Insights

