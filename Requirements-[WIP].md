Here are some requirements...

# User Interface

Vague Design: ![](https://github.com/GroupDesignPractical/gdp/blob/master/Design%20v2.png)

The user can access the system with a web interface. The main part of the web interface is a graph.

The graph has a set of controls that allow the user to select the time scale, with options of 1 month, 6 months or 1 year. It also has controls to allow the user to move from one time frame to another, e.g. from 2007 to 2008.

Three types of data shall be shown on the graph:

1. Market and share prices
2. Trending media feeds
3. Links to predictions from market experts

There will be options for the user to select which markets or share prices they want to see on the graph, which media feeds to show trends from, and which sources to show prediction links from.

INSERT HERE about bar types

INSERT HERE about colours and shapes

INSERT HERE about market search and suggestions

# System architecture

Making use of MVC

The model and the controller are implemented by a Haskell webserver with the [`servant`](https://haskell-servant.github.io/), with modules collecting data from different sources. The webserver can collate and process information as required, tidying up the end result. This is then exposed as a JSON API, with the view implemented as a webapp with JavaScript/HTML/CSS.

# Providing live suggestions

This tool will take as input the data being depicted live on the graph, and will make suggestions based on any similarities it finds (much like the suggestions bar on an e-commerce website). 
For eg.: If crude oil prices and the stock price of Airline Company #1 are being mapped, then the tool will suggest adding to the graph Airline Company #2. The name will be hyperlinked, so clicking on the suggestion will be equivalent to typing in "Airline Company #2" in the search bar.

_Ideas that would be good to implement based on time availability:_  

_1. Give suggestions based on real time data - using the example above, instead of just looking for similarities, the suggestion should provide "Airline Company #3" if the stock of Airline Company #3 was on the rise, or if there had been some mention of Airline Company #3 on social media or in an analyst's report in recent past._  

_2. Personalise suggestions based on user history. However, this will depend on the time availability to implement different user identities and the history tracking modules._

#Obtaining data from social media and news sources

This module will use the Twitter Search API(https://dev.twitter.com/rest/public/search) and NewsAPI(https://newsapi.org/) _(and potentially The Facebook Graph API later on)_  to obtain data about the trending topics and current events. In both cases, an HTTP client will query the APIs and bring the JSON format responses in the form required for data analysis. 

1. The Twitter Search API will be used to search for trends in a certain geographical location(or worldwide) and to retrieve the tweet-volume for the last 24 hours for every trending topic(if this is available). Some processing will have to be done to restrict the trends we analyse to those with names in English (or at least to only those using the Latin alphabet). 

2. The NewsAPI will be used to obtain a metadata for popular articles from different international sources, containing the title, URL address, and a short description of each article.