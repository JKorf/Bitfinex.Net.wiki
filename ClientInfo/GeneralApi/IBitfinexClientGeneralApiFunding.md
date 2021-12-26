### IBitfinexClientGeneralApiFunding
`BitfinexClient > GeneralApi > Funding`  
*[generated documentation]*  
*Bitfinex funding endpoints.*
  

***

<details>
<summary>
<b>CancelFundingOfferAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-cancel-funding-offer](https://docs.bitfinex.com/reference#rest-auth-cancel-funding-offer)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWriteResult<BitfinexFundingOffer>>> CancelFundingOfferAsync(long offerId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`offerId`|The id of the offer to cancel|
|`ct`|Cancellation token|

*Cancels an existing Funding Offer based on the offer ID entered.*  

</p>
</details>

***

<details>
<summary>
<b>CancelOfferAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-cancel-offer](https://docs.bitfinex.com/v1/reference#rest-auth-cancel-offer)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexOffer>> CancelOfferAsync(long offerId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`offerId`|The id of the offer to cancel|
|`ct`|Cancellation token|

*Cancel an offer*  

</p>
</details>

***

<details>
<summary>
<b>CloseMarginFundingAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-close-margin-funding](https://docs.bitfinex.com/v1/reference#rest-auth-close-margin-funding)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexFundingContract>> CloseMarginFundingAsync(long swapId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`swapId`|The id to close|
|`ct`|Cancellation token|

*Close margin funding*  

</p>
</details>

***

<details>
<summary>
<b>GetActiveFundingOffersAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-offers](https://docs.bitfinex.com/reference#rest-auth-funding-offers)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFundingOffer>>> GetActiveFundingOffersAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to return the funding offer for|
|`ct`|Cancellation token|

*Get the active funding offers*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingCreditsAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-credits](https://docs.bitfinex.com/reference#rest-auth-funding-credits)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFundingCredit>>> GetFundingCreditsAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the funding credits for|
|`ct`|Cancellation token|

*Get the funding credits*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingCreditsHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-credits-hist](https://docs.bitfinex.com/reference#rest-auth-funding-credits-hist)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFundingCredit>>> GetFundingCreditsHistoryAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the funding credits history*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingInfoAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-info-funding](https://docs.bitfinex.com/reference#rest-auth-info-funding)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexFundingInfo>> GetFundingInfoAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the info for|
|`ct`|Cancellation token|

*Get funding info for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingLoansAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-loans](https://docs.bitfinex.com/reference#rest-auth-funding-loans)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFunding>>> GetFundingLoansAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the funding loans for|
|`ct`|Cancellation token|

*Get the funding loans*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingLoansHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-loans-hist](https://docs.bitfinex.com/reference#rest-auth-funding-loans-hist)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFunding>>> GetFundingLoansHistoryAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the funding loan history*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingOfferHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-offers-hist](https://docs.bitfinex.com/reference#rest-auth-funding-offers-hist)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFundingOffer>>> GetFundingOfferHistoryAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the funding offer history*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingTradesHistoryAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-funding-trades-hist](https://docs.bitfinex.com/reference#rest-auth-funding-trades-hist)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexFundingTrade>>> GetFundingTradesHistoryAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get history for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the funding trades history*  

</p>
</details>

***

<details>
<summary>
<b>GetOfferAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-offer-status](https://docs.bitfinex.com/v1/reference#rest-auth-offer-status)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexOffer>> GetOfferAsync(long offerId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`offerId`|The id of the offer to cancel|
|`ct`|Cancellation token|

*Cancel an offer*  

</p>
</details>

***

<details>
<summary>
<b>NewOfferAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-new-offer](https://docs.bitfinex.com/v1/reference#rest-auth-new-offer)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexOffer>> NewOfferAsync(string asset, decimal quantity, decimal price, int period, FundingType direction, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`quantity`|The quantity|
|`price`|Rate to lend or borrow at in percent per 365 days (0 for FRR)|
|`period`|Number of days|
|`direction`|Direction of the offer|
|`ct`|Cancellation token|

*Submit a new offer*  

</p>
</details>

***

<details>
<summary>
<b>SubmitFundingOfferAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-submit-funding-offer](https://docs.bitfinex.com/reference#rest-auth-submit-funding-offer)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWriteResult<BitfinexFundingOffer>>> SubmitFundingOfferAsync(FundingOrderType fundingOrderType, string symbol, decimal quantity, decimal rate, int period, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fundingOrderType`|Order Type (LIMIT, FRRDELTAVAR, FRRDELTAFIX).|
|`symbol`|Symbol for desired pair (fUSD, fBTC, etc..).|
|`quantity`|Quantity (positive for offer, negative for bid).|
|`rate`|Daily rate.|
|`period`|Time period of offer. Minimum 2 days. Maximum 120 days.|
|`ct`|Cancellation token|

*Submit a new funding offer.*  

</p>
</details>
