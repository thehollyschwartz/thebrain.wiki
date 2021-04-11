
## <sub>tables</sub>
|<sub>property</sub>|<sub>action</sub>|
| :-: | :- |
|<sub>table</sub>|<sub>representation of information in a grid format (_**EX: TV Schedules, Financial Reports, etc.**_)</sub>|

```html
<!-- container for the table -->
<table> 
  <!-- headings of the table -->
  <thead>
    <!-- container for the elements in a row -->
    <tr> 
      <!-- header items in a table to either a column or row -->
      <th></th>
      <th scope=“col”>Fruit</th>
      <th scope=“col”>Veggies</th>
    </tr>
  </thead>
  <!-- body of the table -->
  <tbody> 
    <tr>
      <th scope=“row”>Orange Color</th>
      <!-- items in the table -->
      <td>Orange</td> 
      <td>Carrot</td>
    </tr>
    <tr>
      <th scope=“row”>Red Color</th>
      <td>Apple</td>
      <td>Beet</td>
    </tr>
    <tr>
      <th scope=“row”>Green Color</th>
      <td>Kiwi</td>
      <td>Lettuce</td>
    </tr>
  </tbody>
  <!-- footer of the table -->
  <tfoot> 
    <tr>
      <td></td>
      <td colspan="2">Fruit and Veggies are great!</td>
    </tr>
  </tfoot>
</table>
```
