[← Portfolio](https://github.com/rashadjafarov01)  /  01  /  SQLite

# E-commerce sales

**Which channel delivers the most revenue after refunds?**

Search leads with 98,371 USD after refunds.

![E-commerce sales results](result.svg)



## Method and limits

Simulated line items. One row represents one order. Refunds reverse the full sale. Compare acquisition costs before increasing spend.

## Reproduce

Use Python 3.12 in a fresh virtual environment. From the cloned repository run

```sh
python -m pip install -r requirements.txt
python analysis.py
```

This regenerates the chart and finding.txt. The summary describes the default sample. This portfolio exercise was developed with AI assistance.

[Analysis](analysis.py) · [Chart code](common.py)
