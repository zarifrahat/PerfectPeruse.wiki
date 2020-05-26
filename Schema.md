# Postgres Database Schema

## users
| column name  |  data type |  details | 
|---           |---          |---      |
|  id            |      integer       |    not null, primary key     | 
|     username         |       string      |    not null, indexed, unique     |
|    email          |      string        |     not null, indexed, unique    |   
|    password_digest          |      string        |     not null    |  
|    session_token          |      string        |     not null, indexed, unique    | 
|    created_at          |      datetime        |     not null| 
 |    updated_at          |      datetime        |     not null    | 
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## books
| column name  |  data type |  details | 
|---           |---          |---      |
|  id            |      integer       |    not null, primary key     | 
|     title         |       string      |    not null, indexed     |
|    author          |      string        |     not null    |   
|    genre          |      string        |     not null    |  
|    rating          |      integer        |     not null    |
|    summary          |      text        |     not null    | 
|    created_at          |      datetime        |     not null| 
 |    updated_at          |      datetime        |     not null    | 


## bookshelves
| column name  |  data type |  details | 
|---           |---          |---      |
|  id            |      integer       |    not null, primary key     | 
|     bookshelf_name         |       string      |    not null, indexed, unique     |
|    owner_id	          |      integer        |     not null, indexed, foreign key    |   
|    created_at          |      datetime        |     not null| 
 |    updated_at          |      datetime        |     not null    | 
* owner_id references users
* index on bookshelf_name, unique: true

## reviews
| column name  |  data type |  details | 
|---           |---          |---      |
|  id            |      integer       |    not null, primary key     | 
|     reviewer_id	         |       integer      |    not null, indexed, unique, foreign key     |
|    book_id	          |      integer        |     not null, indexed, foreign key    |  
|    rating          |      float        |     not null|
|    review          |      text        |     not null|  
|    likes          |      integer        |     not null|
|    created_at          |      datetime        |     not null| 
 |    updated_at          |      datetime        |     not null    | 
* reviewer_id references users
* book_id references books



