## Understanding the strategies config 
`GAIN`/`BUY_LEVEL`: These are your fallbacks, all strategies must pass these gate
keepers first. But they are also your safety belt; a fast moving coin 
may end up with you selling at an extreme loss if these weren't in place.
- `BUY_LEVEL` uses `EMA (length=4 and length=8)` to determine when to buy. If a 
coin is `BUY_LEVEL%` below the lowest EMA line, Gunbot will start using a 
strategy to determine when to buy.
- It is common to see `BUY_LEVEL' around 3-5, but special cases exist.
- `GAIN` is the percentage ABOVE the purchase price where Gunbot will start using
a strategy to determine when to sell.
- It is common to see `GAIN` set around 2-4, but special cases exist.

## GAIN strategy

GAIN strategy: This strategy uses `BUY_LEVEL` and `GAIN` alone to set the buy and
sell prices. Once you pass the fallbacks, Gunbot will issue orders to your 
exchange. Simple and straight forward, but doesn't take advantage of big
swings in prices.

## STEPGAIN strategy

`STEPGAIN` strategy: Like `GAIN`, this strategy uses `EMA(4)` and `EMA(8)` to 
determine when to buy and sell. This strategy is useful for coins that have
some predictable volitility. Each level acts as a milestone, where Gunbot
waits for the price to exceed that level, and then buys/sells when it crosses
that level again. Since EMA is continuously calculated, this allows Gunbot
to ride a coin all the way down until it turns around. [Forum post about the STEPGAIN strategy (with pictures!)](https://gunthy.org/index.php?topic=3.0)

Example: We have a coin that swings by about 5% each day, you might set your
`BUYLVL1-3` to `3/4/5.5` and `SELLLVL1-3` to `1/3/5`. If that coin drops by 3%
below the lowest EMA line, Gunbot will speed up and track it closely. If
the coin turns around, Gunbot will put in a reasonable buy order as soon as 
it crosses the 3% below mark on the way back up. If it continues to go down
past 5.5%, Gunbot will put in the buy order once the coin goes back up to 
5.5%. The same happens if you use `STEPGAIN` to sell.

## BB strategy

BB strategy: In this strategy, instead of using `EMA(4)` and `EMA(8)`, Gunbot
uses Bollinger Bands with `length=4, ema=false, stddev=2` (or thereabouts).
`LOW_BB`/`HIGH_BB` are the percent from the lower/upper band that you want Gunbot
to act at. Can be negative. 100% is the full length of the band, so 50/50 is touching in the middle. 
This is a nice, effective strategy as long as you have good `GAIN`/`BUY_LEVEL` fallbacks.
Since BB is continuously calculated, this allows Gunbot to ride a coin all 
the way down until it turns around. [Forum post about BB strategy with pictures](https://gunthy.org/index.php?topic=193.0)

Example: Say we're watching a coin and using BB as our buy strategy with
`LOW_BB` set to 50. The coin drops precipitously and gets below 50% of the 
bottom line on the Bollinger Band; Gunbot starts paying attention now, and
will purchase the coin if it's headed back up and crosses that 50% line
again. 

## Bear vs Bull movements

You might expect that you would set `BUY_LEVEL`/`GAIN` or `LOW_BB`/`HIGH_BB`
to be the same value, but that would only work if the market was moving
exactly sideways (which is pretty rare). This is why you'll see the configs
below with much lower buy levels than sell levels; this ensures that when
the market is Bearish (going down) you won't lose money - but you also won't 
gain when the market is Bullish (going up). 

So, you have a couple options: 

1. Select your coins very carefully and adjust frequently to only have
bullish coins. This allows you to have more aggressive settings. For this, 
you might set `BUY_LEVEL`/`GAIN` to `2/4`. That's double the profit, but will lose
money in a bear market. [Forum post about picking successful coins](https://gunthy.org/index.php?topic=4.0)

1. Grab all the coins and use lopsided settings so you only buy way below
the EMA line. For this, you might set BUY_LEVEL/GAIN to 5/2. That's a 
consistent 2% gain, but it only activates when a coin drops by a huge amount.
Almost all of the configs below use this strategy because it's safe to give
to newcomers.
