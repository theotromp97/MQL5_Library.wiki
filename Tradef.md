# Trade Class
The Trade class is a wrapper around MT5’s CTrade functionality.
It manages a single trade or order (market, limit, or stop), keeps track of its state, and collects information such as entries, exits, PnL, and volume.
The class updates its internal status automatically and provides helper functions for modifying take profit / stop loss levels, closing positions, and performing partial closes.

It is designed to centralize and standardize all logic related to handling individual trades inside MT5 strategies.

<html>
<body>
<!--StartFragment--><h1 data-start="653" data-end="672"><strong data-start="655" data-end="672">Public Fields</strong></h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Field | Description
-- | --
string symbol | Symbol of the trade.
TradeDirection direction | Long or Short direction enum.
TradeStatus status | Current trade status.
ulong ticketID | Order/position ticket ID.
double totalVolume | Total executed volume.
double averageEntry | Weighted average entry price.
double takeProfit | Current TP value.
double stopLoss | Current SL value.
double realizedPNL | Profit from closed parts.
double unrealizedPNL | Profit of the open part.
double totalPNL | Sum of realized + unrealized PnL.
Exit exits[] | Array of exit objects.
Entry entries[] | Array of entry objects.

</div></div><!--EndFragment-->
</body>
</html>