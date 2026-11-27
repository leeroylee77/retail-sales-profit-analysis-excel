# retail-sales-profit-analysis-excel

I put this together as my first data analytics project using Excel on a retail dataset of just under 10,000 orders. My goal was to practice cleaning data properly, building useful formulas, and pulling clear answers out of PivotTables instead of just staring at raw rows.

## Preview
![Analytics Dashboard](Retail_project_picture.png)

## What I Did
* **Cleaned & structured the data:** Imported the CSV cleanly, kept the raw data untouched on its own tab, checked for duplicates, and fixed text-formatted numbers (`Sales` and `Profit`) so formulas wouldn't break.
* **Added helper columns:** Calculated `Profit Margin` (with `IFERROR` so zero-sales rows don't throw errors), pulled out `Order Year` using `YEAR`, and worked out `Shipping Days` from the order and ship dates.
* **Built PivotTables & a chart:** Broke down sales and profit by `Category`, `Sub-Category`, `Region`, and `Order Year`, then added a bar chart to make the winners and losers easier to spot.

## Main Findings
* **Technology brings in the most profit:** It led overall with **R145,454.95** in profit, helped a lot by sub-categories like Copiers and Phones.
* **Furniture has a profit problem:** Even though Furniture generated **R741,999.80** in sales, total profit was only **R18,451.27**. **Tables** lost **-R17,725.48** and **Bookcases** lost **-R3,472.56**, which points to heavy discounting eating into margins.
* **Profit grew from 2014 to 2017:** Yearly profit moved from **R39,706.36** in 2014 up to **R108,418.45** in 2017, with the **West** (**R108,418.45**) and **East** (**R91,522.78**) leading the way.

## Files in This Repo
* `Retail_Project.xlsx` — Workbook containing `Raw_Data`, `Clean_Data`, and `Analytics`
* `Retail_project_picture.png` — Screenshot of the `Analytics` tab
