# ## HTML
GET / StaticPagesController#root

# API Endpoints

## users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## sets
* GET /api/sets - returns relevant sets (filtered by data/params)
* GET /api/sets/:id - returns a set
* POST /api/sets - creates a set
* PATCH /api/sets/:id - edit a set
* DELETE /api/sets/:id - remove a set 

## cards
* GET /api/sets/:set_id/cards/:id - return a card
* POST /api/sets/:set_id/cards - create a card
* PATCH /api/sets/:set_id/cards/:id - edit a card
* DELETE /api/sets/:set_id/cards/:id - delete a card 


## answers
* GET /api/sets/:set_id/cards/:card_id/answers/:id - return an answer
* POST /api/sets/:set_id/cards/:card_id/answers - create an answer
* PATCH /api/sets/:set_id/cards/:card_id/answers/:id - edit an answer
* DELETE /api/sets/:set_id/cards/:card_id/answers/:id - delete an answer

