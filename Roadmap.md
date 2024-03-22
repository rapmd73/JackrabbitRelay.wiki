# Roadmap

Here is a list of what's finishd (and working), what currently being worked on (and proabably broken), and what I would like to accomplish in the future.

## In Progress

1. Testing and bug fixing: the plight of bugs... seems never-ending
1. Spot margin markets

## Finished

1. Version 2
   1. Mimic virtual exchange (open alpha)
      1. Program included to scan for allowable public APIs
      1. Program included to build mimic.cfg fromavailable list of exchanges with public API
      1. Program included to inspect a pair in a Mimic wallet (uses 0 balance approach)
   1. Proxy framework (partially complete)
      1. Markets
      1. Ticker
      1. OHLCV
      1. Orderboook
   1. Distrubuted lock manager/memory data store
   1. Improve suppprt for previous completed cryptocurrency exchanges
   1. Rebuild entire frameork to allow expandability of additional exchanges/brokers
      1. Now allows unlimited API's to be added
      1. Placing orders on spot cryptocurrency markets
      1. Placing orders on futures cryptocurrency markets
      1. Support for forex broker OANDA (REST API)
      1. Logging fully separated by exchange/broker, account, and asset
      1. DSR (duplicate signal remover) converted to Version 2
      1. Tester converted to Version 2
      1. Improve limit order processing and management
      1. Improve ledger system
      1. Convert Version 1 programs to Version 2
   1. Conditional orders: undergoing prototype testing
   1. Advanced gridbot for OANDA
1. Version 1 (**Obsolete**)
   1. Robust REST API server with payload processing. Current supported platforms,
      1. TradingView
      1. any JSON compliant payload (custom bot)
   1. Supports 100+ cryptocurrency exchanges
   1. Infinite gridbot (Equilibrium)
   1. Traditional gridbot (Procurator)

## Future Plans (Not in any particular order)

1. Add proxy framework from diverse distrubited functionality
1. Add advanced gridbot for cryptocurrency market
1. Add support to pull ledger data into spreadsheet format for tax/legal needs
1. Add support for MetaTrader 5
1. MetaTrader 4
1. MetaTrader 5
1. NinjaTrader
1. Add support (REST API)
   1. Finandy
   1. Robinhood
   1. Interactive Brokers
   1. Forex(.com)
   1. Trader Workstation (TWS)
   1. Saxo Bank
   1. IG Labs (IG)
   1. LiteForex
   1. XMarkets
   1. 24Option
   1. TD Ameritrade (questionable, bought out by Schwab, API may go away)
1. Add web based configuration framework
1. Add FIX protocol
