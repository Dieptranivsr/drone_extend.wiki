* kino_replan.launch
```xml
  <!-- global parameters -->
  <arg name="max_vel" default="0.5" />
  <arg name="max_acc" default="0.25" />
```

* kino_algorithm.launch
```xml
  <!-- kinodynamic path searching -->
    <param name="search/max_tau" value="2" type="double"/>
    <param name="search/init_max_tau" value="3" type="double"/>
```

* kinodynamic_astar.cpp
```c++
int KinodynamicAstar::search(Eigen::Vector3d start_pt, Eigen::Vector3d start_v, Eigen::Vector3d start_a,
                             Eigen::Vector3d end_pt, Eigen::Vector3d end_v, bool init, bool dynamic, double time_start)
{
    ...
    double res = 1 / 2.0, time_res = 1 / 4.0, time_res_init = 1 / 20.0;
    ...
}
```