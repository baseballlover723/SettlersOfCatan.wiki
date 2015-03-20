# Design architecture overview

* Ruby on Rails backend
* ????? database
* JQuery frontend
* Google+ auth

## Endpoints

* GET /
 - Main page
   - Create game
   - Join random
   - Rules
* POST /games
 - Creates a new game
 - Redirect to game URL
* GET /games/:id
 - View a game in progress
 - Join a game not yet started