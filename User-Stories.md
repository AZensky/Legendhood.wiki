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
