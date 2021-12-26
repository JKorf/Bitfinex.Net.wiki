### IBitfinexClientSpotApiExchangeData
`BitfinexClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*Bitfinex exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAssetsAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-conf](https://docs.bitfinex.com/reference#rest-public-conf)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexAsset>>> GetAssetsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of supported assets*  

</p>
</details>

***

<details>
<summary>
<b>GetAveragePriceAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-calc-market-average-price](https://docs.bitfinex.com/reference#rest-public-calc-market-average-price)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexAveragePrice>> GetAveragePriceAsync(string symbol, decimal quantity, [Optional] decimal? rateLimit, [Optional] int? period, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to calculate for|
|`quantity`|The quantity to execute|
|`rateLimit`|Limit to price|
|`period`|Maximum period for margin funding|
|`ct`|Cancellation token|

*Calculate the average execution price*  

</p>
</details>

***

<details>
<summary>
<b>GetForeignExchangeRateAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-calc-foreign-exchange-rate](https://docs.bitfinex.com/reference#rest-public-calc-foreign-exchange-rate)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexForeignExchangeRate>> GetForeignExchangeRateAsync(string asset1, string asset2, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset1`|The first asset|
|`asset2`|The second asset|
|`ct`|Cancellation token|

*Returns the exchange rate for the assets*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingBookAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-public-fundingbook](https://docs.bitfinex.com/v1/reference#rest-public-fundingbook)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexFundingBook>> GetFundingBookAsync(string asset, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to get the book for|
|`limit`|Limit of the results|
|`ct`|Cancellation token|

*Gets the margin funding book*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-candles](https://docs.bitfinex.com/reference#rest-public-candles)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexKline>>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] string? fundingPeriod, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] Sorting? sorting, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the klines for|
|`interval`|The time frame of the klines|
|`fundingPeriod`|The Funding period. Only required for funding candles. Enter after the symbol (trade:1m:fUSD:p30/hist).|
|`limit`|The amount of results|
|`startTime`|The start time of the klines|
|`endTime`|The end time of the klines|
|`sorting`|The way the result is sorted|
|`ct`|Cancellation token|

*Gets klines for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetLastKlineAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-candles](https://docs.bitfinex.com/reference#rest-public-candles)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexKline>> GetLastKlineAsync(string symbol, KlineInterval interval, [Optional] string? fundingPeriod, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the kline for|
|`interval`|The time frame of the kline|
|`fundingPeriod`|The Funding period. Only required for funding candles. Enter after the symbol (trade:1m:fUSD:p30/hist).|
|`ct`|Cancellation token|

*Get the last kline for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetLendsAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-public-lends](https://docs.bitfinex.com/v1/reference#rest-public-lends)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexLend>>> GetLendsAsync(string asset, [Optional] DateTime? startTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to get the book for|
|`startTime`|Return data after this time|
|`limit`|Limit of the results|
|`ct`|Cancellation token|

*Gets the most recent lends*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-book](https://docs.bitfinex.com/reference#rest-public-book)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexOrderBook>> GetOrderBookAsync(string symbol, Precision precision, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the order book for|
|`precision`|The precision of the data|
|`limit`|The amount of results in the book|
|`ct`|Cancellation token|

*Gets the order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetPlatformStatusAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-platform-status](https://docs.bitfinex.com/reference#rest-public-platform-status)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexPlatformStatus>> GetPlatformStatusAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the platform status*  

</p>
</details>

***

<details>
<summary>
<b>GetRawOrderBookAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-book](https://docs.bitfinex.com/reference#rest-public-book)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexOrderBook>> GetRawOrderBookAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`limit`|The amount of results in the book|
|`ct`|Cancellation token|

*Get the raw order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetStatsAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-stats1](https://docs.bitfinex.com/reference#rest-public-stats1)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexStats>>> GetStatsAsync(string symbol, StatKey key, StatSide side, StatSection section, [Optional] Sorting? sorting, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to request stats for|
|`key`|The type of stats|
|`side`|Side of the stats|
|`section`|Section of the stats|
|`sorting`|The way the result should be sorted|
|`ct`|Cancellation token|

*Get various stats for the symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolDetailsAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-public-symbol-details](https://docs.bitfinex.com/v1/reference#rest-public-symbol-details)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexSymbolDetails>>> GetSymbolDetailsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets details of all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-public-symbols](https://docs.bitfinex.com/v1/reference#rest-public-symbols)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<string>>> GetSymbolsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-ticker](https://docs.bitfinex.com/reference#rest-public-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexSymbolOverview>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get data for|
|`ct`|Cancellation token|

*Returns basic market data for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-tickers](https://docs.bitfinex.com/reference#rest-public-tickers)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexSymbolOverview>>> GetTickersAsync([Optional] IEnumerable<string>? symbols, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to get data for|
|`ct`|Cancellation token|

*Returns basic market data for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-public-trades](https://docs.bitfinex.com/reference#rest-public-trades)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexTradeSimple>>> GetTradeHistoryAsync(string symbol, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] Sorting? sorting, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trades for|
|`limit`|The amount of results|
|`startTime`|The start time to return trades for|
|`endTime`|The end time to return trades for|
|`sorting`|The way the result is sorted|
|`ct`|Cancellation token|

*Get recent trades for a symbol*  

</p>
</details>
