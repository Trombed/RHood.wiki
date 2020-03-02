The following routes, will be rendered when user is not logged in


* Splash
  * `/login`
    * SessionForm
  * `/signup`
    * NewUserForm

The following routes, defined in App will be rendered when the user is logged in.
* `/`
Home
  * `/NavBar`
    * Navbar
  * `/portfolio`
    * Portfolio
  * `/watchlist`
    * WatchList
  * `/stock/:stockId`
    * StockShow
  * `/user/:userId`
    * Profile




