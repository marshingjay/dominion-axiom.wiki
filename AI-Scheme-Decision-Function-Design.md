For an introduction to AI Schemes, see the AI Schemes page.

All decisions within Dominion boil down to choosing between different Cards. AI schemes decisions broadly define each of the different decisions within Dominion. At first one might think that there are a lot but there are only 6! (This could (and probably will) change as more cards are implemented within this platform).

To make development easier, AI scheme decision functions are universally defined with the same arguments. 

The universal format of these functions is as follows:
```python
def example_AI_fn(self, _game, _player, _stip, _optional):
```

`_game`: This is a Game object, which contains all the information concerning the Game, Players, Shop, etc. This is a large collection of information you can selectively pull from to inform your decisions.

`_player`: This is a Player object corresponding to the player who must make the given decision. Some cards in Dominion prompt actions for players other than the 'active player' (player who's turn it is currently), so it is necessary to pass this as an argument for that reason.

`_stip`: This is a stipulation (rule that must be followed when performing the decision) defined as a function. This function will always take a list of Card objects as an argument, and return a new list of Card objects. The returned list of Cards represents the Cards that are 'valid' for the given stipulation. To reiterate, a stipulation defines rules that MUST be followed. If there is no stipulation, this function will by default be defined as a function that simply returns the list that is given, so no cards are eliminated as options. This might be the most confusing concept of AI schemes, so here is an example:

A card might require that a player trash a Card with cost < 5. This is where the stipulation function comes in. In this case, the stipulation would be passed a set of cards (the player's hand) and return all the cards in that player's hand with cost < 5.

`_optional`: Always a boolean. This will be True if the decision is optional, and False if the decision is not optional. For example, if a Card action stated that a Player "may draw a card", then `_optional` would be True. If the card stated that a Player "draws a card", `_optional` would be False.

Because all Dominion decisions are choices between different cards, each decision function returns a Card object. This Card corresponds to the card that the player chooses for the given decision. If for some reason the Player does not choose a Card (if they are unable to or allowed to choose not to), a Card object subclass called ImaginaryCard is returned (see the miser example below). This is a signal to the game engine that no card was chosen.

There are currently 6 different functions that broadly define actions players can take in Dominion:

##### action_fn
This defines the player's choice to play an action from their hand during the Action phase. 
The actions in the player's hand must be passed to the stipulation function, which will return the actions that the player is able to play.
This function will return a Card object corresponding to the card that the player will choose to play.

##### discard_fn
This defines the player's choice to discard a card from their hand.
The cards in the player's hand must be passed to the stipulation function, which will return the cards that the player is able to discard.
This function will return a Card object corresponding to the card that the player will choose to discard.

##### buy_fn
This defines the player choosing a card to buy from the game's shop during the Buy phase.
This will involve choosing from the cards available in the shop that the player is able to afford with the coins in their hand.
The cards available in the shop must be passed to the stipulation function, which will return the cards that the player is able to purchase.
This function will return a Card object corresponding to the card that the player will purchase from the shop.

##### trash_fn
This defines the player choosing a card from their hand to put in the trash pile.
The cards in the player's hand must be passed to the stipulation function, which will return the cards that the player is able to put in the trash pile.
This function will return a Card object corresponding to the card that the player will choose to put in the trash pile.

##### gain_fn
This defines the player choosing a card to gain from the game's shop.
The cards available in the shop must be passed to the stipulatioon function, which will return the cards that the player is able to gain.
This function will return a Card object corresponding to the card that the player will gain from the shop.

##### put_on_top_fn
This defines the player choosing a card from their hand to put on top of their draw pile.
The cards in the player's hand must be passed to the stipulation function, which will return the cards that the players is able to put on top of their draw pile from their hand.
This function will return a Card object corresponding to the card that the player will put on top of their draw pile.

It is important to note that these functions don't actually perform any of the game mechanics that might be made after making one of these decisions, that is handled by the game engine!

##### Preprocessing
It is likely that you'll want to do some sort of preprocessing on the `_stip` and `_optional` arguments. For example, when the game engine passes control to a decision function and doesn't have any further stipulations, the agrument passed will be 'None'. You could of  course handle this case in each function, but it is oftentimes more efficient to abstract this handling to a different function. In the `AI` superclass, stipulations passed in as None are converted to functions that simply return the passed in argument during preprocessing. This superclass function is available for your use, or you can define your own!

The preprocessing function format:
```python
def process_decision_params(self, _stip, _optional):
   return new_stip, new_optional
```

##### Examples
This all might sound a little confusing, but maybe if I give an example it will be clearer!

The following is a function within the `miser` AI scheme, which is included as part of this platform:
``` python
def buy_fn(self, _game, _player, _stip, _optional):
        stip, optional_card = super().process_decision_params(_stip, _optional)
        cards_available = _game.shop.get_cards_under_amount(_player.coins)
        stip_cards = stip([Province(), Gold(), Silver()])
        list_of_cards = []
        for x in stip_cards:
            for y in cards_available:
                if type(x) is type(y):
                    list_of_cards += [x]

        if card_in_list(Province(), list_of_cards):
            return Province()
        elif card_in_list(Gold(), list_of_cards):
            return Gold()
        elif card_in_list(Silver(), list_of_cards):
            return Silver()
        else:
            if _optional:
                return ImaginaryCard()
            else:
                return random.choice(cards_available)
 ```
Let's walk through this line-by-line:
```python
stip, optional_card = super().process_decision_params(_stip, _optional)
```
First, we use the superclass preprocessing function to do necessary preprocessing on the stipulation and optional card arguments.
```python
cards_available = _game.shop.get_cards_under_amount(_player.coins)
```
Then, we define `cards_available` as a list of all the cards available in the shop that the player can afford with the coins they currently have (This is something you should always do in buy_fn).
```python
stip_cards = stip([Province(), Gold(), Silver()])
```
This particular AI scheme by definition is only interested in having a deck full of Silver, Gold, and Province cards, so those are the only cards we are interested in buying. This means that we want to apply our stipulation function to only these cards, since we aren't buying any others (If your algorithm considers all cards available in the shop, just apply the stipulation function to the list of cards available)
```python
list_of_cards = []
for x in stip_cards:
    for y in cards_available:
        if type(x) is type(y):
            list_of_cards += [x]
```
This simply defines list_of_cards as the list of cards that we are interested in buying, essentially the intersection of stip_cards and cards_available.
```python
if card_in_list(Province(), list_of_cards):
    return Province()
elif card_in_list(Gold(), list_of_cards):
    return Gold()
elif card_in_list(Silver(), list_of_cards):
    return Silver()
```
This algorithm prioritizes buying Provnices, then Gold, and finally Silver. The card_in_list is a helper function we obtain from `game.py` that returns whether or not a card is included in a list of cards (this is not as simple as `<card> in list` because we are comparing class instances, similarly to the for loop above). If the card we desire is available, we return an instance of it.
```python
else:
    if _optional:
        return ImaginaryCard()
    else:
        return random.choice(cards_available)
```
Finally, we handle the case where we can't buy any of the cards we desire. If buying a card is optional, we return an instance of an ImaginaryCard, which signals to the game engine that we are choosing to do nothing. However, if the game stipulates that we must purchase a card, we return a random choice out of the cards available.

For many, many more examples of how to write decision functions for this platform, please consult the 3 AI schemes currently included (dominion_ai (superclass), common_sense, and miser). 
