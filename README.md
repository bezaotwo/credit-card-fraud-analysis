# Credit Card Fraud & Customer Segmentation Analysis

A payments analytics project on the synthetic Sparkov dataset (1.30M transactions, Jan 2019 – Jun 2020).
It covers data cleaning, feature engineering, EDA, customer segmentation and a fraud detection model, and ends with concrete recommendations for an issuer and a merchant.

## Questions
1. When and where does fraud happen?
2. What kinds of customers does a bank have, and what should it do with each?
3. Can a simple model flag fraud, and what does it cost in false declines?

## Approach
| Step | What I did |
|---|---|
| Load & inspect | 1,296,675 rows, no duplicates, fraud rate 0.579% (7,506 cases) |
| Cleaning | Dropped IDs/names/address columns, removed the "fraud_" merchant prefix, converted dates |
| Features | Hour, weekday, weekend, age at purchase, haversine customer-merchant distance, amount bucket |
| EDA | Spend and fraud *rate* (not counts) by category and hour, amount distribution on a log scale |
| Segmentation | Per-card features, scaled KMeans (k=4, chosen with elbow + silhouette), segment names and issuer actions |
| Fraud model | Time-based split (train Jan 2019–Mar 2020, test Apr–Jun 2020), Logistic Regression vs Decision Tree, `class_weight='balanced'` |

## Charts
![Fraud rate by hour](images/fraud-rate-by-hour.png)
![Fraud rate by category](images/fraud-rate-by-category.png)

## Key findings
- **Night (22:00–03:59):** 23.5% of transactions but 84.8% of fraud by count (2.09% vs 0.12% fraud rate).
- **Amounts of $250 or more:** 2.97% of transactions, 74.7% of fraud by count. Combined with night: 0.93% of transactions, 63.4% of fraud.
- **Highest-risk categories:** shopping_net, misc_net, grocery_pos at 1.41–1.76% vs 0.579% average. Together they hold 74.8% of fraud dollars.
- **Light everyday spenders:** 43% of customers, 0.98% fraud rate, 39.8% of all fraud.

## Fraud in dollars
Counts hide the real loss. Fraud is only 0.58% of transactions, but each fraud is large:
- Total fraud value: **$3.99M, or 4.37% of all spend ($91.2M)**, about 7.5× its share of transaction count.
- Average fraud ticket: **$531 vs $68** for a normal transaction.
- Transactions of $250 or more are **74.7% of fraud by count but 98.3% of fraud by dollars**.
- Night transactions are 84.4% of fraud dollars (84.8% by count).

## Recommendations
1. **Step-up authentication for night + $250+ transactions.** This touches only 0.93% of transactions (12,073) and covers 63.4% of fraud cases, where the fraud rate is 39.4%. Use a push approval or OTP rather than a hard decline. Because large amounts hold 98.3% of fraud dollars, this rule protects most of the loss value.
2. **Separate risk thresholds for shopping_net, misc_net and grocery_pos.** Their fraud rates are 2.4–3.0× the 0.579% average. Apply stricter scoring there and use 3-D Secure or tokenisation for online categories. Keep thresholds looser elsewhere to avoid unnecessary declines.
3. **Transaction alerts and limit checks for the light everyday spenders segment.** This group has a 0.98% fraud rate (3.4× the heavy tier's 0.29%) and 39.8% of all fraud. Real-time push notifications and customer-set limits catch fraud early and build trust, which also supports activation offers.

## Model results (test set: Apr–Jun 2020, 198,982 transactions, 1,163 fraud)
| Model | Recall | Precision | F1 | Caught / missed | False alarms |
|---|---|---|---|---|---|
| Logistic Regression | 92.4% | 3.8% | 0.072 | 1,075 / 88 | 27,440 |
| Decision Tree (depth 5) | 95.3% | 9.7% | 0.175 | 1,108 / 55 | 10,371 |

**Why not accuracy?** On the test set, always predicting "not fraud" is **99.42% accurate** (fraud rate there is 0.584%, almost the same as the full-data 0.579%) and catches nothing. The models score 86.2% and 94.8% accuracy but catch 92–95% of fraud.

**What the low precision means for the business.** The Decision Tree raises about 9 false alarms for every real fraud it catches (10,371 vs 1,108), so only about 1 in 10 alerts is genuine. Each false decline risks customer annoyance or card abandonment, lost merchant sales, and extra call-centre cost. So the model should trigger a light check (OTP) and not an automatic decline.

**Not done yet (next step):** threshold tuning with a precision-recall curve. The models use the default 0.5 threshold, so precision could be traded against recall. Also not done: costing false declines against fraud losses, since the dataset has no cost data.

## Limitations
Synthetic data with unusually clean fraud patterns. Real-world performance would be lower. Thresholds and cut-offs (night window, $250, tree depth) were chosen by hand, not tuned. The last month of data is partial (to 21 June 2020). Dollar figures are in the dataset's units and have no real currency meaning.

## Data source
Synthetic Sparkov data generated with [Sparkov Data Generation](https://github.com/namebrandon/Sparkov_Data_Generation). The 1,296,675-row CSV used here (`credit_card_transactions.csv`) is a Kaggle upload of that data. Kaggle link: https://www.kaggle.com/code/mohamedalabasy/credit-card-transactions/notebook
The CSV is not in this repo (354 MB, listed in `.gitignore`).

## Run it
1. Download the CSV and place it next to `analysis.ipynb`.
2. `pip install -r requirements.txt` (Python 3.9)
3. Run all cells in `analysis.ipynb`.
