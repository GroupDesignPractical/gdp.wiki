Here are some requirements...

# System architecture

Making use of MVC

The model and the controller are implemented by a Haskell webserver with the [`servant`](https://haskell-servant.github.io/), with modules collecting data from different sources. The webserver can collate and process information as required, tidying up the end result. This is then exposed as a JSON API, with the view implemented as a webapp with JavaScript/HTML/CSS.

Vague Design: ![](https://github.com/GroupDesignPractical/gdp/blob/master/Design%20v2.png)