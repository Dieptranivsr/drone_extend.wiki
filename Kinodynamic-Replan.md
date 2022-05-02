```mermaid
graph LR
  drone_extend --> px4_fast_planner;
  drone_extend --> fast_planner;
```

```mermaid
graph LR
  kino_path_finder->search --> plan_data.kino_path = kino_path_finder->getKinoTraj(0.01);
  path_searching --> bspline;
  bspline --> bspline_opt;
  traj_server --> geometric_controller;
```
```mermaid
graph LR
  path_searching --> bspline;
  bspline --> bspline_opt;
  traj_server --> geometric_controller;
```