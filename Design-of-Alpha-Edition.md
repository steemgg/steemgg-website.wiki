# Main Page

![Main Page Mockup](https://i.imgur.com/r17OcPd.png)

## Right Header
* "New Game" button - to create a new game
* "Login" button / "Logout" button - login and logout
* "Register" button - redirect to steemit register page (https://steemit.com/pick_account)

### Editor's Choice
* 5 games on the main page
* Each game has: Icon, Title, Author, Payout(Total), Votes(Total)
* If players click the Icon or Title, then redirect to the game playing page

### New Created
* Order is sorted by the game created for the first time(stored in local db and get a new game id), but not the "Activity" posting timestamp (which is sent to steemit every 7 days)
* 10 games on the main page
* Each game has: Icon, Title, Author, Payout(Total), Votes(Total)
* If players click the Icon or Title, then redirect to the game playing page
* At the right bottom corner of this category, there is a "More>>>" button/link; If players click this button/link, then go to "New Created Games" Page, to browser all the new created games

### Top Payout
* Order is sorted by the total Payout which is a sum of all the Payout of existing "Activity"(Post) in history
* 10 games on the main page
* Each game has: Icon, Title, Author, Payout(Total), Votes(Total)
* If players click the Icon or Title, then redirect to the game playing page
* At the right bottom corner of this category, there is a "More>>>" button/link; If players click this button/link, then go to "Top Payout Games" Page, to browser all the top payout games

### Top Voted
* Order is sorted by the total Votes which is a sum of all the Votes of existing "Activity"(Post) in history
* 10 games on the main page
* Each game has: Icon, Title, Author, Payout(Total), Votes(Total)
* If players click the Icon or Title, then redirect to the game playing page
* At the right bottom corner of this category, there is a "More>>>" button/link; If players click this button/link, then go to "Top Voted Games" Page, to browser all the top voted games

## "Create New Game" Page

![Create New Game](https://i.imgur.com/36dMhOE.png)

* Cover Image - (TODO: size limitation)
* Title - Max 128 characters; saved to local db, but not sent to steemit
* Description - Max 3000 characters; saved to local db, but not sent to steemit
* Category - a selectable item list (TODO: category items)
* Upload - upload the zip file of game
* Activity Title - the same as "Title"; sent to steemit, but not saved to local db
* Activity Description - the same as "Description"; sent to steemit, but not saved to local db
* Submit - submit to steemitgame and wait for auditing

## "Edit Game xxx" Page

![Edit Game](https://i.imgur.com/Mz0micU.png)

* Cover Image - (TODO: size limitation)
* Title - Max 128 characters; saved to local db, but not sent to steemit
* Description - Max 3000 characters; saved to local db, but not sent to steemit
* Category - a selectable item list (TODO: category items)
* Upload - upload the zip file of game
* "Update Game Info" button - Only update game information, not sent to steemit 
* Activity Title - the same as "Title"; sent to steemit, but not saved to local db
* Activity Description - the same as "Description"; sent to steemit, but not saved to local db
* "Update Current Activity" button - update current activity information; update to steemit 
* "Publish New Activity" button - publish a new activity; sent to steemit

## "Submitted Games" Page

![Audit Page](https://i.imgur.com/BaTwiNt.png)

![Audit Game Status](https://i.imgur.com/OtFT5YE.png)

* Audit team use this page to browse all games, to verify whether the games are according to some regular RULES.
* System have a config list of auditors
* All auditors should also login by their steemit accounts
* Game status: "Submitted", "Published", "Declined"
* Only "Published" Game can be shown on our web site
* A "Submitted" game could be declined by auditor and its status to be "Declined" - eg. new submitted game is declined by auditor, so not show on our web site
* Audit comment could be implemented by using steemit comment, which is posted under the parent post

## "Reported Games" Page

![Audit Page](https://i.imgur.com/BaTwiNt.png)

![Audit Game Status](https://i.imgur.com/OtFT5YE.png)

* Audit team use this page to browse all reported games, to verify whether the games are according to some regular RULES.
* System have a config list of auditors
* All auditors should also login by their steemit accounts
* Game status: "Waiting for Audit", "Published", "Declined"
* A "Published" game could be declined by auditor and its status to be "Declined" - eg. a published game is reported by some players as "Bad" game, then auditor can judge it and decline it then
* Audit comment could be implemented by using steemit comment, which is posted under the parent post

## "Playing Game" Page

![Playing Game](https://i.imgur.com/V95sYY6.png)

* Title
* Author
* HTML5 Canvas (Game Play itself)
* Payout (Total)
* Votes (Total)
* Report - Let players report "Bad" games, and then the auditors will look into and judge then
* Description - Game description
* Current Activity - The latest "Activity" post, query from steemit directly
* Comments List - Comments based on the latest "Activity" post, query from steemit directly

