Welcome to the drone_extend wiki!

Check parameter:
1. [change_code_for_real_flight](https://github.com/Dieptranivsr/drone_extend/wiki/change-code-for-real-flight)
1. [How to build programming from souce code](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/How%20to%20build%20from%20source%20code.md)
1. [How to release source code to Github](https://github.com/Dieptranivsr/drone_extend/wiki/How-to-release-source-code-to-Github)
1. [Show visible ESDF Map](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/Show%20Visible%20ESDF%20Map.md)
1. [note](https://github.com/Dieptranivsr/drone_extend/wiki/note-for-path-searching)
1. [drone_extend](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/md/drone_extend.md)
1. [simulation system](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/md/system.md)
1. [kino_replan](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/md/kino_replan.md)
1. [code](https://github.com/Dieptranivsr/drone_extend/blob/main/sp_code/code.md)
1. [sdf_map](#sdf_map)
1. [plan_manage.cpp](https://github.com/Dieptranivsr/drone_extend/wiki/plan-manage-cplusplus)
1. [fix_install_Fast_Planner](#fix_install_Fast_Planner)

[sdf_map](#sdf_map)
=======
```xml
<param name="sdf_map/obstacles_inflation"     value="0.099" />
```
| Parameter | Case 1 | Case 2 |
| --- | --- | --- |
| `sdf_map/obstacles_inflation` = `0.099` or `0.99` | <img src="https://user-images.githubusercontent.com/69444682/164759327-8f9e85bd-2439-4f18-9384-54d0ad80efd7.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164759514-acb6f927-69d0-4ac4-92b3-7a594d534c2f.png" width="500"> |
| <img src="https://user-images.githubusercontent.com/69444682/164763660-519c2bc1-877e-4dcd-9e2c-ee71f64e3572.png" width="350"> | <img src="https://user-images.githubusercontent.com/69444682/164763011-b8f217fd-de8d-4f4f-bc49-8450561c781c.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164762857-30486dea-9810-42ac-9f1f-f820c5f0a120.png" width="500"> |
| show control points: show_ctrl_pts = true <img src="https://user-images.githubusercontent.com/69444682/164983386-18a6a8b5-aede-4208-b9a5-98b2b9b8589c.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164956784-4c3fd93d-d67e-406d-8754-cfe43af359d2.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164956861-4523fc70-1a1b-4143-a8f1-60c6b44a7729.png" width="500"> |
| `manager/control_points_distance` | `0.5` | `1` |

[fix_install_Fast_Planner](#fix_install_Fast_Planner)
==========================

<img src="https://user-images.githubusercontent.com/69444682/168116363-5c41eac8-ed96-459d-8cd2-25faee709921.png" width="800">

```markdown
|   Markdown   | Rendered HTML |
|--------------|---------------|
|    *Italic*  | *Italic*      | \
|              |               |
|    - Item 1  | - Item 1      | \
|    - Item 2  | - Item 2      |
|    ```python | ```python       \
|    .1 + .2   | .1 + .2         \
|    ```       | ```           |
```
This is parsed below: 

<table>
<thead>
<tr>
<th>Markdown</th>
<th>Rendered HTML</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<pre><code>*Italic*
</code></pre>
</td>
<td>
<p><em>Italic</em></p>
</td>
</tr>
<tr>
<td>
<pre><code>- Item 1
- Item 2</code></pre>
</td>
<td>
<ul>
<li>Item 1</li>
<li>Item 2</li>
</ul>
</td>
</tr>
<tr>
<td>
<pre><code>```python
.1 + .2
```</code></pre>
</td>
<td>
<pre><code class="language-python">.1 + .2
</code></pre>
</td>
</tr>
</tbody>
</table>