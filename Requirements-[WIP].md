Here are some requirements...

# System architecture

Making use of MVC

The model and the controller are implemented by a Haskell webserver with the [`servant`](https://haskell-servant.github.io/), with modules collecting data from different sources. The webserver can collate and process information as required, tidying up the end result. This is then exposed as a JSON API, with the view implemented as a webapp with JavaScript/HTML/CSS.

Vague Design: ![](https://github.com/GroupDesignPractical/gdp/blob/master/Design%20v2.png)

# Providing live suggestions

This tool will take as input the data being depicted live on the graph, and will make suggestions based on any similarities it finds (much like the suggestions bar on an e-commerce website). 
For eg.: If crude oil prices and the stock price of Airline Company #1 are being mapped, then the tool will suggest adding to the graph Airline Company #2. The name will be hyperlinked, so clicking on the suggestion will be equivalent to typing in "Airline Company #2" in the search bar.

_Ideas that would be good to implement based on time availability:_  

_1. Give suggestions based on real time data - using the example above, instead of just looking for similarities, the suggestion should provide "Airline Company #3" if the stock of Airline Company #3 was on the rise, or if there had been some mention of Airline Company #3 on social media or in an analyst's report in recent past._  

_2. Personalise suggestions based on user history. However, this will depend on the time availability to implement different user identities and the history tracking modules._
