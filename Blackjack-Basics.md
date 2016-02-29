# Blackjack Basics

For a full review of blackjack, Wikipedia (https://en.wikipedia.org/wiki/Blackjack) has a very detailed page. A short introduction is included here in the sake of completeness.

## The Basic Idea

In blackjack, each card is assigned a point value: twos through tens are each worth their face value; jacks, queens, and kings are worth worth ten; and aces are worth *either* one or eleven. Note that suits do not affect the point values of cards.

Players are initially dealt two cards and then are dealt additional cards upon request. The goal is to create a hand with a cumulative point total as close to 21 as possible *without going over*.  A player wins if their final hand value is closer to 21 than the dealer’s final hand.

## Scoring, Blackjack, Push, and Bust

The game takes its name from a particular set of hands: *blackjacks*. These are all the two card hands that have a score of 21. Namely, a blackjack hand contains a single ten, jack, queen, or king, and a single ace. Blackjack hands beat all other hands, even if they have a value of 21. Additionally, blackjack wins pay out 1.5 times the player's bet.

Other terms related to scoring are *push* and *bust*. A hand busts when its point value exceeds 21, and doing so will automatically lose, regardless of the dealer's hand. Pushing is when the player and dealer have hands with the same point total (neither with blackjacks or bust). When a push occurs, the player retains their initial bet.

Overall, the scoring system has the following structure.

    if player has blackjack:
        if dealer has blackjack:
            push
        else:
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

## Player Decisions

A player has several options for playing out their hand. Starting with their initial two cards, the player then makes a series of decisions, potentially adding cards to their hand, and culminating either with a bust hand or a decision to take no further cards.

The two basic decisions are:

- **Hit:** Deal one additional card into the player's hand.
- **Stand:** Keep the current hand and end the player's turn.

*At the moment, these are the only player decisions that are available to developers. The remaining options will be included in future versions.*

The more advanced player mechanics are:

- **Double Down:** Double the player's bet on the current hand, but only take a single additional card before standing.
- **Split:** If a player is initially dealt a pair (two cards of the same value), they may split them into two separate hands, each being dealt one additional card and then played out independently in sequence. The player must bet the same amount on the additional hand.
- **Surrender:** As the player's very first decision, they may choose to give up on the hand, automatically losing half of their bet.

## Dealer Rules
            
At the start of a round of play, the dealer is dealt one card face up and one card face down. The face up card may be used by players to inform their decision making. After all players have finished their turn, the dealer reveals the hidden card  and then plays out their hand according to a restricted set of decisions.

1. The dealer never doubles down, splits, or surrenders.
2. The dealer must stand whenever their cards achieve a value greater than or equal to 17 and less than or equal to 21.
3. Otherwise, the dealer must hit.

Rule number 2 is known as the "S17" rule in blackjack literature and indicates that the dealer must stand even on a `soft 17' (when the dealer's hand includes an ace).

## Basic Strategy and Advantage Play

The term *basic strategy* refers to the set of plays that loses the least money to the house in the long term based on the players current hand value and the known dealer card. Given a set of rules, the basic strategy can be summarized as a set of tables. For an example, see the Blackjack Wikipedia entry -- and note that it applies for the set of rules used in this game.

*Advantage play* refers to a player attempting to use memory or other skills to increase their chance of winning in the long term. While technically legal, if detected, the players may be removed from the game. Notable examples of advantage play are card counting and shuffle tracking. 

*Developers are welcome, even encouraged, to code their players to use advantage play!*

