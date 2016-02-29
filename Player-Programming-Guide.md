# Player Programming Guide

This page gives the current details of the pieces of code that teams must interact with. This will be kept up to date with the latest version of the base code.  

## The Player Class

Each team is responsible for coding a virtual player for the blackjack game. This player will be a python `class` with one required attribute and three required methods. A fully-valid prototype of this player object is included below. In particular, this player always stands and always bets the table minimum. 

    class ProtoPlayer(object):

        def __init__(self, name='Proto'):
            self.name = name

        def bet(self, current_funds, minimum_bet, maximum_bet):
            return minimum_bet

        def play(self, current_hand, current_table):
            return 'stand'

        def final_look(self, final_table):
            pass


The required features of this player class are as follows:
- `name`
   
     A string attribute containing the name of your player. This will be used as the key in various dictionaries containing game related data.

- `bet(current_funds, minimum_bet, maximum_bet)`

    Method returning the bet the player wishes to make on the upcoming hand. Three inputs will be provided to the user: their current amount of money available, the minimum bet they may make, and the maximum bet they may make.

- `play(current_hand, current_table)`

    Method returning a string containing the player's play: either `'hit'` or `'stand'`. The inputs are the player's current hand (a `Hand` class) and the current table (a dictionary). The details of these inputs may be found below.

- `final_look(final_table)`

    This method will be called at the end of a round of play before all cards are removed, giving a final look at the table. This is provided for developers who wish to implement some sort of advantage play (e.g. card counting) and who need to see all cards that have been played.

## The Hand Class

The details of a player's hand are implemented by the `Hand` class. The current definition may be found in the `blackjack_base` module in the repository. The important features that developers may wish to interact with are detailed below.

- `Hand.cards`

    A list attribute containing the current cards in the hand. For example: `Hand.cards = ['8','K']`.

- `Hand.possible_scores()`

    Method returning a list of the possible point values of the hand. Often, this list will only have a single value but may have more depending on the number of aces in the hand. If a blackjack hand occurs, this method will return the string `'blackjack'` instead.

- `Hand.best_score()`

    Method returning the best possible score of the hand, meaning the score closest to 21 without going over. If a blackjack or bust occurs, then the string `'blackjack'` or `'bust'` will be returned, respectively.

## The Table Dictionary

The details of the current table will be accounted for using a Python dictionary. The keys of this dictionary will be the player name strings (including `'Dealer'` for the dealer's hand), and the values will be a tuple of that person's current cards. 

As an example, the following dictionary would be provided to the player Jenny on the start of her turn (when her `play` method is called). 

    {'David': ('10', '2', '5'),
     'Dealer': ('8',),
     'Jenny': ('K', '3'),
     'Lauren': ('3', '9', '7'),
     'Steve': ('8', 'A')}

Note that the dealer hand only has a single card currently visible because the players are still resolving their turns. 

At the end of the round of play, each player's `final_look` method is called. In the above example game, the final table may look something like the dictionary below.

    {'David': ('10', '2', '5'),
     'Dealer': ('8', '9'),
     'Jenny': ('K', '3', 'Q'),
     'Lauren': ('3', '9', '7'),
     'Steve': ('8', 'A')}

In this final table, the all players' hands and the dealer's hand have been fully resolved. Note that Jenny unfortunately busted, David pushes, and Lauren and Steve both win.
