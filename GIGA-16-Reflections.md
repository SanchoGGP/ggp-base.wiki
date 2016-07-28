These are personal reflections on the [GIGA-16 papers](http://giga16.ru.is/GIGA-16-Proceedings.pdf), particularly with respect to their relevance to Sancho.

### Optimizing Propositional Networks

This paper reviews the effectiveness of the basic propnet optimization steps that are available in `ggp-base`.  Sancho already does considerably more advanced propnet optimization, so nothing to learn here.  (The authors also appear to be incapable of spelling names correctly.  Steve Draper appears as "Darper" and Richard Emslie appears as "Emsile".)

### Grounding GDL Game Descriptions

This paper introduces an alternative method of grounding a game description.  For most games it appears to be a little bit quicker than the current ggp-base grounder (which Sancho uses).  Alex is thinking about trying to implement it in ggp-base.  Will likely wait to see where he gets to because the potential benefits are probably marginal at the moment.  The new grounding method also typically produces very slightly smaller propnets - but that's before all the optimization steps.  No idea whether they'll still be smaller after all the optimization steps.

### A General Approach of Game Description Decomposition for General Game Playing

### GDL-III: A Description Language for Epistemic General Game Playing

### Stochastic Constraint Programming for General Game Playing with Imperfect Information

### Generating Sokoban Puzzle Game Levels with Monte Carlo Tree Search

From reading the abstract, there's nothing relevant to Sancho here.

### An Investigation into the Effectiveness of Heavy Rollouts in UCT

### Evolving UCT Alternatives for General Video Game Playing

