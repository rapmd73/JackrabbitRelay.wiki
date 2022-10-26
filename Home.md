# Jackrabbit Relay, Version 2

Version 1 documents includd in repository. VERSION 2 IS **NOT** READY FOR DOWNLOAD.

Jackrabbit Relay is an API endpoint for stock, forex and cryptocurrency exchanges that accept REST webhooks. 

This software is designed to act as an intermediary between TradingView, or any other REST payload generator, and a broker/exchange for stocks, forex, and cryptocurrencies.

## Disclaimer

Please note RAPMD Crypto, LLC ("the Company"), does not provide financial
advice. The Company, and any associated companies, owners, employees,
agents or volunteers, do not hold  themselves out as Commodity Trading
Advisors (“CTAs”) or Authorized Financial Advisors  (“AFAs”). The owners,
publishers, employees and agents are not licensed under securities laws 
to address particular investment situations. No information presented
constitutes a  recommendation to buy, sell or hold any security,
financial product or instrument discussed  therein or to engage in any
specific investment strategy.

All content is for informational purposes only. The content provided
herein is not intended to replace or serve as a substitute for any
legal, tax, investment or other professional advice,  consultation or
service. It is important to do your own analysis before making any
investment  based on your own financial circumstances, investment
objectives, risk tolerance and liquidity needs.

All investments are speculative in nature and involve substantial risk of
loss. The Company does not in any way warrant or guarantee the success of
any action you take in reliance on the  statements, recommendations or
materials. The Company, owners, publishers, employees and  agents are not
liable for any losses or damages, monetary or other that may result from
the  application of information contained within any statements,
recommendations or materials.  Individuals must use their own due
diligence in analyzing featured trading indicators, other trading  tools,
webinars and other educational materials to determine if they represent
suitable and  useable features and capabilities for the individual.

Use this Software at your own risk. It is provided AS IS. The Company
accepts no responsibility or liability for losses incurred through using
this software. While The Company has gone to great lengths to test the
software, if you do find any bugs, please report them to us in the
[Jackrabbit Support Server](https://discord.gg/g93TpbV) or on Github, and
we will sort them out. Remember that risk management is your
responsibility. If you lose your account, that's entirely on you.

Past performance is not indicative of future results. Investments involve
substantial risk. Any past  results provided are intended as examples
only and are in no way a reflection of what an individual  could have
made or lost in the same situation.

## Notes

The **alpha-1** branch is the current active branch. **IT IS NOT STABLE TO USE**. 

Rebuilding of the CCXT interface and adding the OANDA API are currently ongoing. 
The FIX protocol is slated to be assed as well

The **stable-1** branch is a frozen copy of version 1 of Jackrabbit Relay.

The **main** branch is currently frozen.

**Special Thanks** to the following people for providing me with testing
accounts.

   1. Me4tGrind3r | Jonas
   1. MisterCrease
   1. Riodda
   1. Cozzy
   1. bobo2314

Having the test accounts really help in tracking issues and solving
problems. If you would like to donate a test account, please DM me of Discord.

## Video

Yes, there's videos. Please watch them, then come back here and read
everything. Rinse and repeat as many times as needed :)

[Installing Jackrabbit Relay](https://youtu.be/cvtSHj1ubJs)

[Updating Jackrabbit Relay](https://youtu.be/Yb05lp9BPL4)

[Big update to Jackrabbit Relay](https://youtu.be/27XXZTIWSrw)

[Testing the Jackrabbit Relay Server](https://youtu.be/4l3yMbMc6Wc)

[Relay Extras](https://youtu.be/qXykEckzEgs)

## Forex Brokers
### Confirmed working brokers

   1. OANDA

## Cryptocurrency Exchanges
### Confirmed working exchanges

   1. binance
   1. ftx
   1. ftxus
   1. kraken
   1. kucoin

### Theoretically supported

This is a theoretical list. The exchange name listed below is what MUST be
used in your alert message to interact with a given exchange. Some
exchange may NOT work, but I have no way of testing them.

    aax                  ascendex             bequant              bibox                bigone               
    binance              binancecoinm         binanceus            binanceusdm          bit2c                
    bitbank              bitbay               bitbns               bitcoincom           bitfinex             
    bitfinex2            bitflyer             bitforex             bithumb              bitmex               
    bitpanda             bitrue               bitso                bitstamp             bitstamp1            
    bittrex              bitvavo              bl3p                 blockchaincom        btcalpha             
    btcbox               btcmarkets           btctradeua           btcturk              buda                 
    bw                   bybit                bytetrade            coinbase             coinbaseprime        
    coinbasepro          coincheck            coinfalcon           coinmate             coinone              
    coinspot             crex24               cryptocom            currencycom          delta                
    deribit              digifinex            eqonex               equos                exmo                 
    flowbtc              fmfwio               ftx                  ftxus                gateio               
    gemini               hitbtc               hitbtc3              hollaex              idex                 
    independentreserve   indodax              itbit                kraken               kucoin               
    kucoinfutures        kuna                 latoken              latoken1             lbank                
    liquid               luno                 lykke                mercado              mexc                 
    ndax                 novadax              oceanex              paymium              phemex               
    poloniex             qtrade               ripio                stex                 therock              
    tidebit              tidex                timex                vcc                  wazirx               
    xena                 yobit                zaif                 zb                   zipmex               
    zonda                

These exchanges accept only LIMIT orders,

    bitget               bitmart              cdax                 cex                  coinex               
    huobi                huobijp              huobipro             okcoin               okex                 
    okex5                okx                  probit               upbit                wavesexchange        
    whitebit             woo                  

## Requirements

This software requires a VPS with one core, one gig of RAM, 2 gigs of
swap, 40 gigs of SSD storage. This software was developed for the
intention of using a VPS to its fullest extent. If you wish to use a
virtual environment, please consult your VPS documentation.

Jackrabbit Relay requires Python 3 and pip3. If you do not have pip3, the
below link will show you how to install it.

    https://www.linuxscrew.com/install-pip

The command for installation really is very simple and here is the short
version. please be sure you are in route or in your virtual environment
appropriate to the documentation of your VPS. the below command is for
Ubuntu.you will need to use the package manager appropriate to your VPS.

    apt install python3-pip

## Security and firewall

Whitelisting IP addresses and setting up restrictions is solely to the
the responsibility of your native firewall. There is absolutely no way I
can provide any level of security that is even remotely comparable to the
firewall your VPS already comes with. Suggesting such is a severe
misnomer to you and the security of your VPS. Please consult the
documentation of your VPS for establishing your firewall rules.

## Installation

Please be aware that you may need to switch to your root account. Please
follow the necessary instructions provided by your VPS provider. This
document assumes you are already at root level or have your virtual
environment established, both are beyond the scope of this
documentation.

Start with these shell commands

```bash
mkdir -p /home/GitHub
cd /home/GitHub
git clone https://github.com/rapmd73/JackrabbitRelay
```

You now have a copy of the Jackrabbit Relay repository. Now its time to install
everything.

```bash
cd /home/GitHub/JackrabbitRelay
./install
```

At this point the files are installed, but more setup is required before
Relay is ready to run. Configuring the exchanges and crontab need to be
completed next.

## Updating

Please be sure to update Jackrabbit Relay frequently. The following commands can be used to pull the latest code from GitHub:

```bash
cd /home/GitHub/JackrabbitRelay
git pull https://github.com/rapmd73/JackrabbitRelay
```

**IMPORTANT** This only updates the files in the GitHub directory. **IT
DOES NOT OVERWRITE ANY FILES IN THE WORKING DIRECTORIES**

To update code that was installed via the `./install` script, there is also an update script that will do this for you. It also updates the Extras and Equilibrium directories as applicable:

```bash
cd /home/GitHub/JackrabbitRelay
./update
```

## Structure

The Jackrabbit Relay file structure and folder layout is as follows:

| Folder | Description |
| :--- | :--- |
| `/home/JackrabbitRelay/` | This is the main folder |
| `/home/JackrabbitRelay/Base/` | All program files go here |
| `/home/JackrabbitRelay/Config/` | This is where all configuration files are stored |
| `/home/JackrabbitRelay/Data/` | This is where all state tracking files are stored |
| `/home/JackrabbitRelay/Logs/` | All log files go here |
| `/home/JackrabbitRelay/Ledger/` | All ledger files go here |
| `/home/JackrabbitRelay/Statistics/Balances` | Location for exchange balance data for Statistatorium |
| `/home/JackrabbitRelay/Statistics/Charts` | Statistatorium charts |
| `/home/JackrabbitRelay/Extras/Statistics` | Charting programs |

In the base directory (`/home/JackrabbitRelay/Base/`), there are several
files:
| File | Description |
| :--- | :--- |
| `CCXT-PlaceOrder.spot` and `CCXT-PlaceOrder.future` | These are the Order Processors. You actually wont use these files directly, but rather copy them to the actual exchange designated order transactor, for example `PlaceOrder.ftxus.spot` |
| `PlaceOrder.tester.spot` | This is just a dummy test module that you can use to test the connection with TradingView. |
| `JackrabbitRelay` | This is the actual server program that waits for a connection. It should NOT be ran directly, but rather through the RelayLauncher shell script. |
| `RelayLauncher` | This shell script sets the port and launches the server. It is the harness that keeps everything running and is what you place in your CronTab. |

## Configuration files

Information regarding the exchange configuration files can be found
[here](./Documentation/Config.MD).

## Reboot startup

For Jackrabbit Relay to auto start after a reboot, the following line
needs to be added to your crontab. BE SURE TO CHANGE THE 12345 TO THE
PORT YOU WANT.

```crontab
@reboot ( /home/JackrabbitRelay/Base/RelayLauncher 12345 & ) > /dev/null 2>&1
```

## Manual startup

Use the following command. Be sure to replace the 12345 with the proper port.

```bash
( /home/JackrabbitRelay/Base/RelayLauncher 12345 & ) > /dev/null 2>&1
```

