## Terminology

- Root Parallelization: Each thread creates its own independent MCTS tree.  When the move must be submitted, stats for the immediate children of the root are combined to give the final result.

- Leaf Parallelization: A master thread does the select & (usually) expand phases.  Other threads do the rollouts and pass results to the master thread for doing updates.  Usually combined with Coulom's "Virtual Losses".

- Tree Parallelization: Each thread does the full MCTS algorithm, all sharing the same tree.  Usually, locks are used to prevent interference.  Some lock-free variants exist.

- Virtual Losses: Usually used with leaf parallelization, virtual losses are the practice of recording a loss in each node during the selection pass.  In the update pass, the result is corrected.  This means that if multiple select passes as performed before the first asynchronous results become available, the later select passes are likely to choose a different path through the tree.  (Without this technique, they would be guaranteed to choose the same path.)

## Paper Reviews

See [[Papers|Papers]] for full details, authors, links, etc..

### On the Parallelization of UCT

An early paper, most of which has been superseded.

3 methods of doing distributed MCTS.

1. Root parallelization
2. Root parallelization with occasional cross-thread updates
3. Leaf parallelization done badly (w/o virtual losses and with all threads doing rollouts from the same node and the master thread waiting for results)

Results were fairly flat across the different methods.

- Using method (1) gives nearly all of the benefits.
- Method (2) is better than 1 when the number of iterations in increased from 3,000 to 10,000.
- Method (3) lies between (1) and (2).

### Scalable Distributed Monte-Carlo Tree Search

Not finished yet.  Key takeaway so far is that it's worth reading "A Lock-free Multithreaded Monte-Carlo Tree Search Algorithm".

Two other interesting points so far...

- It might be worth not expanding children of a node until the node has had at least N visits (with suggested N=4 for Go).  Issue #340 covers this.
- Depth-first UCT is the main contribution of this paper.  This means that updates only go back up the tree to the point that they would have made a difference to the selection path.  The next select works its way down from that point.  Results are aggregated when eventually propagated up.  This considerably reduced contention at the root.