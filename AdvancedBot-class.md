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
