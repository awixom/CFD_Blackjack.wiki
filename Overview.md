# CFD Blackjack

Welcome to the CFD_Blackjack wiki!

This coding challenge was put together by the programming-minded graduate students Boston University (including CFD and other fields). The goal of this project is to practice collaborative Git version control and to learn Python for those who don't already know.

## The Challenge

Teams are responsible for coding a player to participate in a virtual game of blackjack. Each team's player interacts with a dealer and the playing board to determine betting and playing strategies. 

As for the strategies: there are *no holds barred*. Want your player to count cards? Excellent. Want to utilize exact statistics to make decisions? Great. Potentially, teams may even try to "hack" the game. All source code for the dealer/board/deck will be available. If they can figure out a weakness to exploit, more power to them.

## The Competition

At the end of the semester, (or maybe a couple of times) tournaments will be held to see which team's player does the best. Beyond just overall money total, alternate categories will be available. 

Current potential categories: 

- **Money is Money** 
    + Objective: Largest bankroll at the end of the game.
- **Time is Money** 
    + Objective: Largest bankroll per time spent running their code.
- **Code is Money**
    + Objective: Largest bankroll per line of code 
    + Alternative Objective: Largest bankroll per "weight" of code in bytes. (Still figuring out if this is possible.)
- **Good Code is Money**
    + Objective: Largest bankroll scaled by Pylint score. (Pylint checks python codes for compliance with various style guides and determines a compliance score... still working out details of performance metric relative to the blackjack tournament.)

## Collaboration via Git

The main resource for the basic collaboration scheme is <http://nvie.com/posts/a-successful-git-branching-model/>.

The current thought on applying this to CFD_Blackjack would be to have the master branch be the dedicated "game" branch, meaning where all code is collected prior to the tournament. Each team has their own develop branch for their code, with their own feature branches and so on. Additionally, if the teams come up with a workflow that works better for them, that's great, but all teams must provide a branch to be merged for the tournament.

## Introduction to Python

For those who have never used python before, this project will conceivably hit most of the major features. 

As currently envisioned, this would require:

- Object-oriented programming 
    + Each team's player is a class with certain methods provided
- Package/module management 
    + Players must be imported, as in `from team_name import Player`
- Most of the basic functionality of Python
    + The dealer/board/deck interactions will require use of `lists`, `dicts`, etc.

