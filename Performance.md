<table border="0" class="dataframe">
<caption><b>Table 1</b>: Single-core performance</caption>
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th></th>
      <th colspan="3" halign="left">MZone-cycles/sec</th>
    </tr>
    <tr>
      <th></th>
      <th></th>
      <th>Computer name:</th>
      <th>Xeon Phi<br>KNL 7210</th>
      <th>(2x) Broadwell<br>E5-2680 v4</th>
      <th>(2x) Skylake-SP<br>Gold 6148</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="6" valign="top">Hydro Sod</th>
      <th rowspan="3" valign="top">PLM</th>
      <th>HLLC</th>
      <td>1.533</td>
      <td>2.730</td>
      <td>4.503</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>1.618</td>
      <td>2.868</td>
      <td>4.880</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>1.555</td>
      <td>2.872</td>
      <td>4.654</td>
    </tr>
    <tr>
      <th rowspan="3" valign="top">PPM</th>
      <th>HLLC</th>
      <td>0.752</td>
      <td>1.336</td>
      <td>2.411</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>0.762</td>
      <td>1.365</td>
      <td>2.528</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>0.762</td>
      <td>1.361</td>
      <td>2.424</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">MHD Brio-Wu</th>
      <th rowspan="3" valign="top">PLM</th>
      <th>HLLD</th>
      <td>0.705</td>
      <td>1.340</td>
      <td>2.403</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>0.803</td>
      <td>1.406</td>
      <td>2.307</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>0.649</td>
      <td>1.143</td>
      <td>1.921</td>
    </tr>
    <tr>
      <th rowspan="3" valign="top">PPM</th>
      <th>HLLD</th>
      <td>0.392</td>
      <td>0.719</td>
      <td>1.291</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>0.419</td>
      <td>0.749</td>
      <td>1.259</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>0.373</td>
      <td>0.666</td>
      <td>1.119</td>
    </tr>
  </tbody>
</table><table border="0" class="dataframe">
<caption><b>Table 2</b>: Full node performance</caption>
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th></th>
      <th colspan="3" halign="left">MZone-cycles/sec</th>
    </tr>
    <tr>
      <th></th>
      <th></th>
      <th>Computer name:</th>
      <th>Xeon Phi<br>KNL 7210</th>
      <th>(2x) Broadwell<br>E5-2680 v4</th>
      <th>(2x) Skylake-SP<br>Gold 6148</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="6" valign="top">Hydro Sod</th>
      <th rowspan="3" valign="top">PLM</th>
      <th>HLLC</th>
      <td>66.908</td>
      <td>29.444</td>
      <td>40.750</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>67.405</td>
      <td>29.440</td>
      <td>40.764</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>67.094</td>
      <td>29.418</td>
      <td>40.820</td>
    </tr>
    <tr>
      <th rowspan="3" valign="top">PPM</th>
      <th>HLLC</th>
      <td>40.279</td>
      <td>20.269</td>
      <td>32.248</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>40.182</td>
      <td>20.328</td>
      <td>32.403</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>40.196</td>
      <td>20.336</td>
      <td>32.234</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">MHD Brio-Wu</th>
      <th rowspan="3" valign="top">PLM</th>
      <th>HLLD</th>
      <td>30.886</td>
      <td>16.244</td>
      <td>22.711</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>32.526</td>
      <td>16.483</td>
      <td>22.757</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>29.145</td>
      <td>15.140</td>
      <td>22.673</td>
    </tr>
    <tr>
      <th rowspan="3" valign="top">PPM</th>
      <th>HLLD</th>
      <td>19.378</td>
      <td>11.123</td>
      <td>17.733</td>
    </tr>
    <tr>
      <th>HLLE</th>
      <td>20.430</td>
      <td>11.313</td>
      <td>17.684</td>
    </tr>
    <tr>
      <th>Roe</th>
      <td>18.972</td>
      <td>10.623</td>
      <td>17.495</td>
    </tr>
  </tbody>
</table>