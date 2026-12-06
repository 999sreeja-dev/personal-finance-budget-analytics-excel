# Personal Finance & Budget Analytics | Microsoft Excel

## Project Overview

This project is an end-to-end financial analytics solution developed using Microsoft Excel, designed to monitor income, analyse spending behaviour, evaluate budget performance and support financial decision-making.

The solution integrates transaction-level data, financial planning, interactive visualisation and scenario modelling into a single, reusable workbook that supports continuous monthly reporting.

## Business Objectives

- Monitor monthly income, expenses, savings and cash flow.
- Identify major spending categories and expenditure patterns.
- Evaluate actual expenses against planned budgets.
- Analyse essential, discretionary, fixed and variable expenses.
- Track shared expenses and outstanding reimbursements.
- Monitor financial performance across multiple bank accounts.
- Evaluate savings targets and potential expense reductions.
- Assess financial stability under different employment and funding scenarios.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data preparation and financial modelling |
| Excel Functions | Data transformation and financial calculations |
| PivotTables | Exploratory data analysis |
| Power Pivot | Relational data modelling |
| DAX | Dynamic financial measures and KPIs |
| PivotCharts | Financial data visualisation |
| Slicers | Interactive monthly filtering |
| What-If Analysis | Two-variable sensitivity analysis |
| Scenario Manager | Financial scenario modelling |
| Conditional Formatting | Performance indicators and heatmaps |

## Project Workflow

### 1. Data Collection and Preparation

Transaction-level financial data was structured to capture income, expenses, reimbursements, transfers, payment methods and bank accounts.

The dataset was prepared through:

- Standardisation of transaction categories.
- Consistent date and currency formatting.
- Classification of transaction types.
- Separation of personal expenses from shared payments.
- Identification of expected and outstanding reimbursements.
- Classification of transfers to prevent double counting of income and expenses.

### 2. Feature Engineering

Additional analytical fields were developed to support financial reporting:

- Year, month and month-year.
- Week of month.
- Essential and discretionary spending.
- Fixed and variable expenses.
- Recurring and occasional expenses.
- Net cash flow.
- Expected reimbursement.
- Outstanding reimbursement.
- Reimbursement status.
- Shared and individual expenses.

### 3. Exploratory Data Analysis

PivotTables and Excel formulas were used to analyse:

- Monthly financial performance.
- Weekly income and expenditure patterns.
- Category-wise spending.
- Expense frequency and spending behaviour.
- Bank account and payment method utilisation.
- Shared expenditure and reimbursement recovery.

### 4. Budget Planning and Variance Analysis

A dynamic monthly budgeting system was developed to compare planned expenditure against actual personal expenses.

The budgeting model includes:

- Previous month expenditure.
- Planned category-level budgets.
- Actual expenditure.
- Budget variance.
- Budget utilisation.
- Budget status classification.

Categories are classified as Within Budget, Approaching Limit, On Budget or Over Budget.

### 5. Data Modelling and DAX

A relational data model was developed using Power Pivot, consisting of two fact tables and two dimension tables.

| Table | Purpose |
|---|---|
| Transactions | Transaction-level financial records |
| Budget | Monthly category-level budget allocations |
| Mapping | Category and expense classifications |
| Months | Calendar dimension for monthly reporting |

One-to-many relationships were established between the dimension and fact tables to support consistent filtering across financial measures.

DAX measures were developed for income, expenditure, savings, cash flow, budget performance and reimbursement analysis.

### 6. Interactive Financial Dashboard

An interactive dashboard was developed to consolidate key financial metrics and visualisations.

**Key Performance Indicators**

- Total Income
- Total Personal Expenses
- Net Savings
- Savings Rate
- Planned Budget
- Budget Variance
- Outstanding Reimbursements
- Net Cash Flow

**Dashboard Visualisations**

- Weekly Income vs Expenses
- Personal Expenses by Category
- Essential vs Discretionary Expenses
- Fixed vs Variable Expenses
- Budget vs Actual Expenses
- Bank Account Cash Flow
- Shared vs Individual Expenses
- Reimbursement Performance

A central month slicer enables dynamic filtering across dashboard KPIs and visualisations.

### 7. Savings Goal Tracking

A monthly savings model was developed to account for:

- Expected weekly salary.
- Number of monthly paydays.
- Expected financial support.
- Planned and actual expenses.
- Target and actual savings.
- Savings variance.
- Target achievement.

The model accommodates changes in employment income and financial support across different months.

### 8. Expense Reduction Analysis

Discretionary spending reduction scenarios ranging from 0% to 25% were evaluated to estimate:

- Additional monthly savings.
- Revised monthly expenses.
- Revised savings.
- Annualised potential savings.

### 9. What-If and Sensitivity Analysis

Excel's two-variable Data Table functionality was used to evaluate the combined impact of weekly salary and discretionary expense reductions on projected monthly savings.

A conditional formatting heatmap was developed to visualise 42 possible combinations of income and spending assumptions.

### 10. Financial Scenario Analysis

Excel Scenario Manager was used to evaluate three financial situations:

- Employment with external financial support.
- Employment with financial independence.
- Unemployment with external financial support.

The scenarios compare projected income, revised expenses, monthly savings and savings rates to assess financial resilience.

## Key Analytical Capabilities

- Distinguishes personal expenditure from total transaction payments.
- Separates earned income from external financial support.
- Excludes internal transfers from income and expenditure calculations.
- Tracks reimbursements without treating repayments as earned income.
- Supports continuous monthly reporting without creating separate workbooks.
- Integrates historical financial analysis with forward-looking scenario modelling.

## Limitations

- The initial historical dataset covers a limited reporting period.
- Future income and expense projections depend on user-defined assumptions.
- Annualised savings estimates assume consistent spending behaviour.
- Reimbursement allocations require manual reconciliation.
- Recorded cash flow does not represent verified bank account balances.
- Scenario Summary reports require regeneration when underlying assumptions change.

## Future Enhancements

- Automated transaction imports using Power Query.
- Multi-currency transaction tracking.
- Automated reimbursement reconciliation.
- Rolling monthly expenditure forecasts.
- Long-term savings and emergency fund planning.
- Migration to Power BI for advanced reporting.

## Data Privacy

The public portfolio version is intended to use synthetic or anonymised financial data to protect personal financial information while preserving the analytical structure and functionality of the project.

## Conclusion

This project demonstrates the application of Microsoft Excel as an end-to-end business analytics and financial modelling platform. It combines descriptive analytics, relational data modelling, interactive reporting and sensitivity analysis to support informed financial decision-making.
