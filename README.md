# E-commerce Pricing Strategy: Amazon India

## Client question
A category manager on an Indian marketplace has to cut the discount budget without losing sales.
Do bigger discounts actually bring more buyers, how deep should discounts go in each category,
and where is discounting just losing money?

## Recommendation
- **Computers&Accessories:** cap discounts at about **40%**. Median demand peaks at 20-40% (11,960 ratings per product) and falls to 1,173 at 80%+.
- **Electronics:** cap discounts at about **40%**. Median demand is about 17,400 at 0-40% and drops to 4,003 at 40-60%. Deeper bands do not recover to that level.
- **Home&Kitchen:** cap discounts at about **20%**. Demand is highest at 0-20% (4,716) and falls with every band.
- **OfficeProducts:** nothing to cut. Median discount is only 5%.
- **Review first:** 73 over-discounted products (discount above 60%, demand below their category median, rating below 4.0): 30 Electronics, 23 Computers&Accessories, 20 Home&Kitchen. Most are cheap accessories such as cables and earbud tips.

## Key findings
- Computers&Accessories (56% median discount) and Electronics (52%) discount the deepest.
- Across all categories, median demand peaks at the 20-40% band (7,235) and falls to 3,201 at 40-60% and 2,451 at 80%+.
- Heavily discounted products are rated slightly lower (4.16 at 0-20% vs 4.03 at 80%+). The correlation between discount % and rating is weak (-0.16).

## Dashboard
![Dashboard](dashboard.png)

One page with KPI cards (products, median price, average rating, average discount), a median discount bar by category, a demand-by-discount-band line, a discount vs rating scatter, the over-discounted table and a category filter. The over-discounted table is a fixed list of 73 products and does not change with the category filter.

## Data and method
- Dataset: Amazon Sales Dataset (Kaggle), 1,465 rows and 16 columns
  https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset
- Cleaned prices (removed the rupee symbol and commas) and discount % (removed the % sign)
- Dropped 3 rows with a bad rating ("|") or missing rating_count
- Removed 114 duplicate product_ids, leaving 1,348 unique products
- Split category into main_category and sub_category
- Used medians for rating_count, because a few products have huge counts that distort the mean
- Categories with fewer than 30 products were left out of the category analysis and dashboard, because their medians are unreliable

## Limits
- There is no "units sold" column. **rating_count (number of people who rated) is used as a stand-in for demand**, and it is not sales. Ideally the company would share real unit sales and revenue per product.
- The results show patterns, not proof of cause. Sellers may discount weaker products more heavily, so deep discounts may not cause low demand, and shallow discounts may simply belong to products that already sell well.
- To prove the right discount level, run an A/B test: the same product at two discount levels, measuring units sold.

## Tools
Python (pandas, matplotlib, seaborn) in Google Colab, Power BI