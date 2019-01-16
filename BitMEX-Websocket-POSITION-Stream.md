Please refer to the Home Page for the common logic to interpret messages


# POSITION STREAM

The POSITION stream is a stream that updates you about about your current positions, including if they are open, close, the size of the open position, leverage level and isolation, liquidation price and so on.


## PROPERTIES

Properties included for the Quote object are:
* Timestamp, for the timestamp of the value
* Symbol, a string for the instrument example XBTUSD
* Average Entry Price, the average entry price
* Size, the size of the open position
* Side, that is buy or sell (long/short)
* Liquidation Price
* Leverage Isolation
* Leverage Level


## METHODS

There is only one method in the class which is the one that updates the position with the current values


## NOTE

In this implementation we subscribe to the position of only one Symbol and we interpret the message for a single position. In other cases you might want to receive updates for all the symbols, this will involve deserialization and management of different positions.
