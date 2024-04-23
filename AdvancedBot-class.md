# AdvancedBot class
The documentation for the AdvancedBot class. This class inherits the Player class.
# Class variables
## income_rates
Used to determine the strength of a preflop hand.
* Type: `list`  
* Default value: 
<br>![image](https://github.com/redacted24/poker/assets/46847115/058bc3ff-8139-4b18-beba-3e4e725e7ad4)
* Notes:  
  * Suited hand's IR is calculated for row>column, otherwise an unsuited hand's IR will be calculated as column<row.
## preflop_strategy_values
Expert-defined values to calculate strategy thresholds. There are technically different thresholds, but we'll use the ones for 3-4 players for the sake of simplicity.
* Type: `dict`
* Default value:
<br>![image](https://github.com/redacted24/poker/assets/46847115/bcc4d79c-fdce-46f8-a707-bc7cad5aca57)
## ehs
The values for the thresholds of effective hand strength used to determine post-flop strategies. All vary by 0.05, depending on the tightness.
* Type: `dict`
* Default value:
<br>![image](https://github.com/redacted24/poker/assets/46847115/7d7d767a-1246-4ab2-9d9c-ced6d10c146f)
# Methods
## __init__(self, name, tightness, table=None)
The initialization method for the AdvancedBot class.
### name
* Type: `string`
### tightness
Specifies the playstyle of the bot. A looser playstyle would play a lot of hands, while a tighter playstyle would play really conservatively and only play good hands.
* Type: `string`
* Allowed values:
  * `tight`, `moderate`, `loose`
### table
The table at which the player is playing at.
* Type: `Table Object`
* Default value: `None`
* Allowed values: `Table Object`
### chosen_pre_flop_strategy
Takes the chosen strategy based on tightness from **preflop_strategy_values**
* Type: `dict`
### thresholds_position
The number of players to play before it goes back to the player who started the round (small blind in most rounds except pre-flop). Used to help calculate IR thresholds for preflop play.
* Type: `int`
* Default value: `0`
* Allowed values: `0`, `1`, `2`, `3` for a 4 player game
### strategy_thresholds
A dictionary with the thresholds for each strategy. This dictionary will be updated every game (because the **thresholds_position** of each player changes)
* Type: `dict`
* Default value:
<br>![image](https://github.com/redacted24/poker/assets/46847115/dae0c0bf-87ee-4075-b6ed-1d02b879d495)
### ehs_thresholds
The **effective hand strength** thresholds for the different strategy, depending on bot tightness.
* Type: `dict`
* Default value:
<br>![image](https://github.com/redacted24/poker/assets/46847115/34278d2c-4968-40d1-ae11-6dca66d921fc)
### IR
The IR or **Income Rate** of the bot hand, used to calculate preflop strategy.
* Type: `int`
* Default value: `0`
## play(self)
The playing function of the bot. Called when it is the bot's turn to play.
* Returns: an action, either
  * During preflop:
    * `call()` 
    * `make4()` 
    * `make2()`
    * `call2()`
    * `make1()`
    * `call1()`
    * `make0()`
  * After preflop:
    * `make2()`
    * `make1()`
    * `check()`
    * `make0()`
## update_player_position(self)
Compute the threshold position number of the player. Calculated by number of active players - (the index of the player in queue + 1).
  * Doesn't return anything
## update_strategy_thresholds(self)
Update threshold values for all strategies (make1, make2, make4).
  * Doesn't return anything
## compute_ehs_happy(self)
Compute **EHS** (effective hand strength) using the happier version of the effective hand strength, i.e. the optimistic one that only accounts for PPOT (potential of winning) and ignoring NPOT (potential of losing). Modifies the **EHS** value of the class instance. Mostly used for aggressive playstyles
  * Returns: `int`
## compute_ehs_sad(self)
Compute **EHS** using the sadder version of the effective hand strength, i.e. the pessimistic one that  accounts for PPOT (potential of winning) and NPOT (potential of losing). Modifies the **EHS** value of the class instance. Mostly used for passive playstyles
  * Returns: `int`
