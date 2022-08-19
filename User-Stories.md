## Portfolio

### Create a new portfolio

* When a new user is created, a new portfolio is automatically created for them.

### Viewing Portfolio

* As a logged-in user, I want to be able to view my portfolio.
  * When I'm on the `/dashboard/` page:
    * I can view the stocks I own
    * I can view a graph representing the amount of money I own
    * I can view up to date market news
  
  * When I'm on the `/stocks/symbol` page:
    * I can buy a company's stock
    * I can sell a company's stock if I own stocks

* As a logged in user, I interact with the watchlist.
  * When I'm on the `/watchlist/:id` page.
      * I can add and delete stocks on that watchlist.


## Watchlist

### Create a new watchlist

* As a logged in user, I want to be able to create new watchlists.
  * When I'm on the `/watchlist` page:
    * I can create and submit a new watchlist with a name.
      * So that I can add stocks to my watchlist.

### Viewing watchlist

* As a logged in user, I want to be able to view my watchlists.
  * When I'm on the `/watchlist/:id` page:
    * I can view the specific watchlist I created.

* As a logged in user, I interact with the watchlist .
  * When I'm on the `/watchlist/:id` page.
      * I can  add and delete stocks on that watchlist.

### Updating watchlist

* As a logged in user, I want to be able to edit my watchlist by clicking an Edit button associated with the watchlist.
  * When I'm on the  `/watchlist/:id` pages:
    * I can click "Edit" to make permanent changes to the watchlist I have created.
      * So that I can make changes or fix any errors I make in my watchlist.

### Deleting watchlist

* As a logged in user, I want to be able to delete my watchlist by clicking an Delete button associated with the watchlist.
  * When I'm on the  `/watchlist/:id` pages:
    * I can click "Delete" to make permanently delete the watchlist I have created.

## Asset Details

### Viewing Details of an asset

* As a logged in __or__ logged out user, I want to be able to view deetailed information of a stock/asset.
  * When I'm on the `/stocks/:symbol` page:
    * I can view up to date details of a stock.
      * So that I can make decisions on what to invest in.

### Buying stocks

* As a logged in user, I want to be able to choose the number of stocks to buy.
  * When I'm on the `/stocks/:symbol` page:
    * I can choose the number of stocks i want to buy on a form.
      * So that I can allocate my buying power to suit my needs.

* As a logged in user, I want to be able to place an order of stocks.
  * When I'm on the `/stocks/:symbol` page:
    * I can click a button to confirm my decision to buy stocks.
      * So that I can add to my portfolio and start making money.

### Selling stocks

* As a logged in user, I want to be able to choose the number of stocks to sell.
  * When I'm on the `/stocks/:symbol` page:
    * I can choose the number of stocks i want to sell on a form (if i own stocks of the asset in question).
      * So that I can allocate my selling power to suit my needs.

* As a logged in user, I want to be able to sell stocks i own.
  * When I'm on the `/stocks/:symbol` page:
    * I can click a button to confirm my decision to sell stocks (if i own stocks of the asset in question).
      * So that I can add to my portfolio and start making money.

### Adding assets to a watch list

* As a logged in user, I want to be able to add assets to a watch list.
  * When I'm on the `/stocks/:symbol` page:
    * I can click the "Add to list" button to add the asset to a list i have previously created.
      * So that I can keep track of trends on my dashboard.

### Removing assets from a watch list

* As a logged in user, I want to be able to remove assets from a watch list.
  * When I'm on the `/stocks/:symbol` page:
    * I can click the "Remove from list" button to remove the asset from a list i have previously created and added the asset to.
      * So that I can stop watching assets that no longer interest me.