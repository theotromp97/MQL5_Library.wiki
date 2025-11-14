Collection of enumerators and helper functions used by the Trade Classes

* [TradeDirection](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#enum-tradedirection) — Enum that describes the direction of the trade (Long/Short).
* [TradeStatus](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#enum-tradestatus) — tracks the trade’s status (open, filled, closed, etc.).

# Enum TradeStatus
Describes the status of a current trade object. The default value is Status_None.
| Value  | Description |
| ------------- | ------------- |
| Status_None   | Default value when a trade is initialized  |
| Status_Open   | Trade is placed and not filled  |
| Status_Filled    | Trade is filled  |
| Status_Closed    | Trade is closed  |
| Status_Cancelled | Trade is cancelled  |


# Enum TradeDirection
Describes the direction of a trade. Default value is DirectionLong
| Value  | Description |
| ------------- | ------------- |
| DirectionLong    |  Trade in Long direction  |
| DirectionShort   | Trade in Shortdirection  |
