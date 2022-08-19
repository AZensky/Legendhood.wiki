## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button under the account section on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.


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

## Stock/Asset Search

### Searching

* As a user, I want to be able to search for stocks using the search bar.
  * When I'm on any page besides the landing page, login page, and signup page:
    * I would like to be able to enter a search query in the search bar.
    * I would like the search bar to display the stocks that match the input I am typing.
  * When I enter invalid data on the search bar:
    * I would like the website to inform me that there are no stacks that match the input.
  *When I enter valid data on the search bar:
    * I would like to be able to navigate to a stock details page that matches my input.
