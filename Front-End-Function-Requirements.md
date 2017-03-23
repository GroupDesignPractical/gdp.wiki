<table>
<tr>
<col width="25%">
<td style="width: 25%">
Function
</td>
</col>
<col width="25%">
<td style="width: 25%">
Purpose
</td>
</col>
<col width="25%">
<td style="width: 25%">
Returns
</td>
</col>
<col width="25%">
<td style="width: 25%">
Example Output
</td>
</col>
</tr>
<tr>
<td>
getMarkets
</td>
<td>
Returns a list of markets that data exists for.
</td>
<td>
[<br>
{<br>
UID: number, <br>
Name: string <br>
}<br>
]
</td>
<td>
[<br>
{1500, 'FTSE 100'}, <br>
{1400, 'Dow Jones'}, <br>
{1232, 'Crude Oil'}<br>
]
</td>
</tr>
<tr>
<td>
getTrendSources
</td>
<td>
Returns a list of trend sources that data exists for.
</td>
<td>
String[]
</td>
<td>
[<br>
'Facebook', <br>
'Twitter'<br>
]
</td>
</tr>
<tr>
<td>
getNewsSources
</td>
<td>
Returns a list of news sources that data exists for.
</td>
<td>
String[]
</td>
<td>
[<br>
'BBC News', <br>
'Reuters'<br>
]
</td>
</tr>
</table>