# Capstone 2: EmporiUm Sales Territory Analysis

**Author:** Your Name
**Territories analyzed:** Massachusetts (MA) and Connecticut (CT)

## About the project
EmporiUm is a student bookstore chain that sells textbooks, tech gear, art supplies, apparel and more. A marketing manager asked me to compare in-store sales in my two assigned territories, Massachusetts and Connecticut, and recommend where to focus marketing next quarter.

The data covers about 335,000 in-store sales from January 2022 to December 2025. In my territories there are 26 stores: 18 in Massachusetts (manager Bo Heap) and 8 in Connecticut (manager Ellen Lemon).

Using Python (pandas, NumPy and Matplotlib) in a Jupyter Notebook, I load, clean and merge five data files, then answer six questions:

1. Who are the territory managers, and what are the store IDs and cities in each territory?
2. What is the monthly in-store revenue for each territory?
3. How do the stores rank by sales performance?
4. Who are the top rewards customers in each territory?
5. How many transactions and how much revenue does each product category bring in per month?
6. Where should marketing focus next quarter?

## Key findings
- Massachusetts earned $5.73M and Connecticut $2.39M over 2022–2025. Both grew strongly in 2025 (about +55% and +59%).
- Worcester, MA is the top store, with about twice the revenue and transactions of any other store.
- Technology & Accessories brings in about 71% of revenue; Stationery has the most transactions but only about 1.5% of revenue.
- Only about 10% of sales come from rewards members.
- **Recommendation for Q1 2026:** invest in fast-growing Connecticut, copy Worcester's success at the weakest stores, promote tech and textbooks for the spring semester, and grow the rewards program.

## Files
| File | Description |
|---|---|
| `lastname_sales_analysis.ipynb` | Main analysis notebook |
| `StoreSales.csv` | In-store sales transactions |
| `StoreDetail.csv` | Store city, state and territory manager |
| `Products.csv` | Product list with category IDs |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Rewards members (pipe-separated) |

## Video walkthrough
Link to my 10-minute video: **ADD LINK HERE**
