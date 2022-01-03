*[generated documentation]*  
`BitfinexClient > SpotApi `  
*Spot API endpoints*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IBitfinexClientSpotApiAccount](https://github.com/JKorf/Bitfinex.Net/wiki/IBitfinexClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IBitfinexClientSpotApiExchangeData](https://github.com/JKorf/Bitfinex.Net/wiki/IBitfinexClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IBitfinexClientSpotApiTrading](https://github.com/JKorf/Bitfinex.Net/wiki/IBitfinexClientSpotApiTrading) Trading { get; }**  
