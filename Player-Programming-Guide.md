# Player Programming Guide

This page gives the current details of the pieces of code that teams must interact with. This will be 

## The Player Class

Each team is responsible for coding a virtual player for the blackjack game. This player will be a python `class` with one required attribute and three required methods. A fully-valid prototype of this player object is included below.

    class ProtoPlayer(object):

        def __init__(self, name='Proto'):
            self.name = name

        def bet(self, current_funds, minimum_bet, maximum_bet):
            return table_min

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