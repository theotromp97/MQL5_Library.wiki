Class Trade

Used references:
- CTrade - Trade object reference of MQL trade class
- [TradeStatus](#enum-tradestatus)
- [TradeDirection](#enum-tradedirection)
- [Exit]()
- [Entry]()

### Enum TradeStatus
Describes the status of a current trade object. The default value is Status_None.
* Status_None - Default value when a trade is initialized
* Status_Open - Trade is placed and not filled
* Status_Filled - Trade is filled
* Status_Closed - Trade is closed
* Status_Cancelled - Trade is cancelled


### Enum TradeDirection
Describes the direction of a trade. Default value is DirectionLong
* DirectionLong - Trade in Long direction
* DirectionShort- Trade in Short direction


## Class Trade
private attributes:
   CTrade            tradeManager;
   TradeStatus       lastStatus;

   void              Init();

   void              AddExit();
   void              AddEntry();
   void              UpdateStatus();
   void              CalculatePNL();

   void              SetLimit(double _volume, double _entry);
   void              SetMarket(double _volume);

public:
   string            symbol;
   TradeDirection    direction;
   TradeStatus       status;

   ulong             ticketID;
   double            totalVolume;
   double            averageEntry;
   double            takeProfit;
   double            stopLoss;
   double            realizedPNL;
   double            unrealizedPNL;
   double            totalPNL;
   Exit              exits[];
   Entry             entries[];


   bool              IsLong() { return direction == DirectionLong;}
   bool              IsShort() { return direction == DirectionShort;}

   bool              IsFilled() {return status == Status_Filled;}
   bool              IsCancelled() {return status == Status_Cancelled;}
   bool              IsOpened() {return status == Status_Open;}
   bool              IsClosed() {return status == Status_Closed;}

   bool              IsFilledOS() {return status == Status_Filled && lastStatus != status;}
   bool              IsCancelledOS() {return status == Status_Cancelled && lastStatus != status;}
   bool              IsOpenedOS() {return status == Status_Open && lastStatus != status;}
   bool              IsClosedOS() {return status ==