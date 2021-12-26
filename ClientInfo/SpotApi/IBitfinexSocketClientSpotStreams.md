### IBitfinexSocketClientSpotStreams
`BitfinexClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Bitfinex spot streams*
  

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-cancel](https://docs.bitfinex.com/reference#ws-auth-input-order-cancel)  
</summary>
<p>

```C#  
Task<CallResult<BitfinexOrder>> CancelOrderAsync(long orderId);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to cancel|

*Cancels an order*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi](https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrdersAsync(IEnumerable<long> orderIds);  
```  

|Parameter|Description|
|---|---|
|`orderIds`|The order ids to cancel|

*Cancels multiple orders based on their order ids*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersByClientOrderIdsAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi](https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrdersByClientOrderIdsAsync(Dictionary<long,DateTime> clientOrderIds);  
```  

|Parameter|Description|
|---|---|
|`clientOrderIds`|The client order ids to cancel, listed as (clientOrderId, Day) pair. ClientOrderIds are unique per day, so timestamp should be provided|

*Cancels multiple orders based on their clientOrderIds*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersByGroupIdAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-cancel](https://docs.bitfinex.com/reference#ws-auth-input-order-cancel)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrdersByGroupIdAsync(long groupOrderId);  
```  

|Parameter|Description|
|---|---|
|`groupOrderId`|The group id to cancel|

*Cancels multiple orders based on their groupId*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersByGroupIdsAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi](https://docs.bitfinex.com/reference#ws-auth-input-order-cancel-multi)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrdersByGroupIdsAsync(IEnumerable<long> groupOrderIds);  
```  

|Parameter|Description|
|---|---|
|`groupOrderIds`|The group ids to cancel|

*Cancels multiple orders based on their groupIds*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-new](https://docs.bitfinex.com/reference#ws-auth-input-order-new)  
</summary>
<p>

```C#  
Task<CallResult<BitfinexOrder>> PlaceOrderAsync(OrderType type, string symbol, decimal quantity, [Optional] long? groupId, [Optional] long? clientOrderId, [Optional] decimal? price, [Optional] decimal? priceTrailing, [Optional] decimal? priceAuxiliaryLimit, [Optional] decimal? priceOcoStop, [Optional] OrderFlags? flags, [Optional] string? affiliateCode);  
```  

|Parameter|Description|
|---|---|
|`type`|The type of the order|
|`symbol`|The symbol the order is for|
|`quantity`|The quantity of the order, positive for buying, negative for selling|
|`groupId`|Group id to assign to the order|
|`clientOrderId`|Client order id to assign to the order|
|`price`|Price of the order|
|`priceTrailing`|Trailing price of the order|
|`priceAuxiliaryLimit`|Auxiliary limit price of the order|
|`priceOcoStop`|Oco stop price of the order|
|`flags`|Additional flags|
|`affiliateCode`|Affiliate code for the order|

*Places a new order*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBalanceUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-wallets](https://docs.bitfinex.com/reference#ws-auth-wallets)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBalanceUpdatesAsync(Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexWallet>>>> walletHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`walletHandler`|Data handler for wallet updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to wallet information updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToFundingUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-funding-offers](https://docs.bitfinex.com/reference#ws-auth-funding-offers)  
[https://docs.bitfinex.com/reference#ws-auth-funding-credits](https://docs.bitfinex.com/reference#ws-auth-funding-credits)  
[https://docs.bitfinex.com/reference#ws-auth-funding-loans](https://docs.bitfinex.com/reference#ws-auth-funding-loans)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToFundingUpdatesAsync(Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexFundingOffer>>>> fundingOfferHandler, Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexFundingCredit>>>> fundingCreditHandler, Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexFunding>>>> fundingLoanHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fundingOfferHandler`|Subscribe to funding offer updates. Can be null if not interested|
|`fundingCreditHandler`|Subscribe to funding credit updates. Can be null if not interested|
|`fundingLoanHandler`|Subscribe to funding loan updates. Can be null if not interested|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to funding information updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-public-candles](https://docs.bitfinex.com/reference#ws-public-candles)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<IEnumerable<BitfinexKline>>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`interval`|The interval of the klines|
|`handler`|The handler for the data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to kline updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-public-books](https://docs.bitfinex.com/reference#ws-public-books)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, Precision precision, Frequency frequency, int length, Action<DataEvent<IEnumerable<BitfinexOrderBookEntry>>> handler, [Optional] Action<DataEvent<int>>? checksumHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`precision`|The precision of the updates|
|`frequency`|The frequency of updates|
|`length`|The range for the order book updates, either 25 or 100|
|`handler`|The handler for the data|
|`checksumHandler`|The handler for the checksum, can be used to validate a order book implementation|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to order book updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToRawOrderBookUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-public-raw-books](https://docs.bitfinex.com/reference#ws-public-raw-books)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToRawOrderBookUpdatesAsync(string symbol, int limit, Action<DataEvent<IEnumerable<BitfinexRawOrderBookEntry>>> handler, [Optional] Action<DataEvent<int>>? checksumHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`limit`|The range for the order book updates|
|`handler`|The handler for the data|
|`checksumHandler`|The handler for the checksum, can be used to validate a order book implementation|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to raw order book updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-public-ticker](https://docs.bitfinex.com/reference#ws-public-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<BitfinexStreamSymbolOverview>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`handler`|The handler for the data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to ticker updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-public-trades](https://docs.bitfinex.com/reference#ws-public-trades)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<IEnumerable<BitfinexTradeSimple>>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`handler`|The handler for the data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to public trade updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToUserTradeUpdatesAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-trades](https://docs.bitfinex.com/reference#ws-auth-trades)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToUserTradeUpdatesAsync(Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexOrder>>>> orderHandler, Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexTradeDetails>>>> tradeHandler, Action<DataEvent<BitfinexSocketEvent<IEnumerable<BitfinexPosition>>>> positionHandler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderHandler`|Data handler for order updates. Can be null if not interested|
|`tradeHandler`|Data handler for trade execution updates. Can be null if not interested|
|`positionHandler`|Data handler for position updates. Can be null if not interested|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to trading information updates*  

</p>
</details>

***

<details>
<summary>
<b>UpdateOrderAsync</b>  

[https://docs.bitfinex.com/reference#ws-auth-input-order-update](https://docs.bitfinex.com/reference#ws-auth-input-order-update)  
</summary>
<p>

```C#  
Task<CallResult<BitfinexOrder>> UpdateOrderAsync(long orderId, [Optional] decimal? price, [Optional] decimal? quantity, [Optional] decimal? delta, [Optional] decimal? priceAuxiliaryLimit, [Optional] decimal? priceTrailing, [Optional] OrderFlags? flags);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to update|
|`price`|The new price of the order|
|`quantity`|The new quantity of the order|
|`delta`|The delta to change|
|`priceAuxiliaryLimit`|the new aux limit price|
|`priceTrailing`|The new trailing price|
|`flags`|The new flags|

*Updates an order*  

</p>
</details>
