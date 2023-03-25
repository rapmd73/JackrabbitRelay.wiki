# Terms and Definations

This page lists the various terms and definitions used.

## REST API

A REST API (which stands for Representational State Transfer Application Programming Interface) is a way for two different software applications to communicate with each other over the internet. It's a type of web-based interface that uses HTTP (Hypertext Transfer Protocol) to send and receive data.

Think of a REST API like a waiter in a restaurant. You (the client) tell the waiter what you want to order (the request), and the waiter goes to the kitchen (the server) to get your food. When the waiter brings your food back to the table (the response), you can eat it and enjoy it.

In the same way, when you use a REST API, you send a request to a server (like the waiter), and the server sends a response back to you with the data you requested (like the food). The request and response are usually in a format called JSON (JavaScript Object Notation), which is easy for computers to read and understand.

So, a REST API is a way for different software applications to talk to each other over the internet, using HTTP to send and receive data in a JSON format.

## Charting software

Charting software is a type of computer program that allows you to create graphical representations (or charts) of financial market data, such as stock prices, currency exchange rates, or commodity prices. The charts can help you visualize patterns and trends in the data, which can be useful for making informed trading decisions.

Think of charting software like a graph paper that helps you plot data points and draw lines to connect them. However, charting software is much more advanced than traditional graph paper, as it can display many different types of charts (such as line charts, bar charts, and candlestick charts) and can include various technical indicators (such as moving averages, Bollinger bands, and MACD) to help you analyze the data.

Charting software can be used by traders and investors of all levels of experience, from beginners to professionals. It can be used to analyze historical data or real-time market data, and can often be customized to fit individual preferences and trading strategies. Some charting software is available for free online, while others may require a subscription or purchase.

## (Order) Payload

An order payload is a set of data that contains the instructions for buying or selling an asset in a financial market. This data is sent from a trader's charting or custom software to a broker or exchange, typically using a REST API.

An order payload typically includes several pieces of information, such as the asset symbol, the order type (e.g., market or limit), the order quantity, the order price, and any other relevant parameters, such as stop loss or take profit levels. This data is formatted according to the specifications of the broker or exchange API being used, and is typically sent using HTTP POST requests.

When the broker or exchange receives the order payload, it processes the data according to the instructions provided, and executes the trade on behalf of the trader. The order status and other relevant information, such as the fill price and quantity, are then returned to the trader's software for further processing.

## Brokers and exchanges

A broker is a person or company that acts as an intermediary between buyers and sellers in financial markets, such as stocks, bonds, or currencies. Brokers help investors buy and sell assets by providing access to the markets and executing trades on their behalf. In exchange for their services, brokers typically charge a commission or a spread (the difference between the buy and sell prices).

An exchange is a marketplace where buyers and sellers can trade assets, such as stocks, bonds, or currencies. Exchanges provide a centralized platform where buyers and sellers can find each other and execute trades. Exchanges are regulated and typically charge fees for their services, such as transaction fees or listing fees.

Both brokers and exchanges provide services that help investors buy and sell assets in financial markets. However, there are some key differences between the two:

1. Role: Brokers act as intermediaries between buyers and sellers, while exchanges provide a marketplace where buyers and sellers can find each other.

1. Execution: Brokers execute trades on behalf of their clients, while exchanges provide a platform for buyers and sellers to execute trades themselves.

1. Fees: Brokers charge commissions or spreads for their services, while exchanges charge fees for transactions or listings.

1. Regulation: Brokers and exchanges are both regulated, but by different organizations. Brokers are typically regulated by financial authorities, while exchanges are regulated by securities and exchange commissions.

Quite often, the terms are used interchangably, even though they are technically different. From the standpoint of Jackrabbit Relay, they both perform the same functionality - process your order request and purchase or sell an asset.

## Financial asset

This refers to any tradable security, such as stocks, bonds, currencies, commodities, or derivatives.

## Market order

This is an order to buy or sell a financial asset at the current market price. The order is executed immediately and the trader receives the best available price.

## Limit order

This is an order to buy or sell a financial asset at a specified price or better. The order is not executed until the market price reaches the specified price.
