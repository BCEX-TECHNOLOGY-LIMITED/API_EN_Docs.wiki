## Interface list

Interface type | request method | description
---|--- |---
asset | <a href="#get-balance">POST /api_market/getBalance</a> | get balance
trading pairs | <a href="#get-token-precision">POST /api_market/getTokenPrecision</a> | token precision
market condition | <a href="#K-line">GET /api_market/apiKline</a> | K line
market condition | <a href="#get-24hr-price-for-all-symbles">GET /api_market/getTradeLists</a> | 24hr conditions for all symbols. 
Market condition | <a href="#the-latest-completed-order-of-single-symbol">GET http://static.exas.ai/www.exas.ai/rtdata/symbol/trade.json</a> | latest trade record of single symbol
Market condition | <a href="#get-latest-data-of-trades-of-single-symbol">POST /api_market/getDataOfTradesLatest</a> | list of trade record of single symbol
Market condition | <a href="#deep-market-analysis-of-single-symbol">POST /api_market/market/depth</a> | deep condition of market (single symbol)
User order information | <a href="#place-order">POST /api_market/placeOrder</a> | place order
User order information | <a href="#place-batch-orders">POST /api_market/batchPlaceOrder</a> | place batch orders
User order information | <a href="#track-orders-by-order-number">POST /api_market/getOrdersByOrderNo</a> | get list of orders by order number
User order information | <a href="#cancel-order">POST /api_market/cancelOrder</a> | cancel order
User order information | <a href="#cancel-orders-by-order-number">POST /api_market/batchCancelOrder </a>| cancel batch orders by order numbers (pause) 
User order information | <a href="#get-order-by-order-number">POST /api_market/getOrderByOrderNo</a> | get order by order number
User order information | <a href="#get-list-of-order">POST /api_market/getOrders</a> | get list of user orders
User order information | <a href="#get-the-list-of-unsettled-order">POST /api_market/getOrders</a> | get list of uncompleted oders  
User order information | <a href="#get-list-of-completed-orders">POST /api_market/getTrades</a> | get list of completed orders
User order information | <a href="#user-single-symbol-trading-record">POST /api_market/getTrades</a> |get list of trades of single symbol
Deposit and withdraw | <a href="#search-list-of-deposit">POST /api_market/searchDepositlList</a> | search deposit list
Deposit and withdraw | <a href="#search-list-of-withdraw">POST /api_market/searchWithdrawlList</a> | search withdraw list
## <span id='getBalance'>get balance</span>
### POST /api_market/getBalance
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | int | page number | | 1~10000
size | yes | int | orders on each page | | 1~100

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 3,
        "data": [
            {
                "user_id": 1,
                "org_id": 12,
                "token": "BTC",
                "token_as": "BTC",
                "usable": "0",
                "locked": "0",
                "total": "0"
            },
            {
                "user_id": 1,
                "org_id": 12,
                "token": "ETH",
                "token_as": "ETH",
                "usable": "0",
                "locked": "0",
                "total": "0"
            }
        ]
    }
}
```
**data introduction：**

```
        "data": [
            {
                "user_id": user id,
                "org_id": organization id,
                "token": token name,
                "token_as": token display name,
                "usable": usable asset,
                "locked": locked asset,
                "total": total asset
            }
        ]
```
## <span id='getTokenPrecision'>get token precision<span>
### POST /api_market/getTokenPrecision
**request parameter**

**respond parameter**

```
{
    "USDT": {
        "phy_precision": 8,
        "calc_precision": 8,
        "biz_precision": 4
    },
    "BTC": {
        "phy_precision": 8,
        "calc_precision": 8,
        "biz_precision": 4
    },
    "ETH": {
        "phy_precision": 8,
        "calc_precision": 8,
        "biz_precision": 4
    }
}
```
**data introduction：**

```
    {
        "calc_precision": calculation precision,
        "phy_precision": physical precision,
        "biz_precision": biz precision
    }
```
## <span id='apiKline'>K line</span>
### GET /api_market/apiKline
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
time_type | yes | string | K line type | | 1、5、10、15、30、60、240、1440、10080、43200 
market | yes | string | market | | 
token | yes | string | token name | | 
limit | yes | string | limit amount | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "success",
    "data": [
        {
            "amount": "1",
            "c_price": "100",
            "o_price": "100",
            "min_price": "100",
            "max_price": "100",
            "volume": "0",
            "timestamp": 1535618520000
        },
        {
            "c_price": "100",
            "o_price": "100",
            "min_price": "100",
            "max_price": "100",
            "volume": "0",
            "timestamp": 1535618580000
        }
    ]
}
```
**data introduction**

```
    "data": [
        {
            "amount": trading amount,
            "c_price": closing price,
            "o_price": opening price,
            "min_price": lowest price,
            "max_price": highest price,
            "volume": trading volume,
            "timestamp": timestamp
        }
    ]
```
## <span id='getTradeLists'>get 24hr price for all symbles</span>
### GET /rt/getTradeLists

**request parameter**

**respond parameter**
```
{
    "code": 0,
    "msg": "success",
    "data": {
        "main": {
            "USDT": [
                {
                    "id": 10,
                    "vol": "27337458.015767",
                    "market": "USDT",
                    "market_as": "USDT",
                    "token": "BTC",
                    "token_as": "BTC",
                    "amount": "3826.3038",
                    "max_price": "8002.4452",
                    "min_price": "5075.06",
                    "open_price": "6799",
                    "is_up": "-1",
                    "prev_price": "6634.66",
                    "p_precision": "4",
                    "n_precision": "4",
                    "currency": {
                        "CNY": "45768.321",
                        "KRW": "7447036.4739"
                    },
                    "latest_price": "6633.09",
                    "percent_change": "-0.1348463208"
                },
                {
                    "id": 11,
                    "vol": "607.3851",
                    "market": "USDT",
                    "market_as": "USDT",
                    "token": "ETH",
                    "token_as": "ETH",
                    "amount": "2.23",
                    "max_price": "272.37",
                    "min_price": "272.37",
                    "open_price": "272.37",
                    "is_up": "1",
                    "prev_price": "228.84",
                    "p_precision": "4",
                    "n_precision": "4",
                    "currency": {
                        "CNY": "1876.6293",
                        "KRW": "305349.349473"
                    },
                    "latest_price": "272.37",
                    "percent_change": "0.1902202412"
                }
            ],
            "ETH": [
                {
                    "id": 14,
                    "vol": "0",
                    "market": "ETH",
                    "market_as": "ETH",
                    "token": "QTUM",
                    "token_as": "QTUM",
                    "amount": "0",
                    "max_price": "0.0212",
                    "min_price": "0.0212",
                    "open_price": "0.0212",
                    "is_up": "-1",
                    "prev_price": "0.0222",
                    "p_precision": "8",
                    "n_precision": "4",
                    "currency": {
                        "CNY": "16.512424185",
                        "KRW": "2658.6213073839"
                    },
                    "latest_price": "0.0212",
                    "percent_change": "0"
                }
            ]
        },
        "hot": [
            {
                "id": 14,
                "vol": "0",
                "market": "ETH",
                "market_as": "ETH",
                "token": "QTUM",
                "token_as": "QTUM",
                "amount": "0",
                "max_price": "0.0212",
                "min_price": "0.0212",
                "open_price": "0.0212",
                "is_up": "-1",
                "prev_price": "0.0222",
                "p_precision": "8",
                "n_precision": "4",
                "currency": {
                        "CNY": "16.512424185",
                    "KRW": "2658.6213073839"
                },
                "latest_price": "0.0212",
                "percent_change": "0"
            },
            {
                "id": 10,
                "vol": "27337458.015767",
                "market": "USDT",
                "market_as": "USDT",
                "token": "BTC",
                "token_as": "BTC",
                "amount": "3826.3038",
                "max_price": "8002.4452",
                "min_price": "5075.06",
                "open_price": "6799",
                "is_up": "-1",
                "prev_price": "6634.66",
                "p_precision": "4",
                "n_precision": "4",
                "currency": {
                        "CNY": "45768.321",
                    "KRW": "7447036.4739"
                },
                "latest_price": "6633.09",
                "percent_change": "-0.1348463208"
            }
        ],
        "by_percent":[
            {
                "id": 11,
                "vol": "607.3851",
                "market": "USDT",
                "market_as": "USDT",
                "token": "ETH",
                "token_as": "ETH",
                "amount": "2.23",
                "max_price": "272.37",
                "min_price": "272.37",
                "open_price": "272.37",
                "is_up": "1",
                "prev_price": "228.84",
                "p_precision": "4",
                "n_precision": "4",
                "currency": {
                    "CNY": "1876.6293",
                    "KRW": "305349.349473"
                },
                "latest_price": "272.37",
                "percent_change": "0.1902202412"
            },
            {
                "id": 32,
                "vol": "0.5769332",
                "market": "ETH",
                "market_as": "ETH",
                "token": "ONT",
                "token_as": "ONT",
                "amount": "4",
                "max_price": "0.1442333",
                "min_price": "0.1442333",
                "open_price": "0.1442333",
                "is_up": "1",
                "prev_price": "0.1442",
                "p_precision": "8",
                "n_precision": "4",
                "currency": {
                    "CNY": "112.3415769435",
                    "KRW": "18087.8171987879"
                },
                "latest_price": "0.1442333",
                "percent_change": "0.0002309292"
            }
        ],
        "by_time": [
            {
                "id": 14,
                "vol": "0",
                "market": "ETH",
                "market_as": "ETH",
                "token": "QTUM",
                "token_as": "QTUM",
                "amount": "0",
                "max_price": "0.0212",
                "min_price": "0.0212",
                "open_price": "0.0212",
                "is_up": "-1",
                "prev_price": "0.0222",
                "p_precision": "8",
                "n_precision": "4",
                "currency": {
                        "CNY": "16.512424185",
                    "KRW": "2658.6213073839"
                },
                "latest_price": "0.0212",
                "percent_change": "0"
            },
            {
                "id": 10,
                "vol": "27337458.015767",
                "market": "USDT",
                "market_as": "USDT",
                "token": "BTC",
                "token_as": "BTC",
                "amount": "3826.3038",
                "max_price": "8002.4452",
                "min_price": "5075.06",
                "open_price": "6799",
                "is_up": "-1",
                "prev_price": "6634.66",
                "p_precision": "4",
                "n_precision": "4",
                "currency": {
                    "CNY": "45768.321",
                    "KRW": "7447036.4739"
                },
                "latest_price": "6633.09",
                "percent_change": "-0.1348463208"
            }
        ]
    }
}
```
**data introduction**

```
{
    "code":0,
    "msg":"success",
    "data"{
        "main":{
            "USDT":[ 交易区
                {
                    "id": id,
                    "vol": trade volume,
                    "market": market name,
                    "market_as": market display name,
                    "token": token name,
                    "token_as": token display name,
                    "amount": trade amount,
                    "max_price": max price,
                    "min_price": min price,
                    "open_price": open price,
                    "is_up": ups and downs 1up -1down,
                    "prev_price": prev price,
                    "p_precision": price precision,
                    "n_precision": amount precision,
                    "currency": { fiat reference，
                        "CNY":
                        "KRW":
                    },
                    "latest_price": latest price,
                    "percent_change": ups and downs
                }
            ],
            "ETH":[
            ]
        },
        "hot":[],the four most traded pairs
        "by_percent":[],the four biggest ups and downs traded pairs
        "by_time":[],the latest online traded pair
    }
}
```
## <span id='trade'>the latest completed order of single symbol</span>
### GET http://static.exas.ai/www.exas.ai/rtdata/symbol/trade.json

**request parameter**
For example：
```
http://static.exas.ai/www.exas.ai/rtdata/USDT_BTC/trade.json
```
**respond parameter**

```
[
    {
        "created_at": "2018-08-31 11:26:10",
        "price": "1",
        "amount": "0",
        "volume": "0",
        "dominance": "2"
    },
    {
        "created_at": "2018-08-31 10:26:14",
        "price": "1",
        "amount": "1",
        "volume": "1",
        "dominance": "1"
    }
]
```
**data introdyction**

```
[
    {
        "created_at": creation time,
        "price": price,
        "amount": amount of token,
        "volume": trading volume of token,
        "dominance": dominance 1buyer 2seller
    }
]
```
## <span id='getDataOfTradesLatest'>get latest data of trades of single symbol</span>
### POST /api_market/getDataOfTradesLatest
**request parameter**

Parameter name | essential or not | data type | description | default |range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100
market | yes | string | market | | 
token | yes | string | token name | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "data": [
            {
                "id": 1,
                "created_at": "2018-08-31 10:26:14",
                "price": "1",
                "amount": "1",
                "dominance": "1"
            },
            {
                "id": 2,
                "created_at": "2018-08-31 10:26:14",
                "price": "1",
                "amount": "1",
                "dominance": "1"
            }
        ]
    }
}
```
**data introduction**

```
    "data": [
      {
        "id": completed id,
        "price": price,
        "amount": amount of token,
        "dominance": dominance,
        "created_at": creation time
      }
   ]
```
## <span id='depth'>deep market analysis of single symbol</span>
### POST /api_market/market/depth

**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
market | yes | string | market | | 
token | yes | string | token name | | 

**respond parameter**

```
{
    "status": "ok",
    "ts": "1536551031108",
    "tick": {
        "bids": [
            [
                "2.8",
                "6.32"
            ],
            [
                "2.77",
                "6.72"
            ]
        ],
        "asks": [
            [
                "5.6",
                "2.3"
            ]
        ]
    }
}
```
**data introduction**

```
{
        "bids": [
            [
                "2.8",   //price
                "6.32"   //amount
            ],
            [
                "2.77",  //price
                "6.72"   //amount
            ]
        ],
        "asks": [
            [
                "5.6",   //price
                "2.3"    //amount
            ]
        ]
}
```
## <span id='placeOrder'>place order
### POST /api_market/placeOrder

**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
market_type | yes | string | market type | | 1
market | yes | string | market | | 
token | yes | string | token name | | 
type | yes | string | buy/sell | | 1buy 2sell 
price | yes | string | price | | 
amount | yes | string | amount | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "id": 1,
        "status": 1,
        "order_no": "2018090313134038386500017289",
        "type": "1",
        "market_type": "1",
        "account_id": 6,
        "org_id": 12,
        "user_id": 1,
        "market": "BTC",
        "token": "ETH",
        "price": "0.05",
        "amount": "1",
        "volume": "0.05",
        "matched_amount": "0",
        "matched_volume": "0",
        "avg_price":"0",
        "created_at": "2018-09-03 13:13:40",
        "updated_at": "2018-09-03 13:13:40"
    }
}
```
**data introduction**

```
    "data": {
        "id": order id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now can be 1,
        "account_id_from": payment account id',
        "account_id_to": recipient account id',
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "token": token name,
        "price": price,
        "amount": amount of token,
        "volume": trading volume of token,
        "matched_amount": matched amount of token,
        "matched_volume": match trading volume of token,
        "avg_price": average price of match part of token,
        "created_at": creation time,
        "updated_at": update time
    }
```
## <span id='batchPlaceOrder'>place batch orders</span>
### POST /api_market/batchPlaceOrder
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
data | yes | array | array of orders | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017289",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "token": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:40",
                "updated_at": "2018-09-03 13:13:40"
            },
            {
                "id": 2,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017299",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "token": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:42",
                "updated_at": "2018-09-03 13:13:42"
            }
        ]
    }
}
```
**data introduction**

```
    "data": {
        "id": 订单id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now is 1,
        "account_id_from": payment account id’,
        "account_id_to": recipient account id’,
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "token": token name,
        "price": price,
        "amount": amount of token,
        "volume": trading volume of token,
        "matched_amount": matched amount of token,
        "matched_volume": matched trading volume of token,
        "avg_price": average price of the matched part of token,
        "created_at": creation time,
        "updated_at": update time
    }
```
## <span id='getOrdersByOrderNo'>track orders by order number</span>
### POST /api_market/getOrdersByOrderNo
**request parameter**

parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
arr_order_no | yes | array | status,format：['2018090313134038386500017289','2018090313134038386500017345'] | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017289",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:40",
                "updated_at": "2018-09-03 13:13:40",
                "unmatched_amount": "1"
            },
            {
                "id": 2,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017299",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:42",
                "updated_at": "2018-09-03 13:13:42",
                "unmatched_amount": "1"
            }
        ]
    }
}
```

**data introduction**
```
    "data": {
        "id": order id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now is 1,
        "account_id_from": payment account id',
        "account_id_to": recipient account id',
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "market_as": market display name,
        "token": token name,
        "token_as": token display name,
        "price": token price,
        "amount": amount of token,
        "volume": trading volum of token,
        "matched_amount": matched amount of token,
        "matched_volume": matched trading volume of token,
        "unmatched_amount": unmatched amount of token,
        "avg_price": average price of matched part of token,
        "created_at": creation time,
        "updated_at": update time
    }
```
## <span id='cancelOrder'>cancel order</span>
### POST /api_market/cancelOrder

**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
order_nos | yes | json   | order number | | ["2018091315164516313901209422","2018091315164516313901209644"]

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": null
}
```
## <span id='batchCancelOrder'>cancel orders by order number</span>
### POST /api_market/batchCancelOrder
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
order_nos | yes | array | group of order number | | ['2018090414105069206400047564','2018090414105069206400047211']

**respond parameter**

```
{
    "code": 0,
    "msg": "successful"
}
```
## <span id='getOrderByOrderNo'>get order by order number</span>
### POST /api_market/getOrderByOrderNo
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
order_no | yes | string | order number | | 
**response parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "id": 1,
        "status": 1,
        "order_no": "2018090313134038386500017289",
        "type": "1",
        "market_type": "1",
        "account_id": 6,
        "org_id": 12,
        "user_id": 1,
        "market": "BTC",
        "market_as": "BTC",
        "token": "ETH",
        "token_as": "ETH",
        "price": "0.05",
        "amount": "1",
        "volume": "0.05",
        "matched_amount": "0",
        "matched_volume": "0",
        "avg_price":"0",
        "created_at": "2018-09-03 13:13:40",
        "updated_at": "2018-09-03 13:13:40"
        "unmatched_amount":"0"
    }
}
```
**data introduction**

```
    "data": {
        "id": order id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now is 1,
        "account_id_from": payment account id’,
        "account_id_to": recipient account id',
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "market_as": market display name,
        "token": token name,
        "token_as": token diaplsy name",
        "price": price,
        "amount": amount of token,
        "volume": trading volume of token,
        "matched_amount": matched amount of token,
        "matched_volume": matched amount of token,
        "unmatched_amount": unmatched amount of token,
        "avg_price": average price of matched part of token,
        "created_at": creation time,
        "updated_at": update time
    }
```
## <span id='getOrders'>get list of order</span>
### POST /api_market/getOrders
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100
type | no | string | type | | 1buy 2sell 
market | no | string | market | | 
token | no | string | token name | | 
status | no | array | status, format：[0,1,2,3] | | 0canceled 1created 2matching 3completed
begin_time | no | string | begin time， for example: 2018-08-20 00:00:00； must work with end_time| | 
end_time | no | string | end time， for example: 2018-08-21 23:59:59；must work with start_time | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017289",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:40",
                "updated_at": "2018-09-03 13:13:40",
                "unmatched_amount": "1"
            },
            {
                "id": 2,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017299",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:42",
                "updated_at": "2018-09-03 13:13:42",
                "unmatched_amount": "1"
            }
        ]
    }
}
```
**data introduction**

```
    "data": {
        "id": order id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now is 1,
        "account_id_from": payment account id',
        "account_id_to": recipient account id',
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "market_as": market display name,
        "token": token name,
        "token_as": token display name,
        "price": price,
        "amount": amount of token,
        "volume": volume of token,
        "matched_amount": matched amount of token,
        "matched_volume": matched volume of token,
        "unmatched_amount": unmatched amount of token,
        "avg_price": average price of matched part of token,
        "created_at": creation time,
        "updated_at": update time
    }
```
## <span id='getOrders_unsettled'>get the list of unsettled order</span>
### POST /api_market/getOrders
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page | | 1~10000
size | yes | string | orders on each page | | 1~100
status | no | array | status(1unmatched 2matching) | | [1,2]

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017289",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:40",
                "updated_at": "2018-09-03 13:13:40",
                "unmatched_amount": "1"
            },
            {
                "id": 2,
                "status": 1,
                "type": 1,
                "market_type": 1,
                "order_no": "2018090313134038386500017299",
                "account_id": 6,
                "user_id": 1,
                "org_id": 12,
                "market": "BTC",
                "market_as": "BTC",
                "token": "ETH",
                "token_as": "ETH",
                "price": "0.05",
                "amount": "1",
                "volume": "0.05",
                "matched_amount": "0",
                "matched_volume": "0",
                "avg_price":"0",
                "created_at": "2018-09-03 13:13:42",
                "updated_at": "2018-09-03 13:13:42",
                "unmatched_amount": "1"
            }
        ]
    }
}
```
**data说明**

```
    "data": {
        "id": order id,
        "status": status 0canceled 1created 2matching 3completed,
        "order_no": order number,
        "type": type 1buy 2sell,
        "market_type": market type  value for now is 1,
        "account_id_from":payment account id',
        "account_id_to": recipient account id',
        "org_id": organization id,
        "user_id": user id,
        "market": market,
        "maket_as": market display name,
        "token": token name,
        "token_as": token diaplsy name,
        "price": price,
        "amount": amount of token,
        "volume": volume of token,
        "matched_amount": matched amount of token,
        "matched_volume": matched amount of token,
        "unmatched_amount": unmatched amount of token,
        "avg_price": average price of matched part of token,
        "created_at": creation time,
        "updated_at": update time,
    }
```

## <span id='getTrades'>get list of completed orders</span>
### POST /api_market/getTrades
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100
type | no | string | type | | 1buy 2sell 
market | no | string | market | | 
token | no | string | token name | | 
begin_time | no | string | begin time， example: 2018-08-20 17:59:33； must work with end_time | | 
end_time | no | string | end time， example: 2018-08-31 17:59:33； must work with start_time | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "trade_no": "2243534656575453445453343423",
                "buy_order_id": 1,
                "buy_order_no": "2243534656575453445453343465",
                "sell_order_id": 1,
                "sell_order_no": "12135647586799657463241324",
                "dominance": 1,
                "buyer_user_id": 1,
                "seller_user_id": 2,
                "org_id": 12,
                "trade_strategy": 1,
                "market": "ETH",
                "market_as": "ETH",
                "token": "BTC",
                "token_as": "BTC",
                "price": "10.00000000",
                "amount": "1.00000000",
                "volume": "1.00000000",
                "created_at": "1970-01-01 08:00:01",
                "updated_at": "2018-08-29 10:19:12"
            },
            {
                "id": 2,
                "trade_no": "2243534656575453445453345523",
                "buy_order_id": 1,
                "buy_order_no": "2243534656575453445453343472",
                "sell_order_id": 1,
                "sell_order_no": "12135647586799657463241367",
                "dominance": 1,
                "buyer_user_id": 1,
                "seller_user_id": 2,
                "org_id": 12,
                "trade_strategy": 1,
                "market": "ETH",
                "market_as": "ETH",
                "token": "BTC",
                "token_as": "BTC",
                "price": "10.00000000",
                "amount": "1.00000000",
                "volume": "1.00000000",
                "created_at": "1970-01-01 08:00:01",
                "updated_at": "2018-08-29 10:19:12"
            }
        ]
    }
}
```
**data introduction**

```
        "data": {
            "id": 1,
            "trade_no": completed order number,
            "buy_order_id": buy order id,
            "buy_order_no": buy order number,
            "sell_order_id": sell order id,
            "sell_order_no": sell order number,
            "dominance": dominance,
            "buyer_user_id": buyer user id,
            "seller_user_id": seller user id,
            "org_id": organization id,
            "trade_strategy": trade strategy 1 limit order,
            "market": market,
            "market_as": market display name,
            "token": token name,
            "token_as": token display name,
            "price": price,
            "amount": amount of token,
            "volume": trading volume of token,
            "created_at": creation time,
            "updated_at": update time,
        }

```
## <span id='getTrades_single'>user single symbol trading record</span>
### POST /api_market/getTrades
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100
market | no | string | market | | 
token | no | string | token name | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "successful",
    "data": {
        "count": 10,
        "data": [
            {
                "id": 1,
                "trade_no": "2243534656575453445453343423",
                "buy_order_id": 1,
                "buy_order_no": "2243534656575453445453343465",
                "sell_order_id": 1,
                "sell_order_no": "12135647586799657463241324",
                "dominance": 1,
                "buyer_user_id": 1,
                "seller_user_id": 2,
                "org_id": 12,
                "trade_strategy": 1,
                "market": "ETH",
                "market_as": "ETH",
                "token": "BTC",
                "token_as": "BTC",
                "price": "10.00000000",
                "amount": "1.00000000",
                "volume": "1.00000000",
                "created_at": "1970-01-01 08:00:01",
                "updated_at": "2018-08-29 10:19:12"
            },
            {
                "id": 2,
                "trade_no": "2243534656575453445453345523",
                "buy_order_id": 1,
                "buy_order_no": "2243534656575453445453343472",
                "sell_order_id": 1,
                "sell_order_no": "12135647586799657463241367",
                "dominance": 1,
                "buyer_user_id": 1,
                "seller_user_id": 2,
                "org_id": 12,
                "trade_strategy": 1,
                "market": "ETH",
                "market_as": "ETH",
                "token": "BTC",
                "token_as": "BTC",
                "price": "10.00000000",
                "amount": "1.00000000",
                "volume": "1.00000000",
                "created_at": "1970-01-01 08:00:01",
                "updated_at": "2018-08-29 10:19:12"
            }
        ]
    }
}
```
**data introduction**

```
        "data": {
            "id": 1,
            "trade_no": completed order number,
            "buy_order_id": buy order id,
            "buy_order_no": buy order number,
            "sell_order_id": sell order id,
            "sell_order_no": sell order number,
            "dominance": dominance,
            "buyer_user_id": buyer user id,
            "seller_user_id": seller user id,
            "org_id": organization id,
            "trade_strategy": trade strategy  1 limit order,
            "market": market,
            "market_as": market display name,
            "token": token name,
            "token_as": token display name,
            "price": price,
            "amount": amount of token,
            "volume": trading volume of token,
            "created_at": creation time,
            "updated_at": update time,
        }

```
## <span id='searchDepositList'>search list of deposit</span>
### POST /api_market/searchDepositList
**request parameter**

Parameter name | essential or not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100 
token | yes | string | token name, can be empty | | 
begin_time | yes | string | begin time， example: 2018-08-20 17:59:33，can be empty；must work with end_time | | 
end_time | yes | string | end time， example: 2018-08-31 17:59:33，can be empty; must work with begin_time | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "data": [
            {
                "id": 1,
                "user_id": 1,
                "org_id": 12,
                "account_id": 1,
                "token": "BTC",
                "token_as": "BTC",
                "amount": "1",
                "blockchain_tx_id": "ardtyuijuytredsasdfg",
                "deposit_no": "123456789765432133453",
                "address": "aSDFGUIYTREWAaertyrewasSDFGHJK",
                "confirm_count": 0,
                "status": 1,
                "created_at": "2018-09-03 17:23:20",
                "updated_at": "2018-09-03 17:24:24"
            },
            {
                "id": 2,
                "user_id": 1,
                "org_id": 12,
                "account_id": 1,
                "token": "BTC",
                "token_as": "BTC",
                "amount": "2",
                "blockchain_tx_id": "Awedtyuiuyfgdsa",
                "deposit_no": "345678985432132446577",
                "address": "asertyuiouytredasdrtyuiuytfdssasdfgh",
                "confirm_count": 12,
                "status": 5,
                "created_at": "2018-09-03 17:24:18",
                "updated_at": "2018-09-03 17:24:18"
            }
        ],
        "count": 2
    }
```
**data introduction：**
```
        "data": {
            "id": deposit order id,
            "user_id": user id,
            "org_id": organization id,
            "account_id": account id,
            "token": token name,
            "token_as": token display name,
            "amount": amount,
            "blockchain_tx_id": txid,
            "deposit_no": deposit order number,
            "address": deposit address,
            "confirm_count": confirm count,
            "status": status 1created 5completed,
            "created_at": creation time,
            "updated_at": update time,
        }
```
## <span id='searchWithdrawalList'>search list of withdraw</span>
### POST /api_market/searchWithdrawalList
**request parameter**

Parameter name | essential of not | data type | description | default | range
---|---|---|---|---|---
page | yes | string | page number | | 1~10000
size | yes | string | orders on each page | | 1~100
token | yes | string | token name, can be empty | | 
begin_time | yes | string | begin time， example: 2018-08-20 17:59:33，can be empty ；must work with end_time | | 
end_time | yes | string | end time， example: 2018-08-31 17:59:33，can be empty ； must work with begin_time | | 

**respond parameter**

```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "data": [
            {
                "id": 1,
                "user_id": 1,
                "org_id": 12,
                "account_id": 6,
                "fee_account_id": 3,
                "token": "BTC",
                "token_as": "BTC",
                "fee_token": "BTC",
                "protocol": 2,
                "amount": "",
                "apply_amount": "1",
                "blockchain_tx_id": null,
                "network_fee": "0.01",
                "withdrawal_no": "2018090317160306293300011976",
                "address_to": "1QT6UzFLZHtQKhWqUEXJgPWY1j5QevxfRk",
                "address_from": "ertyuiytrewrtyui987654ewsdftyu876t5rdsf1s",
                "fee_address": "ertyuiytrewrtyui987654ewsdftyu876t5rdsf1s",
                "reason": null,
                "confirm_count": 0,
                "status": 1,
                "created_at": "2018-09-03 17:16:03",
                "updated_at": "2018-09-03 17:16:03"
            }
        ],
        "count": 1
    }
```
**data introduction：**
```
        "data": {
            "id": withdraw order id,
            "user_id": user id,
            "org_id": organization id,
            "account_id": account id,
            "fee_account_id": fee account id,
            "token": token name,
            "token_as": token display name,
            "fee_token": fee token name,
            "protocol": protocal,
            "amount": withdraw amount,
            "apply_amount": applied amount,
            "blockchain_tx_id": txid,
            "network_fee": network fee,
            "withdrawal_no": withdraw order number,
            "address_to": address to,
            "address_from": address from,
            "fee_address": fee address,
            "reason": auditing reason,
            "confirm_count": confirm count,
            "status": status 0not audited 1audited 2wallet deployed 3mining fee generated 4first block generated 5completed 6auditing failed 7cancel,
            "created_at": creation time,
            "updated_at":update time,
        }
```