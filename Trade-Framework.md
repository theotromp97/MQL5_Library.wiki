This chapter contains all classes, structures, and enums used for trade management. It includes the main Trade class and the helper types it relies on:

* [TradeDirection](https://github.com/theotromp97/MQL5_Library/wiki/Trade#tradestatus) — Enum that describes the direction of the trade (Long/Short).
* [TradeStatus](https://github.com/theotromp97/MQL5_Library/wiki/Trade#tradestatus) — tracks the trade’s status (open, filled, closed, etc.).
* [Entry](https://github.com/theotromp97/MQL5_Library/wiki/Trade#entry) — stores information about each executed entry deal.
* [Exit](https://github.com/theotromp97/MQL5_Library/wiki/Trade#exit) — stores information about each exit or partial close.
* [Trade](https://github.com/theotromp97/MQL5_Library/wiki/Trade#trade) — the main class that manages order placement, updates, PnL calculation, and state tracking.

Each component is described in detail to help you understand how they work together in MT5 strategy development.

## Enum TradeStatus
Describes the status of a current trade object. The default value is Status_None.
* Status_None - Default value when a trade is initialized
* Status_Open - Trade is placed and not filled
* Status_Filled - Trade is filled
* Status_Closed - Trade is closed
* Status_Cancelled - Trade is cancelled

| Value  | Description |
| ------------- | ------------- |
| Status_None   | Default value when a trade is initialized  |
| Status_Open   | Trade is placed and not filled  |
| Status_Filled    | Trade is filled  |
| Status_Closed    | Trade is closed  |
| Status_Cancelled | Trade is cancelled  |


## Enum TradeDirection
Describes the direction of a trade. Default value is DirectionLong
* DirectionLong - Trade in Long direction
* DirectionShort- Trade in Short direction

| Value  | Description |
| ------------- | ------------- |
| DirectionLong    |  Trade in Long direction  |
| DirectionShort   | Trade in Shortdirection  |

## Class Exit
References:
* [Trade](#class-trade)
Describes the order to exit a trade (depending on direction). This class is used in the [Trade](#class-trade) object.

public attributes
* ulong             ticket;
* double            volume;
* double            price;
* double            profit;
* long              positionID;
* datetime          time;

public methods
* Exit() - default constructor left default
* Exit(ulong _ticket) - Connect exit to an ordernumber using ticket number.
sets ticket, gets latest deal information, sets price, volume, positionID, profit and time

## Class Entry
Describes the order to enter a trade (depending on direction). This class is used in the [Trade](#class-trade) object.

public attributes:
* double            volume
* double            price
* long              positionID
* datetime          time

public methods:
* Entry() - Default constructor - does nothing
* Entry(double _volume, double _price, datetime _time) - sets internal values to parameters.

## Class Trade
Used references:
* CTrade - Trade object reference of MQL trade class
* [TradeStatus](#enum-tradestatus)
* [TradeDirection](#enum-tradedirection)
* [Exit](#class-exit)
* [Entry](#class-entry)

private attributes:
* CTrade            tradeManager;
* TradeStatus       lastStatus;

private methods:
* void              Init();
* void              AddExit();
* void              AddEntry();
* void              UpdateStatus();
* void              CalculatePNL();
* void              SetLimit(double _volume, double _entry);
* void              SetMarket(double _volume);

public attributes :
* string            symbol;
* TradeDirection    direction;
* TradeStatus       status;
* ulong             ticketID;
* double            totalVolume;
* double            averageEntry;
* double            takeProfit;
* double            stopLoss;
* double            realizedPNL;
* double            unrealizedPNL;
* double            totalPNL;
* Exit              exits[];
* Entry             entries[];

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
