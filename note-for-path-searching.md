```
Although we constrain kinodynamic feasibility in the path searching and 
optimization, sometimes we get infeasible trajectories. The basic reason 
is that gradient information tends to lengthen the overall trajectory 
while pushing it far from obstacles. Consequently, the quadrotor has to 
fly more aggressively in order to travel longer distance within the same 
time, which unavoidably causes over aggressive motion if the original 
motion is already near to the physical limits.
```