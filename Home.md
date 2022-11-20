# Jackrabbit Relay

Version 1 documents included in repository. VERSION 2 IS **NOT** READY FOR DOWNLOAD.

Jackrabbit Relay is an API endpoint for stock, forex and cryptocurrency exchanges that accept REST webhooks. 

This software is designed to act as an intermediary between TradingView, or any other REST payload generator, and a broker/exchange for stocks, forex, and cryptocurrencies.

**IMPORTANT**: Read all documentation at least once before trying to install Jackrabbit Relay. Missing any step in the installation can result in errors and/or losses. If you have any problems, please visit the [known issues](https://github.com/rapmd73/JackrabbitRelay/wiki/Known-Issues) section as they may already have been solved or a workaround is available.

**This page outlines the flow of steps in sequence to follow during the installation and setup**.

Support is provided through the [issues](https://github.com/rapmd73/JackrabbitRelay/issues) section of this repository or through the [Jackrabbit support server](https://discord.gg/puZCEDDJdn) on Discord.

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

The **stable-1** branch is a frozen copy of version 1 of Jackrabbit Relay.

**Special Thanks** to the following people for providing me with testing
accounts.

   1. Me4tGrind3r | Jonas
   1. MisterCrease
   1. Riodda
   1. Cozzy
   1. bobo2314
   1. Alca

Having the test accounts really help in tracking issues and solving
problems. If you would like to donate a test account, please DM me of Discord.

## Video

Version 2 videos will be released soon.

Yes, there's videos. Please watch them, then come back here and read
everything. Rinse and repeat as many times as needed :)

[Installing Jackrabbit Relay](https://youtu.be/cvtSHj1ubJs)

[Updating Jackrabbit Relay](https://youtu.be/Yb05lp9BPL4)

[Big update to Jackrabbit Relay](https://youtu.be/27XXZTIWSrw)

[Testing the Jackrabbit Relay Server](https://youtu.be/4l3yMbMc6Wc)

[Relay Extras](https://youtu.be/qXykEckzEgs)

## Supported Exchanges/Brokers

A list of supported exchanges/brokers is located [here](https://github.com/rapmd73/JackrabbitRelay/wiki/Supported-Exchanges-and-Brokers). In total, over 100 exchanges/brokers are supported.

## Requirements

This software requires a VPS with with a minimum of 1 core (2 cores is heavily recomended), 1 gig of RAM (4 recomended), 2 gigs of swap, 40 gigs of SSD storage. This software was developed for the intention of using a VPS to its fullest extent. If you wish to use a virtual environment, please consult your VPS documentation.

Jackrabbit Relay requires Python 3 (version 3.8.10) and pip3. If you do not have pip3, the below link will show you how to install it.

    https://www.linuxscrew.com/install-pip

The command for installation really is very simple and here is the short
version. please be sure you are in route or in your virtual environment
appropriate to the documentation of your VPS. the below command is for
Ubuntu.you will need to use the package manager appropriate to your VPS.

```bash
    apt install python3-pip
```

## Security and firewall

Whitelisting IP addresses and setting up restrictions is solely to the
the responsibility of your native firewall. There is absolutely no way I
can provide any level of security that is even remotely comparable to the
firewall your VPS already comes with. Suggesting such is a severe
misnomer to you and the security of your VPS. Please consult the
documentation of your VPS for establishing your firewall rules.

## Installation

A walk though on [installing and configuring](https://github.com/rapmd73/JackrabbitRelay/wiki/Installation-and-Setup) Jackrabbit Relay can be found [here](https://github.com/rapmd73/JackrabbitRelay/wiki/Installation-and-Setup).

## Updating

Please be sure to update Jackrabbit Relay frequently. Running the `install` command also updates your existing code base with the latest version. Be sure to run `UpdatePlaceOrder` with a list of your exchanges.

```bash
cd /home/GitHub/JackrabbitRelay
./install
./UpdatePlaceOrder binance kucoin
```

The above will update Binance and Kucoin. Use **YOUR** exchanges in the command line. If you are using OANDA only, put nothing after `UpdatePlaceOrder`.

## Configuration files

Information regarding the exchange configuration files can be found
[here](https://github.com/rapmd73/JackrabbitRelay/wiki/Configuration).

## Reboot startup

For Jackrabbit Relay to auto start after a reboot, the following line
needs to be added to your crontab. BE SURE TO CHANGE THE 12345 TO THE
PORT YOU WANT.

```crontab
@reboot ( /home/JackrabbitRelay2/StartJackrabbit 12345 & ) > /dev/null 2>&1
```

If you are running Version 1, be sure to disable or remove thew Version 1 startup from youe crobtab when you upgrade to Version 2.

## Manual startup

Use the following command. Be sure to replace the 12345 with the proper port.

```bash
( /home/JackrabbitRelay2/StartJackrabbit 12345 & ) > /dev/null 2>&1
```

