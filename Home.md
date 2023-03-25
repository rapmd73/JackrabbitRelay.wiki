# Jackrabbit Relay

## Introduction

Jackrabbit Relay is an open-source message relay and transformation tool that simplifies communication between distributed systems. Built on top of Apache Camel and RabbitMQ, it provides a flexible and powerful platform for routing, filtering, and transforming messages across different protocols and messaging systems.

With Jackrabbit Relay, users can easily configure message exchanges and queues through a simple YAML configuration file, as well as customize message routing and transformation logic through Java-based DSL or scripting. Jackrabbit Relay also provides features such as dead-letter queues, message redelivery, and configurable retry policies to ensure reliable and fault-tolerant message processing.

Whether it is integrating different systems, distributing data across a network, or building event-driven architectures, Jackrabbit Relay can help users overcome the challenges of message-oriented middleware and simplify the process of exchanging messages across a distributed system.

This software is designed to act as an intermediary between TradingView, or any other REST payload generator, and a broker/exchange for stocks, forex, and cryptocurrencies.

**IMPORTANT**: Read all documentation at least once before trying to install Jackrabbit Relay. Missing any step in the installation can result in errors and/or losses. If you have any problems, please visit the [known issues](https://github.com/rapmd73/JackrabbitRelay/wiki/Known-Issues) section as they may already have been solved or a workaround is available.

**This page outlines the flow of steps in sequence to follow during the installation and setup**.

Support is provided through the [issues](https://github.com/rapmd73/JackrabbitRelay/issues) section of this repository or through the [Jackrabbit support server](https://discord.gg/puZCEDDJdn) on Discord.

## Risks

Understanding risk is crucial in automated algorithmic trading because it helps traders make informed decisions about the potential risks and rewards of their trades. By accurately assessing risk, traders can determine the appropriate level of risk to take on and can develop strategies to manage risk effectively. To learn more about the types of risks that exist in automated trading, please [click here](https://rapmd.net/Risk.shtml).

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

## Special Notice

[Sponsoring](https://github.com/sponsors/rapmd73) Jackrabbit Relay now unlocks access to a **private** repository. Currently, it has a large number of charts and information on the OANDA grid bot, including code updates on a daily bases. ALL GitHub teirs unlock this repository (even the $5 one). The is separate from patreon (Jackrabbit TV) and is **NOT** required. It provides analytical data on the forex markets currently, but will be expanded over time to other markets. This is **ONLY** available by becoming a [GitHub Sponsor](https://github.com/sponsors/rapmd73).

This video demonstrates what's in the private repository,

[#EURUSD | Real profits/market analysis (2023.02.11)](https://youtu.be/wkVHMDkIKQQ)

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

Yes, there's videos. Please watch them, then come back here and read
everything. Rinse and repeat as many times as needed :)  In order of Newest first.

[Deystifying the Jackrabbit Relay PCT table](https://youtu.be/aixrTAz7fHQ)<br>
[Nuances of connecting TradingView](https://youtu.be/mBYgjIJTUBs)<br>
[Installation and setup guide](https://youtu.be/Rwy_CCuXgIs)<br>
[V2 alpha release behind schedule](https://youtu.be/BtBpSEy_RyI)<br>
[Prelude to Jackrabbit Relay, version 2](https://youtu.be/DBesU8xABo8)

## Supported Exchanges/Brokers

A list of supported exchanges/brokers is located [here](https://github.com/rapmd73/JackrabbitRelay/wiki/Supported-Exchanges-and-Brokers). In total, over 100 exchanges/brokers are supported.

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

## Live Trading

At this point, we are ready to live trade. If you are using TradingView, then you'll want to move to [testing your connection](https://github.com/rapmd73/JackrabbitRelay/wiki/Testing-TradingView-connection) with TradingView.
