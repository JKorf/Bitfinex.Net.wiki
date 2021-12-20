*[generated documentation]*  
*Bitfinex account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>DeleteAlertAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-alert-del](https://docs.bitfinex.com/reference#rest-auth-alert-del)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexSuccessResult>> DeleteAlertAsync(string symbol, decimal price, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol of the alert to delete|
|`price`|The price of the alert to delete|
|`ct`|Cancellation token|

*Delete an existing alert*  

</p>
</details>

***

<details>
<summary>
<b>Get30DaySummaryAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-summary](https://docs.bitfinex.com/v1/reference#rest-auth-summary)  
</summary>
<p>

```C#  
Task<WebCallResult<Bitfinex30DaySummary>> Get30DaySummaryAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get 30-day summary on trading volume and margin funding*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountInfoAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-account-info](https://docs.bitfinex.com/v1/reference#rest-auth-account-info)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexAccountInfo>> GetAccountInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get information about your account*  

</p>
</details>

***

<details>
<summary>
<b>GetAlertListAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-alerts](https://docs.bitfinex.com/reference#rest-auth-alerts)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexAlert>>> GetAlertListAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the list of alerts*  

</p>
</details>

***

<details>
<summary>
<b>GetAvailableBalanceAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-calc-order-avail](https://docs.bitfinex.com/reference#rest-auth-calc-order-avail)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexAvailableBalance>> GetAvailableBalanceAsync(string symbol, OrderSide side, decimal rate, WalletType type, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`side`|Buy or sell|
|`rate`|The rate/price|
|`type`|The wallet type|
|`ct`|Cancellation token|

*Calculates the available balance for a symbol at a specific rate*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-wallets](https://docs.bitfinex.com/reference#rest-auth-wallets)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexWallet>>> GetBalancesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get all balances*  

</p>
</details>

***

<details>
<summary>
<b>GetBaseMarginInfoAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-info-margin](https://docs.bitfinex.com/reference#rest-auth-info-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexMarginBase>> GetBaseMarginInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the base margin info*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-deposit](https://docs.bitfinex.com/v1/reference#rest-auth-deposit)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexDepositAddress>> GetDepositAddressAsync(string asset, WithdrawWallet toWallet, [Optional] bool? forceNew, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get address for|
|`toWallet`|The type of wallet the deposit is for|
|`forceNew`|If true a new address will be generated (previous addresses will still be valid)|
|`ct`|Cancellation token|

*Gets a deposit address for an asset*  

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
<b>GetLedgerEntriesAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-ledgers](https://docs.bitfinex.com/reference#rest-auth-ledgers)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexLedgerEntry>>> GetLedgerEntriesAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? category, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to check the ledger for|
|`startTime`|Start time of the data to return|
|`endTime`|End time of the data to return|
|`limit`|Max amount of results|
|`category`|Filter by category, see https://docs.bitfinex.com/reference#rest-auth-ledgers|
|`ct`|Cancellation token|

*Get changes in your balance for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetMovementsAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-movements](https://docs.bitfinex.com/reference#rest-auth-movements)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BitfinexMovement>>> GetMovementsAsync([Optional] string? symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get history for|
|`ct`|Cancellation token|

*Get the withdrawal/deposit history*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolMarginInfoAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-info-margin](https://docs.bitfinex.com/reference#rest-auth-info-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexMarginSymbol>> GetSymbolMarginInfoAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the info for|
|`ct`|Cancellation token|

*Get the margin info for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetUserInfoAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-info-user](https://docs.bitfinex.com/reference#rest-auth-info-user)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexUserInfo>> GetUserInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets information about the user associated with the api key/secret*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalFeesAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-fees](https://docs.bitfinex.com/v1/reference#rest-auth-fees)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWithdrawalFees>> GetWithdrawalFeesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get withdrawal fees for this account*  

</p>
</details>

***

<details>
<summary>
<b>SetAlertAsync</b>  

[https://docs.bitfinex.com/reference#rest-auth-alert-set](https://docs.bitfinex.com/reference#rest-auth-alert-set)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexAlert>> SetAlertAsync(string symbol, decimal price, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to set the alert for|
|`price`|The price to set the alert for|
|`ct`|Cancellation token|

*Set an alert*  

</p>
</details>

***

<details>
<summary>
<b>WalletTransferAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-transfer-between-wallets](https://docs.bitfinex.com/v1/reference#rest-auth-transfer-between-wallets)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexTransferResult>> WalletTransferAsync(string asset, decimal quantity, WithdrawWallet fromWallet, WithdrawWallet toWallet, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`fromWallet`|The wallet to remove funds from|
|`toWallet`|The wallet to add funds to|
|`ct`|Cancellation token|

*Transfers funds from one wallet to another*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://docs.bitfinex.com/v1/reference#rest-auth-withdrawal](https://docs.bitfinex.com/v1/reference#rest-auth-withdrawal)  
</summary>
<p>

```C#  
Task<WebCallResult<BitfinexWithdrawalResult>> WithdrawAsync(string withdrawType, WithdrawWallet wallet, decimal quantity, [Optional] string? address, [Optional] string? accountNumber, [Optional] string? bankSwift, [Optional] string? bankName, [Optional] string? bankAddress, [Optional] string? bankCity, [Optional] string? bankCountry, [Optional] string? paymentDetails, [Optional] bool? expressWire, [Optional] string? intermediaryBankName, [Optional] string? intermediaryBankAddress, [Optional] string? intermediaryBankCity, [Optional] string? intermediaryBankCountry, [Optional] string? intermediaryBankAccount, [Optional] string? intermediaryBankSwift, [Optional] string? accountName, [Optional] string? paymentId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`withdrawType`|The type of funds to withdraw|
|`wallet`|The wallet to withdraw from|
|`quantity`|The quantity to withdraw|
|`address`|The destination of the withdrawal|
|`accountNumber`|The account number|
|`bankSwift`|The SWIFT code of the bank|
|`bankName`|The bank name|
|`bankAddress`|The bank address|
|`bankCity`|The bank city|
|`bankCountry`|The bank country|
|`paymentDetails`|Message for the receiver|
|`expressWire`|Whether it is an express wire withdrawal|
|`intermediaryBankName`|Intermediary bank name|
|`intermediaryBankAddress`|Intermediary bank address|
|`intermediaryBankCity`|Intermediary bank city|
|`intermediaryBankCountry`|Intermediary bank country|
|`intermediaryBankAccount`|Intermediary bank account|
|`intermediaryBankSwift`|Intermediary bank SWIFT code|
|`accountName`|The name of the account|
|`paymentId`|Hex string for Monero transaction|
|`ct`|Cancellation token|

*Withdraw funds from Bitfinex, either to a crypto currency address or a bank account*  
*All withdrawals need the withdrawType, wallet and quantity parameters*  
*CryptoCurrency withdrawals need the address parameters, the paymentId can be used for Monero as payment id and for Ripple as tag*  
*Wire withdrawals need the bank parameters. In some cases your bank will require the use of an intermediary bank, if this is the case, please supply those fields as well.*  

</p>
</details>
