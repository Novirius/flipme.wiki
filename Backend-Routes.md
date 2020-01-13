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
### ```sets```
* ```GET /api/sets```- Shows all sets
* ```POST /api/sets```- Create set
* ```GET /api/sets/:id``` - Shows a set
* ```PATCH /api/sets/:id``` - Edit a set
* ```DELETE /api/sets/:id``` - Delete a set

## ```cards```
* ```GET /api/cards```- Show all cards
* ```GET /api/card/:id``` - Shows a card
* ```POST /api/cards``` - Create card
* ```PATCH /api/card/:id``` - Edit a card
* ```DELETE /api/card/:id``` - Delete a card

## Topics
* GET /topics/:category - Shows all sets related to category