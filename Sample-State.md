```
{
  entities: {
     users: {
      1: {
        id: 1,
        username: "John Doe",
        email: "johndoe@gmail.com",
        bookshelfIds: [1, 2, 3],
        reviewsIds: [1,2,3,4,5]

      },
       2: {
        id: 2,
        username: "Jane Doe",
        email: "janedoe@gmail.com",
        bookshelfIds: [4, 5, 6,7],
        reviewsIds: [6,7,8,9,10]
      },
       3: {
        id: 3,
        username: "Ron Baelish",
        email: "ronbaelish@gmail.com",
        bookshelfIds: [8, 9, 10],
        reviewsIds: [11,12,13,14,15]
      },
       4: {
        id: 4,
        username: "Ella Mango",
        email: "ellamango@gmail.com",
        bookshelfIds: [11, 12, 13],
        reviewsIds: [16, 17, 18, 19, 20]
      }
     },
     books: {
       1: {
         id: 1,
         title: "Of Mice and Men",
         author: "John Steinbeck",
         rating: 4.78,
         summary: "The one where the two guys work on a farm and then one of them has to kill the other one.",
         reviewerIds: [1]
       },
       2: {
         id: 2,
         title: "The Old Man and the Sea",
         author: "Ernest Hemingway",
         rating: 4.98,
         summary: "The one where the old man makes the catch of his life.",
         reviewerIds: [2]
       },
       3: {
         id: 3,
         title: "The Stand",
         author: "Stephen King",
         rating: 4.54,
         summary: "The one about the pandemic thats hitting a little too close to home right now.",
         reviewerIds: [3]
       },
       4: {
         id: 4,
         title: "A Wizard of Earthsea",
         author: "Ursula K. Le Guin",
         rating: 4.92,
         summary: "The one about the reckless wizard who has to hunt a shadow to the ends of the earth.",
         reviewerIds: [4]
       },
     },
     bookshelves: {
       1: {
         id: 1,
         bookshelf_name: "Read",
         owner_id: 1,
         bookIds: [1,2]
       },
       2: {
         id: 2,
         bookshelf_name: "Currently Reading",
         owner_id: 1,
         bookIds: [1,3]
       },
       3: {
         id: 3,
         bookshelf_name: "Want to Read",
         owner_id: 1,
         bookIds: [1,4]
       },
       4: {
         id: 4,
         bookshelf_name: "Read",
         owner_id: 2,
         bookIds: [2,3]
       },
       5: {
         id: 5,
         bookshelf_name: "Currently Reading",
         owner_id: 2,
         bookIds: [2,4]
       },
       6: {
         id: 6,
         bookshelf_name: "Want to Read",
         owner_id: 2,
         bookIds: [2,3]
       },
       7: {
         id: 7,
         bookshelf_name: "Fantasy",
         owner_id: 2,
         bookIds: [1,2,3]
       }
     },
     reviews: {
       1: {
         id: 1,
         reviewer_id: 1,
         book_id: 1,
         rating: 4.5,
         body: "This was a great book. Would recommend!"
       },
       2: {
         id: 2,
         reviewer_id: 2,
         book_id: 2,
         rating: 4.9,
         body: "This was a very good book. I told all my friends to read it!"
       },       
       3: {
         id: 3,
         reviewer_id: 3,
         book_id: 3,
         rating: 4.0,
         body: "Im so glad this was required reading at my high-school!"
       },       
       4: {
         id: 4,
         reviewer_id: 4,
         book_id: 1,
         rating: 5.0,
         body: "Anyone still reading this in 2020?"
       },
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review failed to post"],
  },
  session: { currentUserId: 4 }
}
```