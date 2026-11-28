# Phishing URL Detection with Machine Learning

Research question: How accurately can simple machine-learning models detect phishing URLs from URL features alone, and how much does their detection drop when a phishing URL is slightly changed?

Dataset:T. Tiwari, Phishing Site URLs dataset from Kaggle . 549,346 URLs originally; 507,192 after cleaning; 100,000 randomly sampled for the experiments (22,444 phishing, 77,556 safe).

Method: 12 URL-based features (length, dots, hyphens, digits, special characters, subdomains, "@" symbol, IP host, query parameters, suspicious words). 80/20 stratified train/test split with a fixed random seed. Models: Logistic Regression and Random Forest (scikit-learn).

Main results:
- Random Forest: accuracy 0.895, precision 0.832, recall 0.667, F1 0.741
- Logistic Regression: accuracy 0.846, precision 0.893, recall 0.359, F1 0.512
- Robustness test: adding one harmless query string to phishing URLs dropped Random Forest detection from 66.7% to 39.1%, so URL-only models are easy to fool.

How to run: open the notebook in Google Colab, upload the dataset CSV, run the cells in order.

Limitations: Only URL features were used (no page content or domain age). One dataset only. Only simple changes were tested, not a real attacker. The same domain may appear in both train and test sets, which can make scores look better than real-world performance.
