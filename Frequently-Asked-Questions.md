* [[General Questions|Frequently-Asked-Questions#general-questions]]
* [[Strategy Questions|Frequently-Asked-Questions#strategy-questions]]
* [[Docker Questions|Frequently-Asked-Questions#docker-questions]]
* [[Proxies and Freqtrade Forks Questions|Frequently-Asked-Questions#proxies-and-freqtrade-forks-questions]]
  
***

## General Questions

```Q: Why is my bot not trading?```
> NFI generally only trades when there is an uptrend, it has built in protections. Not trading at some times can be a benefit. Not trading means not losing when the market is literally going to hell.  
> Sometimes the strat doesn't trade for 3-4 days straight. Be patient, don't stop the bot ... let it do it's job.

```Q: My Freqtrade logs show a lot of 429 errors from Kucoin. How can i prevent these errors from occurring?```

> The API of kucoin is still a little buggy at some times. When receiving this error, Freqtrade will retry the call.  
> If you want to work-around this issue, you can consider installing a proxy. (See below)  
> Keep in mind that a proxy will will not completely remove the errors but it will significantly decrease them.

```Q: What is the most optimal VPS setup, can Freqtrade run on a SBC like a Raspberry Pi?```
> Any VPS will do depending on your needs.  
> One freqtrade instance can only utilize a single core. For optimal performance it is recommended to stick to that standard.  
> A Raspberry pi 3b / 4 is suitable for simpler strats, we wouldn't recommend running things like Monigomani or NostalgiaForInfinity on them since the single cpu core speeds are simply not up to the task (they run, but they run slowly compared to x64)

```Q: Why are the results for different exchanges so different? Arent those exchanges roughly following the same trend?```
> Yes, all exchanges follow the same trends but internally they are quite different.  
> Pairs from one exchange to another can differ quite much (that s why arbitrage was born).  
> Simply everything is different like:  
> pairs, volume, volatility inside a candle, trading fees, allowed query weights, ...

```Q: Why are results between backtests and dry/live runs so different?```
> Time is relative, backtests are not constrained by such worldly things.  
> Backtests don't have ticker data so the base is different too  
> Etc. See backtests as an estimation what it could do.  
> Backtest, dry, live. In that order

--- [[Back to Top|Frequently-Asked-Questions]] ---
***

## Strategy Questions

```Q: What are the difference between NFINext, NFINextGen and NFIx?```
> * NFINext can be regarded as NFI7 (or NFI8, but most just call it NFI7.x.x). It is built on a 5 minute timeframe.
> * NFINextGen is a re-write based on NFINext that works with a 15 minute timeframe. NFINextGen is discontinued. It can be seen as NFI9
> * NFIx is a re-rewrite based on NFINextGen that works again with a 5 minute timeframe. It can be seen as NFI10.

```Q: How should i setup NFI with Freqtrade?```
> Clone the NFI git repository outside of your freqtrade directory.  
> Create a symbolic link for the strategy you want to use inside your strategies folder.

```Q: How should i configure ROI in NFI?```
> Don't configure, leave it as is. NFI is not using Freqtrade's ROI. Sell signals are being handled by the strategy.

```Q: How should i configure Stoploss in NFI?```
> Don't configure, leave it as is. NFI is not using Freqtrade's stoplosses. Stoplosses are being handled by the strategy.

```Q: Do I need to Hyperopt the NFi strategy for my stake or exchange?```
> The NFi strategy is manually optimized by the NFi-devs to work on all supported exchanges and is constantly adapted according to the known market trends.

```Q: What coin pairs should I blacklist? What should I whitelist?```
> The strategy recommends a Dynamic Pair list. With 6-7 open slots.  
> Blacklists and dynamic whitelist configurations are listed here: <https://github.com/iterativv/NostalgiaForInfinity/tree/main/configs>


```Q: How often should i update the strategy file?```
> You can update with each change, others like to update once a day or once a week  
> You can also keep an eye out for new releases on <https://github.com/iterativv/NostalgiaForInfinity/releases>  
> It's a matter of what you prefer.

```Q: Should I use limit or market orders?```
> * <https://www.investopedia.com/articles/active-trading/042414/what-makertaker-fees-mean-you.asp>
> * <https://www.investopedia.com/ask/answers/100314/whats-difference-between-market-order-and-limit-order.asp>  
>
> All depends on your taste and what you want from trading.  
> Limit orders (or being a maker) makes into the order book and hence has the "disadvantage" of producing timeouts (since your offer wont be filled by a counter offer of someone /something else. but with limit orders you get cheaper entries / exits.  
> Market orders (or being a taker) on the other hand have the "disadvantage" of paying more since then you go to the cheapest offer that already has a limit (maker) but for that price you always get your order filled.  
> Market orders are sometimes really expensive since when bitcoin for example dips horribly fast, the gap is so huge that it can be several percent of your money, but limit orders would never be filled if you did configure that.  

--- [[Back to Top|Frequently-Asked-Questions]] ---
***

## Docker Questions

```Q: Do i need the docker-compose.yml file from the NFi git repository to run NFi?```
> The docker-compose.yml file in the NFI git repository is there to help the NFI-devs to do some tests and backtesting. It is not needed when you want to use the NFi strat for dry- or live-run.  

--- [[Back to Top|Frequently-Asked-Questions]] ---
***

## Proxies and Freqtrade Forks Questions

```Q: Should I use a proxy?```
> A Proxy is helpful if you are using more bots than your exchange can handle since you could go over the maximum "Query weight" of the API.  
> For Kucoin: It will always complain, their API is still complaining even after a month of them pledging to fix it.  
> You should use a proxy, even for only 1 bot.  
> Examples for exchanges' rules are Binance.com: <https://www.binance.com/en/support/faq/360004492232>  
> All exchanges have their own rules, you should look them up before asking why it gives you timeouts.

```Q: Where can i find a proxy for Kucoin?```
> <https://github.com/mikekonan/freqtrade-proxy>

```Q: Where can i find a proxy for Binance?```
> <https://github.com/nightshift2k/binance-proxy/releases>

```Q: Where can i find a DCA version of Freqtrade?```
> <https://github.com/MunkeyBalls/freqtrade/tree/dca-mqtt-update>  

--- [[Back to Top|Frequently-Asked-Questions]] ---
***
