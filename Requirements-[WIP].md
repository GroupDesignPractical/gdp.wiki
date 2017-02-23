Here are some requirements...

# System architecture

Making use of MVC

The model and the controller are implemented by a Haskell webserver with the [`servant`](https://haskell-servant.github.io/), with modules collecting data from different sources. This information is then exposed as a JSON API,with the view implemented as a webapp with JavaScript/HTML/CSS.