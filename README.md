# Connect Finance - Business Intelligence Project

## Overview
This project is a Business Intelligence (BI) mini-project designed to analyze and visualize personal financial data. It uses Python and standard data science libraries to process transaction records, budgets, and account information, providing insights into spending habits and financial health.

## Project Structure

The project consists of the following key files:

### Analysis
- **`projectBI.ipynb`**: The main Jupyter Notebook containing the data loading, processing, analysis, and visualization logic.

### Data Import (CSVs)
The project uses a relational data model with the following CSV files:
- **`users.csv`**: User profiles (id, email, names).
- **`accounts.csv`**: Bank accounts linked to users (balances, types, currency).
- **`transactions.csv`**: Individual financial transactions (amounts, dates, categories).
- **`categories.csv`**: Classification of transactions (Expenses vs. Income) with styling metadata (colors, icons).
- **`budgets.csv`**: Budget limits set by users for specific categories and periods.
- **`dim_account.csv`**: Dimension table for account details.

### Reports & Output
- **`Rapport – Mini Projet Business Intelligence.pdf`**: Detailed project report.

#### Visualizations

##### General Overview
![Financial Overview](overview.png)

##### Budget Control
![Budget vs Actual](BudgetControl.png)

## Technologies Used
- **Python 3**: Core programming language.
- **Pandas**: For data manipulation and analysis.
- **Matplotlib & Seaborn**: For creating data visualizations.
- **Jupyter Notebook**: Interactive environment for running the analysis.

## Getting Started

### Prerequisites
Ensure you have Python installed along with the required libraries. You can install them using pip:

```bash
pip install pandas matplotlib seaborn jupyter
```

### Running the Project
1. Clone this repository or download the project files to your local machine.
2. Open a terminal/command prompt and navigate to the project folder.
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `projectBI.ipynb` from the Jupyter interface.
5. Run the cells in order to load data and generate the analysis.

## Data Model

The data is structured to link transactions to specific accounts and categories, allowing for detailed aggregation:
- **Transactions** link to **Users**, **Accounts**, and **Categories**.
- **Budgets** link to **Users** and **Categories** to monitor spending limits.

## Analysis Features
- **Data Cleaning**: Handling missing values and ensuring correct data types.
- **Exploratory Data Analysis (EDA)**: Statistical summaries of transactions.
- **Visualizations**:
    - Spending breakdown by category.
    - Budget vs. Actual comparisons.
    - Income vs. Expense trends over time.
