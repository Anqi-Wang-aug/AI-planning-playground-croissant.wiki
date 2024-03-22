# Definition 

- The estimation of costs for a state to a goal

- Notation: $h(s)$ where $s$ is a state

# Properties of Heuristic Function

## Admissible

A heuristic is admissible if it never overestimates a path to a goal 

Rewrite this in a formula: suppose $h^{\*}(s)$ is a perfect heuristic for a state, then if a heuristic is admissible, $h(s)\leq h^*(s)$

## Consistent

For a parent state $s$ and a child state $s'$, the heuristic is consistent if $h(s)-h(s') \leq c(s, s')$

# Example Heuristics

## Goal-Counting Heuristics 

Count the number of goals met in each state. 

## Manhattan Distance
- Basic formula: $md = |y_1-y_0|+|x_1-x_0|$
### If there are more than one goals...
- Closest manhattan: $min(md_1, md_2, ...)$
- Furthest manhattan: $max(md_1, md_2, ...)$
- The sum of Manhattan distances to all goals: $\sum_{i=1} md_i$ 

# Dominate Relation between Heuristics

Suppose $h_1(s)$ dominates $h_2(s)$, then $h_1(s)\geq h_2(s)$
 