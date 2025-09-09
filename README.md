# Free-Investment-Tracker
Open-source Excel portfolio tracker with profitability, P/L, and live price updates from Yahoo Finance.

# 📊 Free Investment Tracking Template (Stocks & Cryptocurrencies)

Most portfolio tracking solutions online are **paid** or limited.  
This repository provides a **free Excel template** to track both **cryptocurrency investments** and **stock market positions** in one place.  

It is especially well-suited for a **long-term investment strategy** such as **Dollar Cost Averaging (DCA)**, giving you a clear view of your portfolio’s growth and profitability over time.  

---

## 🚀 Features

- **Dual Tracking System**  
  - Separate sections for **Cryptocurrencies** and **Stocks**.  
  - Record investments, prices, quantities, and performance side by side.  

- **Automatic Calculations**  
  - Converts amounts between **EUR** and **USD**.  
  - Computes **quantity held** based on invested amount and asset price.  
  - Tracks **profit/loss (P/L)** and **unrealized gains**.  
  - Displays **profitability per token/stock**.  

- **Portfolio Overview**  
  - Total investments  
  - Portfolio value  
  - Unrealized gains  
  - Profitability (global & per token/stock)  

- **Automatic Price Updates via Yahoo Finance**  
  - Link Excel directly to live market data from **Yahoo Finance**.  
  - Works for **cryptos, stocks, and ETFs**.  

---

## 🔄 How to Connect Excel to Yahoo Finance (Automatic Updates)

1. Find the Yahoo Finance data link for your asset.  
   Example for Bitcoin:  

https://query1.finance.yahoo.com/v8/finance/chart/BTC-USD?interval=1d

Replace `BTC-USD` with the ticker of the asset you want (e.g., `ETH-USD`, `AAPL`, `MSFT`, ETF codes, etc.).  

2. Open Excel → `Data` → `Get Data` → `From Web`.  

3. Paste the Yahoo Finance link into the box.  

4. Navigate through the JSON structure until you find the **current price** of the asset.  

5. Convert it into a **table** and insert it into your Excel file.  
- A new sheet will appear with the price data.  
- Link the "current price" cell from that sheet into your main portfolio sheet.
    - copy the cell created :
  
      <img width="283" height="129" alt="image" src="https://github.com/user-attachments/assets/d430c345-55f6-4de1-a9b0-51536d1ae855" />
    - paste (with the link option) it in "Current Price" :
  
      <img width="1312" height="746" alt="image" src="https://github.com/user-attachments/assets/446f70d3-9b97-4d5f-9d16-fc8317d2c011" />

6. (Optional) If you track many assets, you can **hide** the extra data sheets to keep your file clean.  

---

## 📂 File Structure

- **Cryptocurrencies Table**  
- Date, Token, Amount (EUR/USD), Price (USD), Quantity  

- **Stocks Table**  
- Date, Asset, Amount (EUR), Price (EUR), Quantity  

- **Portfolio Summary**  
- Investments, Portfolio Value, Profitability, Currency, P/L per token  

---

## 🛠️ Usage

1. **Download the Excel file**  
- Clone the repository or download the `.xlsx` file directly.  

2. **Fill in your investments**  
- In the sheet "Data", Enter for each purchase:  
  - Date  
  - Token/Stock name  
  - Amount invested (EUR or USD)  
  - Purchase price.

<img width="1645" height="1430" alt="image" src="https://github.com/user-attachments/assets/fe563cc2-d509-4cb4-8bd8-b4b7ec4af39a" />

3. **Check results**  
- Quantities and totals are calculated automatically in the sheet "Dashboard".  
- Portfolio summary updates dynamically.

<img width="1500" height="1432" alt="image" src="https://github.com/user-attachments/assets/08771eff-7677-442e-b1e4-3531fc882ef3" />

4. **Update regularly**  
- Refresh Yahoo Finance connections to get the latest prices with the button "Refresh Data" :
<img width="797" height="430" alt="image" src="https://github.com/user-attachments/assets/a126bde6-aa74-426f-8d82-35c0c1927d9f" />
  
- Add new investments as you go.  


---

## 📜 License

free for personal and commercial use.  

