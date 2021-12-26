### IBitfinexClientSpotApiTrading
`BitfinexClient > SpotApi > Trading`  
*[generated documentation]*  
*Bitfinex trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-cancel-all-orders](https://docs.bitfinex.com/v1/reference#rest-auth-cancel-all-orders)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexResult>> CancelAllOrdersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token<returns></returns>|

*Cancels all open orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-cancel-order](https://docs.bitfinex.com/reference#rest-auth-cancel-order)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWriteResult<BitfinexOrder>>> CancelOrderAsync([Optional] long? orderId, [Optional] long? clientOrderId, [Optional] DateTime? clientOrderIdDate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to cancel|
|`clientOrderId`|The client order id of the order to cancel|
|`clientOrderIdDate`|The date of the client order (year month and day)|
|`ct`|Cancellation token|

*Cancel a specific order*  

</p>
</details>

***

<details>
<summary>
<b>ClaimPositionAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-claim-position](https://docs.bitfinex.com/v1/reference#rest-auth-claim-position)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexPositionV1>> ClaimPositionAsync(long id, decimal quantity, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`id`|The id of the position to claim|
|`quantity`|The (partial) quantity to be claimed|
|`ct`|Cancellation token|

*Claim a position*  

</p>
</details>

***

<details>
<summary>
<b>ClosePositionAsync</b>  

[https://docs.bitfinex.com/v1/reference#close-position](https://docs.bitfinex.com/v1/reference#close-position)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexClosePositionResult>> ClosePositionAsync(long positionId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`positionId`|The id to close|
|`ct`|Cancellation token|

*Close a position*  

</p>
</details>

***

<details>
<summary>
<b>GetActivePositionsAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-positions](https://docs.bitfinex.com/reference#rest-auth-positions)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexPosition>>> GetActivePositionsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the active positions*  

</p>
</details>

***

<details>
<summary>
<b>GetClosedOrdersAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-orders-history](https://docs.bitfinex.com/reference#rest-auth-orders-history)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexOrder>>> GetClosedOrdersAsync([Optional] string? symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the order history for a symbol for this account*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-orders](https://docs.bitfinex.com/reference#rest-auth-orders)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexOrder>>> GetOpenOrdersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the active orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-order-status](https://docs.bitfinex.com/v1/reference#rest-auth-order-status)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexPlacedOrder>> GetOrderAsync(long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The order id of the order to get|
|`ct`|Cancellation token|

*Get the status of a specific order*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderTradesAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-order-trades](https://docs.bitfinex.com/reference#rest-auth-order-trades)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexTradeDetails>>> GetOrderTradesAsync(string symbol, long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol of the order|
|`orderId`|The order Id|
|`ct`|Cancellation token|

*Get the individual trades for an order*  

</p>
</details>

***

<details>
<summary>
<b>GetPositionHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-positions-hist](https://docs.bitfinex.com/reference#rest-auth-positions-hist)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexPositionExtended>>> GetPositionHistoryAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get a list of historical positions*  

</p>
</details>

***

<details>
<summary>
<b>GetPositionsByIdAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-positions-audit](https://docs.bitfinex.com/reference#rest-auth-positions-audit)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexPositionExtended>>> GetPositionsByIdAsync(IEnumerable<string> ids, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ids`|The id's of positions to return|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get positions by id*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-trades](https://docs.bitfinex.com/reference#rest-auth-trades)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexTradeDetails>>> GetUserTradesAsync([Optional] string? symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the trade history for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-submit-order](https://docs.bitfinex.com/reference#rest-auth-submit-order)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWriteResult<BitfinexOrder>>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, decimal quantity, decimal price, [Optional] int? flags, [Optional] int? leverage, [Optional] int? groupId, [Optional] int? clientOrderId, [Optional] decimal? priceTrailing, [Optional] decimal? priceAuxLimit, [Optional] decimal? priceOcoStop, [Optional] DateTime? cancelTime, [Optional] string? affiliateCode, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to place order for|
|`side`|Side of the order|
|`type`|Type of the order|
|`quantity`|The quantity of the order|
|`price`|The price for the order|
|`flags`||
|`leverage`|Set the leverage for a derivative order, supported by derivative symbol orders only. The value should be between 1 and 100 inclusive. The field is optional, if omitted the default leverage value of 10 will be used.|
|`groupId`|Group id|
|`clientOrderId`|Client order id|
|`priceTrailing`|The trailing price for a trailing stop order|
|`priceAuxLimit`|Auxiliary Limit price (for STOP LIMIT)|
|`priceOcoStop`|OCO stop price|
|`cancelTime`|datetime for automatic order cancelation|
|`affiliateCode`|Affiliate code for the order|
|`ct`|Cancellation token|

*Place a new order*  

</p>
</details>
