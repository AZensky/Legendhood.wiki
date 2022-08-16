# Group 1 Features List – Robinhood Clone

Below is a list of features included within this application:

## User Authentication
-	New users can create an account with a first name, last name, email and password. Any invalid forms of data will be communicated to the user as validation errors.
-	A demo user button on the main splash page is provided, which logs in with a preloaded demo user.
-	Existing users can log in with their account and start creating and editing their own watchlists and manage their assets, as well as view their watchlists and assets within the app.
-	only logged in users can create their own watchlists, edit watchlists that they have created, and delete watchlists that they have created.
-	Users can logout using the dropdown on their account link in the navbar.

## Asset/Stock Details
-	Upon login, users will be presented with their main dashboard containing the following rendered information:
    -	Portfolio trends shown as a graph. This will detail the current portfolio value and its history.
    -	Current user’s buying power
    -	Watched lists showing all assets in their respective lists created by the user.
    -	Recent news articles that the user can click on and be redirected to an external site displaying those articles

## Asset/Stock Details
-	When a user clicks on an asset listed on the main dashboard, they will be redirected to the asset details page. This page will display details pertaining to the particular asset.
-	On this page a user will then be able to simulate placing orders for stocks using the sidebar forms for buying and selling stocks. This will be reflected in the users portfolio data which is then retrieved and displayed throughout the app in the form of portfolio value.

## Watchlist
-	Users will have their watchlists displayed on their main dashboard when logged in.
-	Users will be able to create watchlists using the “PLUS” icon on the lists component on the main dashboard.
-	Users can then edit and delete watchlists using the ellipses icon on the list component on the main dashboard.
-	Users can click on any of the watchlist items and be redirected to an asset detail page.
-	Users will be able to add assets to their watchlist and remove them through the button on the right side of the asset details page.

## Asset/Stock Search
-	Users will be able to search for assets using a search field on the navigation bar. Valid searches will redirect users to the asset details page for the searched asset.