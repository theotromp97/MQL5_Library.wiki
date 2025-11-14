This chapter contains all classes, structures, and enums used for trade management. It includes the main Trade class and the helper types it relies on:

* [TradeDirection](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#enum-tradedirection) — Enum that describes the direction of the trade (Long/Short).
* [TradeStatus](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#enum-tradestatus) — tracks the trade’s status (open, filled, closed, etc.).
* [Entry](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#class-entry) — stores information about each executed entry deal.
* [Exit](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#class-exit) — stores information about each exit or partial close.
* [Trade](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#class-trade) — the main class that manages order placement, updates, PnL calculation, and state tracking.


***
# Enum TradeDirection
Describes the direction of a trade. Default value is DirectionLong
| Value  | Description |
| ------------- | ------------- |
| DirectionLong    |  Trade in Long direction  |
| DirectionShort   | Trade in Shortdirection  |

***
# Enum TradeStatus
Describes the status of a current trade object. The default value is Status_None.
| Value  | Description |
| ------------- | ------------- |
| Status_None   | Default value when a trade is initialized  |
| Status_Open   | Trade is placed and not filled  |
| Status_Filled    | Trade is filled  |
| Status_Closed    | Trade is closed  |
| Status_Cancelled | Trade is cancelled  |

***
# Class Entry
The Entry object represents a single filled “in” deal of a trade. It stores the exact volume, price, and time at which the position was opened.
The [Trade](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#class-trade) class automatically creates Entry objects when a trade transitions into a filled state.

**public attributes:**
| Name | type | description |
|------|-----|-----------|
| volume | double | Volume of the executed deal. |
| price | double | Entry price of the executed deal. |
| time | datetime | Timestamp of the filled deal. |

**Constructor**
* Entry() Default Constructor
Provides an uninitialized Entry instance.
This constructor does not load deal data and is intended only for creating placeholder or temporary objects, such as when declaring an array element before assigning real values.

* Entry(double volume, double price, datetime time)
Creates an Entry object for a single deal and fills in the local attributes

| Parameter | description | 
|-----------|-------------|
| volume | The executed lot size. |
| price | The fill price. |
| time | The time at which the deal was filled. |

**How Entries Are Added**
* The Trade class calls [AddEntry()](https://github.com/theotromp97/MQL5_Library/wiki/Trade-Framework#class-trade) internally:
* It selects the deal history for the position by calling `HistorySelectByPosition(ticketID);`
* It grabs the first deal (DEAL_ENTRY_IN) - first deal is always the newest deal.
* It constructs a new Entry.

***
# Class Exit

The Exit object represents a single partial or full closing deal.
Every time a position is (partially) closed, your system records an Exit, including its realized profit.

* Track each time volume is closed.
* Serve as the basis for realized PnL calculations.
* Allow strategies to inspect how a position was unwound.

**Internal attributes**

| Name | Type | Description | 
| -- | -- | -- | 
| ticket | ulong | Deal ticket of the exit. |
| profit | double | Realized profit of this deal. |
| volume | double | Closed volume in lots. |
| price | double | The price at which the exit was made. |
| time | datetime | Timestamp of the exit deal. |

**Constructor**
* Exit() - The default constructor creates an empty Exit object with placeholder values.
It is only used when an Exit needs to be declared before assigning real deal data.

* Exit(ulong _ticket) - Creates an Exit object populated from a deal ticket.
sets ticket, gets latest deal information, sets price, volume, profit and time.

| Name | Type | Description | 
|-----|-----|-----| 
| ticket | ulong | Deal ticket of the exit. Ticket is used to retrieve the rest of the data |

**How Exits Are Added**
* The Trade class adds exits via AddExit() when a trade is closed or partially closed:
* Get latest deal using `HistorySelectByPosition(ticketID)` and `ticket = HistoryDealGetTicket(HistoryDealsTotal()-1)`
* Retrieve the most recent deal.
* Check if it is a closing deal (DEAL_ENTRY_OUT).
* Create an Exit object.

***
# Class Trade
The Trade class provides a structured way to manage trades in MT5 strategies, handling everything from order placement to status tracking, entries/exits, and profit/loss calculation. The Trade class represents a single trade, which can consist of one or multiple entries and exits. It supports market, limit, and stop orders, tracks trade status, and calculates realized and unrealized PnL automatically.
Used references:
* CTrade - Trade object reference of MQL trade class
* [TradeStatus](#enum-tradestatus)
* [TradeDirection](#enum-tradedirection)
* [Exit](#class-exit)
* [Entry](#class-entry)

private attributes:
| Name | Type | Description |
|-----|----|-----|
| tradeManager | CTrade | MT5 trade interface used to place and modify orders.
| lastStatus | TradeStatus | Stores the previous trade status for one-shot status detection.

private methods:
| Method | Parameters | Description |
|----|----|----|
| Init() | none | Initializes all properties to default values: resets status, symbol, direction, volume, average entry, take profit, stop loss, and PnL. Called automatically in constructors. |
| AddEntry() | none | Adds a new Entry object when the trade is filled.						|
| AddExit() | none | Adds a new Exit object when the trade is partially or fully closed.    |
| UpdateStatus() | none | Updates the status property based on MT5 positions.               |
| CalculatePNL() | none | Updates realizedPNL, unrealizedPNL, and totalPNL.                 |
| SetLimit() | _volume, _entry | Places a limit order for the trade.                        |
| SetMarket() | _volume | Places a market order for the trade.                              |

* void              Init();
* void              AddExit();
* void              AddEntry();
* void              UpdateStatus();
* void              CalculatePNL();
* void              SetLimit(double _volume, double _entry);
* void              SetMarket(double _volume);

public attributes :

|Name | Type | Description|
|----|----|----|
| symbol | string | The trade symbol (e.g., EURUSD).										|
| direction | TradeDirection | Direction of the trade (DirectionLong or DirectionShort).    |
| status | TradeStatus | Current status of the trade.                                       |
| ticketID | ulong | MT5 ticket ID for this trade.                                          |
| totalVolume | double | Total volume of all entries.                                       |
| averageEntry | double | Weighted average entry price.                                     |
| takeProfit | double | Current take profit price.                                          |
| stopLoss | double | Current stop loss price.                                              |
| realizedPNL | double | Profit/loss from closed exits.                                     |
| unrealizedPNL | double | Profit/loss from the open position.                              |
| totalPNL | double | Sum of realized and unrealized PnL.                                   |
| entries[] | Entry array | Array of all entry deals.                                       |
| exits[] | Exit array | Array of all exit deals.                                           |

**Constructors**
* Trade() – Default constructor; initializes all fields with placeholder values.
* Trade(CTrade &_tradeManager) – Initializes the trade with an existing MT5 CTrade object.

public OneShot methods - returns direction/status booleans
* bool              IsLong() 
* bool              IsShort() 
* bool              IsFilled() 
* bool              IsCancelled()
* bool              IsOpened() 
* bool              IsClosed() 
* bool              IsFilledOS() 
* bool              IsCancelledOS() 
* bool              IsOpenedOS()
* bool              IsClosedOS() 

public methods:
* void              SetStopOrder(string _symbol, TradeDirection _direction, double _volume, double _entry, double _takeProfit=0.0, double _stopLoss = 0.0) - places a stop order using the MQL CTrade class
* void              SetTakeProfitAbs(double absTakeProfit) - Sets take profit to an absolute value
* void              SetTakeProfitRel(double relTakeProfit) - Sets take profit using a relative value
* void              SetStopLossAbs(double absStopLoss) - Sets stoploss using an absolute value
* void              SetStopLossRel(double relStopLoss) - Sets stoploss using a relative value
* void              Close() - Closes current trade using a market order
   void              ClosePartial(double _volume);

                     Trade() {Init();}
                     Trade(CTrade& _tradeManager)
     {
      Init();
      status = Status_None;
      tradeManager = _tradeManager;
     };

***
