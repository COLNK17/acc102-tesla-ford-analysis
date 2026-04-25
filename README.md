# Tesla vs Ford Financial Analysis (2019-2023)

## 1. Problem & User
This project compares the financial performance of Tesla and Ford from 2019 to 2023. The target audience is accounting students and beginner investors.

## 2. Data Source
- Source: WRDS / Compustat
- Access Date: 25 April 2026
- Companies: Tesla (TSLA), Ford (F)
- Time Period: 2019-2023

## 3. Methods
- Connect to WRDS using wrds.Connection()
- Run SQL queries using db.raw_sql()
- Remove duplicate rows using drop_duplicates()
- View summary statistics using df.describe()
- Export data to Excel using df.to_excel()

## 4. Key Findings
- Tesla's revenue grew from $24.6B (2019) to $96.8B (2023), a 293% increase
- Ford's revenue remained stable between $127B and $176B, only 13% growth
- Tesla turned profitable from 2020 onward, reaching $15.0B net income in 2023
- Ford showed profit volatility: profits in 2019 and 2021, losses in 2020 and 2022
- Ford's total assets ($255-273B) are 2-3 times larger than Tesla's ($34-107B)

## 5. How to Run
1. Install dependencies: pip install wrds pandas
2. Run the Jupyter Notebook
3. Enter your WRDS username and password when prompted

## 6. Product Link
Watch Demo on Bilibili：https://b23.tv/BrtjnD8

## 7. Limitations
- Only two companies analyzed
- No financial ratios calculated
- Historical data does not guarantee future performance

## Author
Yuxuan Liu - 2471311

## Date
April 2026
