This is the organization of the components.

* Root
  * App
    * NavBar
      * Logo, clickable, returns to user profile
      * Home, clickable, returns to user profile
      * My Books, clickable, shows to user's bookshelves page
      * Browse, clickable dropdown
      * Community, clickable dropdown
      * Searchbar
      * Notification bell, clickable dropdown
      * Groups, clickable dropdown
      * Messages
      * Friends, clickable, shows to user's friends/follows
      * User show, clickable dropdown shows to user's friends/follows
    * Main Component
    * Footer

The following routes of the App will render the Main Component.

* /
  * Splash
* /signin
  * SessionForm
* /signup
  * SessionForm
* /users/:user_id
  * Currently Reading Component
  * 2020 Reading Challenge Component
  * Want to Read Component
  * Bookshelves Component
    * Bookshelves
  * User's feed Component
  * News Component
  * Recommendations Component
  * Awards Component
* /books
  * booksIndex
    * Book
* /books/:book_id
  * Book
    * Reviews
* /bookshelfs/:bookshelf_id
  * Bookshelf
    * Books
