## HTML
* GET /StaticPagesController#root

## API Endpoints
### ```users```
* ```GET /api/user/:id``` - Returns a user
* ```POST /api/users``` - Sign up
### ```session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### ```folders```
* ```GET /api/folders``` - Returns all folders
* ```GET /api/folders/:id``` - Shows a folder
* ```POST /api/folders``` - Create folder
* ```PATCH /api/folders/:id``` - Edit a folder
* ```DELETE /api/folders/:id``` - Delete a folder
### ```decks```
* ```GET /api/decks```- Shows all sets
* ```POST /api/decks```- Create set
* ```GET /api/decks/:id``` - Shows a set
* ```PATCH /api/decks/:id``` - Edit a set
* ```DELETE /api/decks/:id``` - Delete a set

## ```cards```
* ```GET /api/cards```- Show all cards
* ```GET /api/card/:id``` - Shows a card
* ```POST /api/cards``` - Create card
* ```PATCH /api/card/:id``` - Edit a card
* ```DELETE /api/card/:id``` - Delete a card

## Topics
* GET /topics/:category - Shows all sets related to category