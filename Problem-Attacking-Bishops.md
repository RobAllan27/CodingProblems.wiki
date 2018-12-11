# Problem overview

This problem is about identifying the numbers of notional bishops of a chess board who can be attacked by other bishops.

On this special chessboard, two bishops attack each other if they share the same diagonal. This includes bishops that have another bishop located between them, i.e. bishops can attack through pieces.

You are given N bishops, represented as (row, column) tuples on a M by M chessboard. Write a function to count the number of pairs of bishops that attack each other. The ordering of the pair doesn't matter: (1, 2) is considered the same as (2, 1).

For example, given M = 5 and the list of bishops:

(0, 0)
(1, 2)
(2, 2)
(4, 0)
The board would look like this:

[b 0 0 0 0]
[0 0 b 0 0]
[0 0 b 0 0]
[0 0 0 0 0]
[b 0 0 0 0]
* You should return 2, since bishops 1 and 3 attack each other, as well as bishops 3 and 4.

* Thanks came from Google

## Approach
Iterate cross the board and look for the diagonal cases lft and rights wards (upwards) and then count the number of entities above (double it to allow for bothway attacks)

## Package
package attackingBishops;

