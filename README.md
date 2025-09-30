# BTGS Clothing Store Data Analysis

## Project Background
BTGS Clothing Store is a **retail and e-commerce company** operating in the clothing and consumer goods industry, active from **2019 to 2022**.  

The business model is based on **direct product sales**, with costs tied to **product sourcing** and **shipping operations**.  

From the perspective of a **data analyst working at BTGS**, the company’s performance is measured using key business metrics such as:  
- Revenue  
- Quantity sold  
- Gross profit  
- Transaction volume  
- Average Order Value (AOV)  

### Insights and recommendations are provided on the following key areas:
- **Sales Trends Analysis:** Evaluation of historical sales patterns across 2019–2022, focusing on Revenue, Quantity Sold, Gross Profit, and AOV, including seasonality trends.  
- **Growth Rates:** Year-over-year and month-over-month growth rates for Revenue, Quantity, and Profit, identifying periods of acceleration or decline.  
- **Performance Measurement:** A breakdown of performance by city, shipping method, and product lines to understand their impact on sales and profitability.  
- **KPI Reporting:** Summary of headline business metrics including Revenue, Gross Profit, Profit Margin %, AOV, Orders by City, and Orders by Shipping Method.  

An **interactive Excel dashboard** was developed to visualize these findings and provide a clear, business-friendly interface for decision-makers.  
The Excel queries and calculations utilized to inspect, clean, and prepare the dataset for analysis can be found [here](https://drive.google.com/drive/folders/1AGZbJnHpazHdf6_p53HlRV4lwe4Lyijk?usp=drive_link)  

---

## Data Structure & Initial Checks
The company’s main database structure consists of **four tables** with a total of **655 records spanning 2019–2022**.

| Table | Description |
|-------|-------------|
| **Product** | Product-level details: Product ID, Name, Price, Cost |
| **Transaction** | Order-level data: ProductID, Year, Month, Day, Quantity, OrderLine, OrderID |
| **Store** | Store location data: StoreID, City |
| **Shipping** | Fulfillment details: OrderID, City, ShippingMethod |


**Steps performed during initial data cleaning and preparation in Power Query:**  
- Loaded each table into Power Query, merged, and transformed into a single model.  
- Checked for duplicates → **0 duplicates removed**.  
- Reformatted all date fields for consistency.  
- Split the **Product** column by delimiter into **Product Name** and **Color**.  
- Standardized color naming: changed **“Gray”** to **“Grey”** for consistency.  
- Created calculated columns for:  
  - **Revenue** = Quantity × Price  
  - **Gross Profit** = Revenue – Cost  
  - **Gross Profit %**  
  - **Average Order Value (AOV)**  
- Formatted all monetary fields into **USD currency format** for clarity.  

This structured and cleaned dataset provided a reliable foundation for further KPI analysis, dashboard creation, and insight generation.  


---

## Executive Summary

### Overview of Findings
- Sales **peaked in 2021** but declined in 2022 → growth not sustained.  
- **AOV collapsed** from **$412 → $23**, while **transaction volume increased** → growth is being driven by smaller baskets.  
- Business depends on a few states (**California, Florida, Ohio**) and one dominant product line (**T-shirts in Black/White colors**).  

**Key takeaway:** Revenue is **seasonal, concentrated, and unstable**.  
To sustain growth, BTGS must strengthen off-peak months, expand beyond key states, diversify profitable categories, and address the structural decline in AOV.

<img width="609" height="388" alt="btgs dash" src="https://github.com/user-attachments/assets/70d66c24-7f66-4cd0-902b-cdb7453d9274" />


<img width="603" height="364" alt="btgs dash2" src="https://github.com/user-attachments/assets/33c9c168-af25-45b2-ac8c-c6ce7a61d670" />

---

## Insights Deep Dive  

### Sales Trends & Seasonality  
- Monthly sales fluctuate strongly, with peaks in **December** and **April** and weak performance in the summer months (**June–August**).  
  - Example: December revenue was nearly **2×** the monthly average, while June revenue dropped below **50%** of the average.  
  - This indicates **seasonality in customer demand**.  
- Weekday sales are consistently higher than weekend sales, with weekday revenue nearly **double** weekend revenue.  
  - Saturday underperforms relative to other weekdays, suggesting reduced in-store traffic or online engagement at weekends.  
- Revenue peaked in **2021** before declining again in **2022**, with overall sales dropping by nearly **40% year-over-year**.  
  - This suggests the business has not sustained post-2021 growth momentum.  
- Quantity sold mirrors revenue trends, with December volumes significantly above average and summer months well below average.  
  - This reinforces the presence of strong seasonality and highlights the need for **demand planning**.  

---

### Customer & Order Behavior  
- Transactions are concentrated early in the week, **peaking on Mondays**, before tapering off toward the weekend.  
  - Suggests customer shopping behavior is more active during weekdays.  
- **Standard shipping** is the preferred option in **83%** of orders, while premium shipping is rarely selected.  
  - Customers prioritize **affordability over delivery speed**.  
- **Average Order Value (AOV)** declined sharply from **$412 in 2019** to **$23 in 2022**, while transaction volume increased.  
  - Smaller baskets and lower-value purchases are driving growth.  
- The rise in transaction counts without a corresponding increase in AOV suggests a shift toward **single-item or low-cost orders**.  
  - Likely the result of **discounting or product mix**.  

---

### Regional & Product Performance  
- Revenue is concentrated in **California, Florida, and Ohio**, which together account for ~**66%** of total sales.  
  - Other states contribute minimally, leaving growth dependent on a few regions.  
- Product profitability varies significantly by category:  
  - **T-shirts** deliver the highest gross profit.  
  - **Socks** lag behind with low margins.  
  - Opportunity: Focus on **high-margin SKUs**.  
- Product color performance shows clear customer preference for **Black and White** items, which dominate profit.  
  - **Red products underperform** consistently.  
- **High shipping costs** disproportionately impact low-price items, eroding margins.  
  - This effect is amplified by the decline in AOV, making shipping a **critical driver of profitability**.  

---

### KPI & Growth Analysis  
- Revenue and quantity trends move together, but **AOV has decreased significantly**.  
  - Sales growth is driven by **volume** rather than higher-value purchases.  
- **Profit margin leakage** occurs in certain product categories and shipping methods.  
  - Shipping costs and discounts reduce overall profitability.  
- Transaction volume increased over the period, but the **collapse in AOV** suggests overall **customer lifetime value (LTV)** may be declining.  
- Operational performance is uneven:  
  - **Underperformance on Saturdays**.  
  - **Geographic concentration** in a few states.  
  - Reliance on **seasonal peaks**.  
  - These factors suggest **structural weaknesses** in the business model.  


---

## Recommendations  

Based on the insights and findings above, I would recommend the store owner and operations team to consider the following:  

1. **Sales are concentrated in December and April, while June–August underperform significantly.**  
   - **Recommendation:** Launch targeted promotions during slow summer months and post-holiday periods to smooth seasonal demand and avoid revenue dips.  

2. **Weekday sales are nearly double weekend sales, with Saturday particularly weak.**  
   - **Recommendation:** Introduce weekend-specific campaigns (e.g., flash discounts, bundled offers, or free shipping) to boost weekend traffic and balance sales across the week.  

3. **Average Order Value (AOV) declined from $412 in 2019 to $23 in 2022, while transactions increased.**  
   - **Recommendation:** Implement strategies such as product bundling, cross-sell recommendations, and free-shipping thresholds to increase basket size and reverse the decline in AOV.  

4. **California, Florida, and Ohio account for ~66% of revenue, while other regions contribute minimally.**  
   - **Recommendation:** Expand marketing and distribution efforts into underrepresented states to diversify revenue streams and reduce dependence on a few markets.  

5. **Socks and Red products deliver weak margins compared to T-shirts and neutral-colored products.**  
   - **Recommendation:** Prioritize high-margin categories (e.g., T-shirts in Black/White) and either reprice, repackage, or phase out consistently low-margin SKUs.  

6. **Transaction growth is volume-driven but may hide declining customer lifetime value.**  
   - **Recommendation:** Conduct customer cohort and retention analysis, and introduce loyalty programs or repeat-purchase incentives to improve LTV.  


---

## Assumptions & Caveats  

- **Dataset size limitation:** The dataset analyzed contained only **655 rows**, which may not represent the full transactional history. Results should be treated as indicative, not definitive.  
- **AOV collapse:** Observed decline from **$412 (2019) → $23 (2022)** is a strong signal, but root causes (discounts, product mix, pricing changes) require channel- or promotion-level data to validate.  
- **Geographic accuracy:** Analysis of states and regions is based on shipping address fields. If billing vs. shipping addresses differ, customer concentration may be overstated or understated.  
- **Standardization decisions:** **“Gray”** was standardized to **“Grey”** to ensure consistent grouping in product color analysis.  
- **Missing / messy fields:** Some **shipping_cost** values and **refund dates** were excluded due to non-sensible entries.  
- **Small sample caveat:** Given the limited dataset size, trends should be interpreted as **directional insights** rather than absolute measures for high-stakes business decisions.  

---
