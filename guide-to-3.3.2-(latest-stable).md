//-----------------------------------------------
// Instructions for this file
//-----------------------------------------------
// This file will provide the basis for all the more specific files. All the 
// options set in here will be used by `config.js` files unless they're 
// overridden in that file.
//
// If you want to affect all coins at once, edit this file; you don't need to 
// reboot the bots though, they'll see that the config changed.
//-----------------------------------------------

var config = {
//===============================================
// Understanding the strategies config 
//===============================================
// GAIN/BUY_LEVEL: These are your fallbacks, all strategies must pass these gate
// keepers first. But they are also your safety belt; a fast moving coin 
// may end up with you selling at an extreme loss if these weren't in place.
// - BUY_LEVEL uses EMA (length=4 and length==8) to determine when to buy. If a 
// coin is BUY_LEVEL% below the lowest EMA line, Gunbot will start using a 
// strategy to determine when to buy.
// - It is common to see BUY_LEVEL around 3-5, but special cases exist.
// - GAIN is the percentage ABOVE the purchase price where Gunbot will start using
// a strategy to determine when to sell.
// - It is common to see GAIN set around 2-4, but special cases exist.

//-----------------------------------------------
// GAIN strategy
//-----------------------------------------------
// GAIN strategy: This strategy uses BUY_LEVEL and GAIN alone to set the buy and
// sell prices. Once you pass the fallbacks, Gunbot will issue orders to your 
// exchange. Simple and straight forward, but doesn't take advantage of big
// swings in prices.

//-----------------------------------------------
// STEPGAIN strategy
//-----------------------------------------------
// STEPGAIN strategy: Like GAIN, this strategy uses EMA(4) and EMA(8) to 
// determine when to buy and sell. This strategy is useful for coins that have
// some predictable volitility. Each level acts as a milestone, where Gunbot
// waits for the price to exceed that level, and then buys/sells when it crosses
// that level again. Since EMA is continuously calculated, this allows Gunbot
// to ride a coin all the way down until it turns around.
// Example: We have a coin that swings by about 5% each day, you might set your
// BUYLVL1-3 to 3/4/5.5 and SELLLVL1-3 to 1/3/5. If that coin drops by 3%
// below the lowest EMA line, Gunbot will speed up and track it closely. If
// the coin turns around, Gunbot will put in a reasonable buy order as soon as 
// it crosses the 3% below mark on the way back up. If it continues to go down
// past 5.5%, Gunbot will put in the buy order once the coin goes back up to 
// 5.5%. The same happens if you use STEPGAIN to sell.
// Blog post with pictures: https://gunthy.org/index.php?topic=3.0

//-----------------------------------------------
// BB strategy
//-----------------------------------------------
// BB strategy: In this strategy, instead of using EMA(4) and EMA(8), Gunbot
// uses Bollinger Bands with `length=4, ema=false, stddev=2` (or thereabouts).
// LOW_BB/HIGH_BB are the percent from the lower/upper band that you want Gunbot
// to act at. Can be negative. 100 is the center band (not 50). This is a nice,
// effective strategy as long as you have good GAIN/BUY_LEVEL fallbacks.
// Since BB is continuously calculated, this allows Gunbot to ride a coin all 
// the way down until it turns around.
// Example: Say we're watching a coin and using BB as our buy strategy with
// LOW_BB set to 50. The coin drops precipitously and gets below 50% of the 
// bottom line on the Bollinger Band; Gunbot starts paying attention now, and
// will purchase the coin if it's headed back up and crosses that 50% line
// again. 
// Blog post with pictures: https://gunthy.org/index.php?topic=193.0

//-----------------------------------------------
// Bear vs Bull movements
//-----------------------------------------------
// You might expect that you would set BUY_LEVEL/GAIN or LOW_BB/HIGH_BB
// to be the same value, but that would only work if the market was moving
// exactly sideways (which is pretty rare). This is why you'll see the configs
// below with much lower buy levels than sell levels; this ensures that when
// the market is Bearish (going down) you won't lose money - but you also won't 
// gain when the market is Bullish (going up). 
// 
// So, you have a couple options: 
// 1. Select your coins very carefully and adjust frequently to only have
// bullish coins. This allows you to have more aggressive settings. For this, 
// you might set BUY_LEVEL/GAIN to 2/4. That's double the profit, but will lose
// money in a bear market.
// Blog post with pictures: https://gunthy.org/index.php?topic=4.0
// 2. Grab all the coins and use lopsided settings so you only buy way below
// the EMA line. For this, you might set BUY_LEVEL/GAIN to 5/2. That's a 
// consistent 2% gain, but it only activates when a coin drops by a huge amount.
// Almost all of the configs below use this strategy because it's safe to give
// to newcomers.

//-----------------------------------------------
// Example of GAIN strategy
//-----------------------------------------------
// Super easy, conservative strategy. Buy at 5% below EMA, sell it at
// 2% above the bought price. None of the other settings should do anything,
// but we set them to sane-ish defaults in case we change the strategy and
// forget to update the config.
//-----------------------------------------------
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'GAIN',
// LOW_BB: 40, // Won't be used, but set to a sane value
// BUYLVL1: 4.5, // Won't be used, but set to a sane value
// BUYLVL2: 5.5, // Won't be used
// BUYLVL3: 6, // Won't be used
// 
// GAIN: 2, 
// SELL_STRATEGY: 'GAIN',
// HIGH_BB: 40, // Won't be used, but set to a sane value
// SELLLVL1: 1.5, // Won't be used, but set to a sane value
// SELLLVL2: 3, // Won't be used
// SELLLVL3: 9, // Won't be used

//-----------------------------------------------
// Example of BB/BB strategy
//-----------------------------------------------
//-----------------------------------------------
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'BB',
// LOW_BB: 40, 
// BUYLVL1: 4.5, // Won't be used, but set to a sane value
// BUYLVL2: 5.5, // Won't be used
// BUYLVL3: 6, // Won't be used
// 
// GAIN: 2,
// SELL_STRATEGY: 'BB',
// HIGH_BB: 40, 
// SELLLVL1: 1.5, // Won't be used, but set to a sane value
// SELLLVL2: 3, // Won't be used
// SELLLVL3: 9, // Won't be used

//-----------------------------------------------
// Example of STEPGAIN/STEPGAIN strategy
//-----------------------------------------------
//-----------------------------------------------
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'STEPGAIN',
// LOW_BB: 40, // Won't be used, but set to a sane value
// BUYLVL1: 4.5, 
// BUYLVL2: 5.5,
// BUYLVL3: 6,
// 
// GAIN: 2,
// SELL_STRATEGY: 'STEPGAIN',
// HIGH_BB: 40, // Won't be used, but set to a sane value
// SELLLVL1: 1.5, 
// SELLLVL2: 3,
// SELLLVL3: 9,

//-----------------------------------------------
// Example of BB/STEPGAIN strategy
//-----------------------------------------------
//-----------------------------------------------
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'BB',
// LOW_BB: 40, 
// BUYLVL1: 4.5, // Won't be used, but set to a sane value
// BUYLVL2: 5.5, // Won't be used
// BUYLVL3: 6, // Won't be used
// 
// GAIN: 2,
// SELL_STRATEGY: 'STEPGAIN',
// HIGH_BB: 40, // Won't be used, but set to a sane value
// SELLLVL1: 1.5, 
// SELLLVL2: 3,
// SELLLVL3: 9,

//===============================================
// Some real-life examples (submissions welcome!)
//===============================================

//-----------------------------------------------
// Example of GAIN/STEPGAIN (Stolen from Cryptokeeper)
//-----------------------------------------------
// This seems like a very reasonable config which emphasizes quick and obvious
// purchases and long upswings. Very conservative.
//-----------------------------------------------
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'GAIN',
// LOW_BB: 25, // Won't be used, but set to a sane value
// BUYLVL1: 5.5, // Won't be used
// BUYLVL2: 20, // Won't be used
// BUYLVL3: 40, // Won't be used

// GAIN: 2,
// SELL_STRATEGY: 'STEPGAIN',
// HIGH_BB: 25, // Won't be used, but set to a sane value
// SELLLVL1: 1.5,
// SELLLVL2: 3,
// SELLLVL3: 9,

//-----------------------------------------------
// Example of GAIN/STEPGAIN
//-----------------------------------------------
// My current config that I'm playing with
//-----------------------------------------------
BUY_LEVEL: 2,
BUY_STRATEGY: 'STEP',
LOW_BB: 25, // Won't be used, but set to a sane value
BUYLVL1: 2, // Won't be used
BUYLVL2: 3.5, // Won't be used
BUYLVL3: 5, // Won't be used

GAIN: 2,
SELL_STRATEGY: 'STEPGAIN',
HIGH_BB: 25, // Won't be used, but set to a sane value
SELLLVL1: 2,
SELLLVL2: 3,
SELLLVL3: 5,

//-----------------------------------------------
// Example of Pingpong (Generally not used)
//-----------------------------------------------
// This is rarely used, but if you know you want buy or sell at exactly one
// value. Usually this is an override situation, but most exchanges let you
// do LIMIT orders, so this hasn't found a lot of use lately.
//-----------------------------------------------
// PINGPONG_BUY: 0.12345678, 
// BUY_LEVEL: 5,
// BUY_STRATEGY: 'PINGPONG',
// LOW_BB: 40, 
// BUYLVL1: 4.5, // Won't be used, but set to a sane value
// BUYLVL2: 5.5,
// BUYLVL3: 6,
// 
// PINGPONG_SELL: 0.12345678, 
// GAIN: 2,
// SELL_STRATEGY: 'PINGPONG',
// HIGH_BB: 40, 
// SELLLVL1: 1.5, // Won't be used, but set to a sane value
// SELLLVL2: 3,
// SELLLVL3: 9,

BTC_TRADING_LIMIT: 0.01,// max amount of BTC balance to use for each pair	
SECURITY_MARGIN: 99, // sell all balance if currency decreases x% after you bought it 
MIN_VOLUME_TO_BUY: 0.0005,  // bitrex min volume 

//-----------------------------------------------
//   STARTUP OPTIONS
//-----------------------------------------------
MAX_LATEST_PRICES: 100, // limit of latest prices to analyze to determine if price is growing or falling. Gunthar says this should be > 300.
MAX_LATEST_DIRECTIONS: 90, // limit of latest price directions, used in supergun detection
MAX_LATEST_PRICES_TREND: 30,
MAX_LAST_ORDERS: 50,// keeping last orders bought
PERIOD: 15,// candlestick period. This must be 15.
SAVEFILE_SUFFIX: '-save.json',
//-----------------------------------------------
//  PRIMARY SETTINGS
DEFAULT_MARKET_NAME:'bittrex',