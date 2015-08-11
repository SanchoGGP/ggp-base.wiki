## State machine

Single-threaded, state machine only, performance of Sancho & Galvanise from 15th May 2015.

| Game             | Sancho | Galvanise | S % of G   |
| ---------------- | -----: | --------: | ---------: |
| Hex              |  1516  |  1374     | 110        |
| Reversi          |  2158  |  1614     | 134        |
| Speed Chess      |  2238  |  3269     |  68        |
| Checkers         |  3902  |  4464     |  87        |
| English Draughts |  6146  |  5569     | 110        |
| Pentago          |  9563  |  9179     | 104        |
| Ceph Micro       | 12748  | 11410     | 112        |
| Dots & Boxes     | 21707  | 21451     | 101        |
| 9-board TTT      | 29112  | 19949     | 146        |
| C4               | 83860  | 78686     | 107        |

## Game searcher

Testing the full game tree searcher (multi-threaded) on Dots and Boxes & Connect 4, Galvanise gets 400 - 500% the performance of Sancho.  Sancho was measured using 4 threads (1 tree thread + 3 rollout threads).  Galvanise uses 1 tree thread + a variable number of rollout threads (3 for 1 game, 5 for another).

| Game             | Sancho | Galvanise | S % of G   |
| ---------------- | -----: | --------: | ---------: |
| Hex              |  4580  |           |            |
| Reversi          |  4901  |           |            |
| Speed Chess      |  6058  |           |            |
| Checkers         | 13913  |           |            |
| English Draughts | 19120  |           |            |
| Pentago          | 23754  |           |            |
| Ceph Micro       | 23246  |           |            |
| Dots & Boxes     | 17921  | 90000     |  20        |
| 9-board TTT      | 23749  |           |            |
| C4               | 35609  | 160000    |  22        |
