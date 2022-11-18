# Known Issues

This list documents known situations and possible workarounds. It is not, by any means, exhaustive, but will be updated as information is available.

## Closing a position fails

If you receive an error when closing a position, either by using the close action or selling at your balance level, here are the possible reasons I have encountered.

1. Your exchange (Binance is known for this) has a selling limit based upon your KYC (know your customer) level. The only solution is to try to sell at a lower amount. You will need to repeat this as much as needed to determine **YOUR** allowed amount. Research in this has revealed that a non-KYC limit seems to be at $505. **YOUR** explicit limit will most likely be different. Currently, I have not found a way to determine this level algorithmicly or through automated means other the repeatedly issueing sell orders of varying amounts, while reducing the amount each order. **USE A TESTNET** to help determine **YOUR** limits.