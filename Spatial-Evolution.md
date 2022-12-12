The basic steps are the same as non-spatial evolution. The only change is that there is a newly added spatial component that constrains the area of search per cell. In the previous algorithm, at each selection process, the scope was the whole population but in this spatial evolutionary algorithm, each host algorithm limits the scope to directly adjacent ones by comparing test scores.
1. initialize population
2. fitness calculation
3. selection/migration
4. mutation
5. rpt 2-4
The dimension hyperparameter sets the scope of search; the default is 3; 3x3 cells around the host are searched through and the one with the highest score will be selected. Currently, the selection is deterministic. In GA, roulette wheel selection is common where a parent is probabilistically selected based on its score. When I tried this with the spatial evolutionary GA, the learning rate destabilize and did not improve. For this particular algorithm, the selection is not probabilistic but deterministic with the cell copying the highest individual within the search space.
