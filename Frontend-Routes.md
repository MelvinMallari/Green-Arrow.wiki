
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
  * `portfolioChart`
  * `newsIndex`
    * `newsIndexItem`
  * `stockIndexList`
    * `stockIndexItem`
  * `watchIndexList`
    * `watchIndexItem`
  * `portfolioIndexList`
    * `portfolioIndexItem`
* `/login` 
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/stocks/:symbol`
  * `stockChart`
  * `stockIntro`
  * `stockSidebar`
    * `stockBuy`
    * `stockSell`
  * `stockNewsIndex`
    * `stockNewsIndexItem`

### BONUS

* `/stocks/:account`
  * `valueDistribution`
  * `shareDistribution`