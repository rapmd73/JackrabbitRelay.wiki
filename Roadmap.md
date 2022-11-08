# Roadmap

Here is a list of what's finishd (and working), what currently being worked on (and proabably broken), and what I would like to accomplish in the future.

## Finished

1. Version 1
   1. Robust REST API server with payload processing. Current supported platforms,
      1. TradingView
      1. MetaTrader 4
      1. MetaTrader 5
      1. NinjaTrader
      1. any JSON compliant payload (custom bot)
   1. Supports 100+ cryptocurrency exchanges
   1. Infinite gridbot (Equilibrium)
   1. Traditional gridbot (Procurator)

## In Progress

1. Version 2
   1. Distrubuted lock manager/memory data store (Complete)
   1. Improve suppprt for previous completed cryptocurrency exchanges
   1. Rebuild entire frameork to allow expandability of additional exchanges/brokers
      1. Now allows unlimited API's to be added (Complete)
      1. Placing orders on spot cryptocurrency markets (Complete)
      1. Placing orders on futures cryptocurrency markets (Complete)
      1. Support for forex broker OANDA (REST API), (Complete)
      1. Logging fully separated by exchange/broker, account, and asset (Complete)
      1. DSR (duplicate signal remover) converted to Vwersion 2 (Complete)
      1. Tester converted to Version 2 (Complete)
      1. Improve limit order processing and management (Complete)
      1. Improve ledger system (Complete)
      1. Distrubuted lock manager/memory data store (Complete)buted lock manager/memory data store (Complete)
      1. Convert Version 1 programs to Version 2

## Future Plans

1. Add support (REST API)
   1. Alpaca
   1. Robinhood
   1. TD Ameritrade
1. Add FIX protocol
1. Add FIX compliant brokers (Not in any order)
   1. OANDA
   1. Forex (Gain Capital)
   1. IC Markets
   1. (Added as requested)
