### This page serves to document the source of various ideas in Ethereal.
***
While many ideas are quite general and are in most engines, a few ideas are just too similar to not give credit.

If you see something in Ethereal that you believe should be listed here, contact me

This list is a work in progress.

```
Idea   : SMP Framework & Depth Skipping
Source : Demolito by Lucas Braesch
Notes  : From just a pure stylistic approach, Ethereal matches the style and 
         ideas behind the threading framework in Demolito. Furthermore, the
         method of depth skipping for helper threads it the same.
```

```
Idea   : Bishop Rammed Pawns
Source : Laser by Jeffrey An, Michael An.
Notes  : Adds a penalty for our pawns blocked by opponent pawns. The penalty
         only applies to bishops on the same coloured square as the pawns.
```

```
Idea   : Overloaded
Source : Stockfish by Marco Costalba, Joona Kiiski, Tord Romstad
Notes  : Applies a penalty for our pieces which are attacked and defended by
         exactly one piece. 
```

```
Idea   : Continuation History Pruning
Source : Stockfish by Marco Costalba, Joona Kiiski, Tord Romstad
Notes  : Stockfish tracks what I call a Counter Move and Follow Up Move history
         for use in each of the nodes. Stockfish will prune at very low depths 
         when these histories are below a certain threshold. I use a modified
         scheme, which splits what Stockfish does in one step, into two steps. 
         One for each type of history, whereas Stockfish combines.
```

```
Idea   : Threat By Pawn Push
Source : Stockfish by Marco Costalba, Joona Kiiski, Tord Romstad
Notes  : Apply a penalty when our opponent can advance a pawn and threaten one
         of our minor or major pieces. Currently, the only difference between 
         Ethereal and Stockfish here is that I won't allow double pawn moves 
         when the opponent can perform an enpass.
```
