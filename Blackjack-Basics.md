# Blackjack Basics

For a full review of blackjack, Wikipedia (https://en.wikipedia.org/wiki/Blackjack) has a very detailed page. A very short introduction is included here in the sake of completeness.

## The Basic Idea

In blackjack, each card is assigned a point value: twos through tens are each worth their face value; jacks, queens, and kings are worth worth ten; and aces are worth *either* one or eleven. Note that suits do not affect the point values of cards.

Players are initially dealt two cards and then are dealt additional cards upon request. The goal is to create a hand with a cumulative point total as close to 21 as possible *without going over*.  A player wins if their final hand value is closer to 21 than the dealer’s final hand.

## Scoring: Blackjack, Push, and Bust

The game takes its name from a particular set of hands: *blackjacks*. These are all the two card hands that have a score of 21. Namely, a blackjack hand contains a single ten, jack, queen, or king, and a single ace. Players with blackjack hands automatically win, regardless of the dealer's hand. Additionally, blackjack wins pay out 1.5 times the player's bet.

Other terms related to scoring are *push* and *bust*. A hand busts when its point value exceeds 21, and doing so will automatically lose, again regardless of the dealer's hand. Pushing is when the player and dealer have hands with the same point total (neither with blackjacks or bust). When a push occurs, the player retains their initial bet.

Overall, the scoring system has the following structure.

    if player has blackjack:
        win (pay out 3/2 times bet)
    elif player busts:
        lose
    else:
        if dealer has blackjack:
            lose
        elif dealer busts:
            win
        else:
            if player score > dealer score:
                win
            elif player score < dealer score:
                lose
            else:
                push

## Player mechanics

## Dealer Rules
            
