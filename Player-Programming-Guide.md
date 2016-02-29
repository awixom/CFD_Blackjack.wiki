# Player Programming Guide

This page gives the current details of the player class participants must code. 

## The Player Class

Each team is responsible for coding a virtual player for the blackjack game. This player will be a python `class` with one required attribute and three required methods. A fully-valid prototype of this player object 

    class ProtoPlayer(object):

        def __init__(self, name='Proto'):
            self.name = name

        def bet(self, current_funds, table_min, table_max):
            return table_min

        def play(self, current_hand, current_table):
            return 'stand'

        def final_look(self, current_table):
            pass
