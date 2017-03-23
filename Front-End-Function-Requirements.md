# Functions

## Listing functions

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
[<br>
{<br>
UID: number, <br>
Name: string <br>
}<br>
]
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
[<br>
{<br>
UID: number, <br>
Name: string <br>
}<br>
]
</td>
<td>
[<br>
'BBC News', <br>
'Reuters'<br>
]
</td>
</tr>
</table>

## Data request functions

<table>
<tr>
<col width="20%">
<col width="20%">
<col width="30%">
<col width="30%">
<tr>
<td>
getMarketData(UID: number, startDate: date, endDate: date)
</td>
<td>
Returns data from the market with requested UID, startDate and endDate. If no data exists, the splits property should be set to 0. Otherwise, any data for the requested date range should be returned.
</td>
<td>
{<br>
timePeriod: { <br>
"start": date, <br>
"end": date, <br>
"splits": number <br>
}, <br>
data: [number]<br>
}
</td>
<td>
getMarkedData(UID = 1001, startDate = "01/03/2017", endDate = "31/03/2017") = <br>
{<br>
timePeriod: {<br>
"start": "05/03/2017", <br>
"end": "18/03/2017", <br>
"splits": 14 <br>
}, <br>
data: [ <br>
123.3, 423.3, 232.3, 423.3, 434.4, 532.1, 494.2, 246.5, 533.3, 543.2, 423.4, 429.0, 496.7, 382.1 <br>
]<br>
}
</td>
</tr>
</table>

# Data Types

## Dates

Dates should be strings of format 'dd/mm/yyyy'.

## UIDS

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