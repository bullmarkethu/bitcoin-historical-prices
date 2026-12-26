# Bitcoin Historical Prices Dataset

This repository contains historical daily prices of bitcoin in currency pairs BTCUSD and BTCEUR, including open, close, low, and high price (sufficient for drawing daily candles). The data is made available by bullmarket.hu and provided in various formats.

In this repository, you can find datapoints in CSV and JSON, and we also provide a public API under the conditions described in the next section.

# Public bitcoin price API

## Endpoints

**Latest bitcoin price candles data**

| All currency pairs | `GET https://bitcoin.bullmarket.hu/api/candles`             |
| ------------------ | ----------------------------------------------------------- |
| BTCUSD             | `GET https://bitcoin.bullmarket.hu/api/candles?pair=BTCUSD` |
| BTCEUR             | `GET https://bitcoin.bullmarket.hu/api/candles?pair=BTCEUR` |

**Daily closing price of Bitcoin**

| All currencies | `GET https://bitcoin.bullmarket.hu/api/closes`              |
| -------------- | ----------------------------------------------------------- |
| USD            | `GET https://bitcoin.bullmarket.hu/api/closes?currency=USD` |
| EUR            | `GET https://bitcoin.bullmarket.hu/api/closes?currency=EUR` |
| HUF            | `GET https://bitcoin.bullmarket.hu/api/closes?currency=HUF` |


**Rate limiting:** Allowed free tier: 1 request per 15 minutes is allowed

**Restrictions:** You must have a unique user-agent and use a distinct IP address for fetching the data. Since the dataset exposed on the above API endpoints is updated every couple of minutes, there is no point of trying to trick the system, issuing more requests does not yield fresher data. Overloading our endpoints results in permanent IP ban.

# License for personal use

You are free to use our data from this repository for your non-commercial **offline** projects such as single-user trading bots, analysis, personal portfolio managers and so on, with no restrictions.

# License for API or commercial use (CC BY 4.0)

For **commercial use** of either this dataset or our bitcoin-related APIs, please **clearly attribute** [bullmarket.hu](https://bullmarket.hu/) as source.

# Liability

The data is provided as it is. The publisher, bullmarket.hu is not responsible for any damage coming from potential data errors, inconsistencies or data unavailability regarding these datasets.

Also available at: https://www.kaggle.com/datasets/bullmarkethu/bitcoin-historical-prices/data


