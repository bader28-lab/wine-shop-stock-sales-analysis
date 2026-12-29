# Wine Shop Stock and Sales Analysis in Python

**Can an online wine shop trust its data, and where does its money sit?** Three exports that do not talk to each other (ERP, WordPress shop, mapping table) audited, joined without losing or duplicating a product, then analysed: price outliers, revenue concentration, stock value, margins and correlations. Reviewed after delivery, with four conclusions corrected.

### Open online: [Presentation](https://bader.page/wine-shop-stock-sales-analysis/) &nbsp;·&nbsp; [Interactive notebook](https://bader.page/wine-shop-stock-sales-analysis/web/notebook.html)

[![Revenue and stock share by category](images/05_stock_vs_ca.png)](https://bader.page/wine-shop-stock-sales-analysis/)

Project 6 of the OpenClassrooms Data Analyst program · Deliverables are in French.

## Business context

BottleNeck (case study) sells premium wines, champagnes and spirits online. Its product data lives in two tools: the ERP (prices, stock, purchase prices) and the WordPress shop (sales, product pages), linked by a mapping table maintained by hand. The sales manager asks to:

1. Check the quality of the three exports and list what must be corrected.
2. Join them into one table per product.
3. Analyse prices and detect outliers, then revenue, stock, margins and correlations, for the management committee.

Sales cover one month (October).

## Key results

Figures from the notebook, on 825 ERP products, 714 of them sold online.

- **Champagne holds 41% of the stock value for 9% of revenue.** It has the lowest margin of the main categories (39% median markup against 61% for wine) and 18 of the 20 products with the most months of stock, up to 31 months at the October pace.
- **There is no 20/80 rule**: 61% of the online catalogue makes 80% of the €143,680 October revenue, and the top 20% of products makes 40%. Revenue rests on a long tail of wines sold in small quantities.
- **48 products are on sale online with no stock**, so orders can be taken that cannot be served. One champagne is sold at €12.65 for a purchase price of €77.48, almost certainly a typo.
- **Stock is worth €298,628 at purchase price** (17,822 bottles), 7% of it on products that have no web page.
- **Stock and sales move together** (Spearman 0.76), but the data cannot tell which drives which: stock most likely follows sales through replenishment, so it does not support "more stock, more sales".

## Data

| File | Content | Grain | Rows | Published |
|---|---|---|---|---|
| `erp.xlsx` | Sale price, stock, stock status, purchase price, online flag | One row per product | 825 | Yes |
| `web.xlsx` | WordPress export: SKU, October sales, product name and type | Product pages, image attachments and empty rows | 1,513 (716 product pages) | Yes |
| `liaison.xlsx` | Mapping between ERP `product_id` and web SKU | One row per ERP product | 825 | Yes |

Case study data provided by OpenClassrooms. The web export contains product descriptions only, no customer data.

## Approach

| Decision | Why |
|---|---|
| Anomalies logged in a register, not silently fixed | Every correction needs a business owner. The register (`results/registre_anomalies.csv`) is the list to send back |
| Stock status recomputed from quantity | It is derived data: recomputing it removes the inconsistency instead of patching two rows |
| Left joins from the ERP, with `validate=` | The ERP is the product reference: each product keeps one row. `validate` fails loudly on a duplicated key instead of multiplying rows |
| Product pages without SKU removed before the join | pandas matches empty keys with each other: the 91 products without a web ID would otherwise each pick up these 2 pages |
| SKU and web ID compared as text | Codes mix numbers and text (`13127-1`, `bon-cadeau-25-euros`) and have no fixed length |
| Negative prices excluded from price statistics | They are typos on products withdrawn from the site, and would distort the mean and the Z-score threshold |
| Z-score and IQR compared | Prices are skewed to the right. IQR makes no symmetry assumption, the Z-score does |
| Pareto computed on products sold online | Products that could not be sold online do not belong in the denominator |
| Spearman next to Pearson | Sales and prices are very skewed. Rank correlation is robust to a few extreme products |
| Months of stock only where there were sales | Stock divided by zero sales is not a number of months. Unsold stock is reported apart |

### After delivery

I rewrote the notebook after the defense (the delivered one followed the course template, 218 cells). What changed:

- **Pareto**: the delivered figure ("52.6% of the catalogue makes 80% of revenue") divided by the 825 ERP products, 111 of which are not sold online. On the 714 products sold online it is 61%.
- **Join**: the delivered notebook read the 91 extra rows of its first join as an outdated mapping table. They came from pandas matching empty keys with each other; the mapping table was fine.
- **Correlations**: the delivered reading ("insufficient stock limits revenue") gave a direction the data cannot show. The rewrite adds Spearman and states the likely reverse causality.
- **Stock value**: negative stocks now count as zero instead of reducing the total (€298,628 instead of €298,556).
- **Other fixes**: margin by category as a median instead of a mean of extreme values, SKU length no longer treated as an error, one product sold at a loss added to the register.

## Skills

- Audit exports from several systems: keys, types, consistency rules, empty rows
- Join tables safely: join type chosen from the business reference, key validation, trap of empty keys
- Detect outliers with Z-score and IQR, and decide from business context whether they are errors
- Compute revenue, Pareto concentration, stock value, months of stock and markup rates
- Read correlations carefully: Pearson against Spearman, correlation against causation
- Present findings to a non-technical committee

## Tech stack

| Tool | Use |
|---|---|
| Python, pandas, NumPy | Audit, joins, calculations |
| Plotly, Kaleido | Interactive charts and their PNG exports |
| Jupyter | Analysis notebook |

## Repository structure

```
├── notebooks/
│   └── bottleneck_stock_sales_analysis.ipynb   Full analysis, in French
├── data/                     The three exports (erp, web, liaison)
├── results/
│   └── registre_anomalies.csv                Anomalies found and decision for each
├── images/                   Charts exported by the notebook
├── deliverables/
│   └── bottleneck_presentation.pdf           Management committee deck, as delivered
├── web/                      Web version of the notebook, served by GitHub Pages
├── scripts/
│   └── build_html.py                         Builds the web version
└── requirements.txt
```

The deck is the one presented at the defense, so it still shows the delivered figures (52.6% Pareto, €298,556 stock value).

## How to reproduce

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/bottleneck_stock_sales_analysis.ipynb
```

Then run all cells (Kernel, Restart Kernel and Run All Cells). The notebook reads `data/`, rewrites the charts in `images/` and the register in `results/`.

## Limitations

- **One month of sales**: no seasonality or trend. October is a month of preparation for the holidays, so the months of stock are probably understated for slow sellers.
- **Single VAT rate**: prices are converted to excluding VAT at 20%. Olive oil is at 5.5%, so its markup is underestimated, on less than 1% of revenue.
- **Sale price only from the ERP**: discounts and promotions applied on the site are not in the data, so revenue is price times quantity, not cash received.
- **Outliers judged from the product name**: high prices were accepted as premium wines from their names and categories, not checked against supplier invoices.

## Privacy

The web export has a `post_author` column, which holds only internal user IDs (1 and 2). It is not used. No customer data is involved.

## Author

**Bader B.**, Data Analyst in training at OpenClassrooms · [bader.page](https://bader.page) · [LinkedIn](https://www.linkedin.com/in/bader-b-2340a13b6/)
