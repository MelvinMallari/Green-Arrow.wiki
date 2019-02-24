
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/` - `loggedOut`
  * `Splash`
* `/` - `loggedIn`
  * `PortfolioChart`
  * `NewsIndex`
    * `NewsIndexItem`
  * `StockIndexList`
    *u `StockIndexItem`
  * `WatchIndexList`
    * `WatchIndexItem`
  * `PortfolioIndexList`
    * `PortfolioIndexItem`
* `/login` 
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/stocks/:symbol`
  * `StockChart`
  * `StockIntro`
  * `StockSidebar`
    * `StockBuy`
    * `StockSell`
  * `StockNewsIndex`
    * `StockNewsIndexItem`

### BONUS

* `/stocks/:account`
  * `ValueDistribution`
  * `ShareDistribution`