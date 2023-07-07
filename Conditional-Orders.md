# Conditional Orders

This document details the conditional order framework provided by Jackrabbit Relay.

A Conditional order is an order where only the buying oder is given. The order provides the take profit (pips or percentage) and stop loss (pips or percentage) by which `Oliver Twist` will manage the order.

## Conditional Payload Synopsis

Along with the various required [order information](https://github.com/rapmd73/JackrabbitRelay/wiki/Orders), conditional orders have the following needed elements.
