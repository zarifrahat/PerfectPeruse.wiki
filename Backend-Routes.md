## HTML
* GET / StaticPagesController#root

## API Endpoints
### users

* GET /api/users/:id - Gets single User page
* POST /api/users - User sign up
* PATCH /api/users/:id - Edit User profile if it is your own

### session
* POST /api/session - Sign in
* DELETE /api/session - Sign out

### books
* GET /api/books - Gets all books
* GET /api/book/:id - Gets a single book

### bookshelves
* GET /api/users/:user_id/bookshelves - Gets all shelves of the chosen user
* GET /api/users/:user_id/bookshelves/:id - Gets single shelf of the selected id
* POST /api/users/:user_id/bookshelves - Creates a new bookshelf 
* DELETE /api/users/:user_id/bookshelves/:id - Removes a bookshelf of the selected id

### reviews 
* GET /api/books/:book_id/reviews - Gets all reviews for book of the selected id
* POST /api/books/:book_id/reviews - Creates a review for book of the selected id
* PATCH /api/books/:book_id/reviews/:id - Edit a review for book of the selected id, if it is your own.
* DELETE /api/books/:book_id/reviews/:id - Delete a review for book of the selected id, , if it is your own.


