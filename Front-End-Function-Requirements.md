<table>
<tr>
<col width="20%">
<col width="20%">
<col width="30%">
<col width="30%">
<td style="width: 25%">
Function
</td>
<td style="width: 25%">
Purpose
</td>
<td style="width: 25%">
Returns
</td>
<td style="width: 25%">
Example Output
</td>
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
<tr>
<td>
getMarketData(UID: number, startDate: date, endDate: date)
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
Dates should be strings of format 'dd/mm/yyyy'.
UIDs for markets should begin with a 1, and should be tabulated here:
<table>
<tr>
<td>
UID
</td>
<td>
Market Name
</td>
</tr>
<tr>
<td>
...
</td>
<td>
...
</td>
</tr>
</table>
UIDs for trend sources should begin with a 2 and should be tabulated here:
<table>
<tr>
<td>
UID
</td>
<td>
Trend Source
</td>
</tr>
<tr>
<td>
...
</td>
<td>
...
</td>
</tr>
</table>
UIDs for article sources should begin with a 3, and should be tabulated here:
<table>
<tr>
<td>
UID
</td>
<td>
News Article Source
</td>
</tr>
<tr>
<td>
...
</td>
<td>
...
</td>
</tr>
</table>