Welcome to the drone_extend wiki!

Check parameter:
1. [sdf_map](#sdf_map)


[sdf_map](#sdf_map)
=======
```xml
<param name="sdf_map/obstacles_inflation"     value="0.099" />
```
| Parameter | Case 1 | Case 2 |
| --- | --- | --- |
| `sdf_map/obstacles_inflation` = `0.099` or `0.99` | <img src="https://user-images.githubusercontent.com/69444682/164759327-8f9e85bd-2439-4f18-9384-54d0ad80efd7.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164759514-acb6f927-69d0-4ac4-92b3-7a594d534c2f.png" width="500"> |
| <img src="https://user-images.githubusercontent.com/69444682/164763660-519c2bc1-877e-4dcd-9e2c-ee71f64e3572.png" width="400"> | <img src="https://user-images.githubusercontent.com/69444682/164763011-b8f217fd-de8d-4f4f-bc49-8450561c781c.png" width="500"> | <img src="https://user-images.githubusercontent.com/69444682/164762857-30486dea-9810-42ac-9f1f-f820c5f0a120.png" width="500"> |
| show control points |``` bool KinoReplanFSM::callKinodynamicReplan() { \\     visualization_->drawGeometricPath(plan_data->kino_path_, 0.075, Eigen::Vector4d(1, 1, 0, 0.4)); \\ visualization_->drawBspline(info->position_traj_, 0.1, Eigen::Vector4d(1.0, 0, 0.0, 1), true, 0.2, Eigen::Vector4d(1, 0, 0, 1)); ```| |
|  |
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