```js 
{
 entities: {
  users: {
   5: {
    id: 5
    username: The_Prezident,
    email: president@u.rochester.edu,
    member since: May 4th, 2021
   },
   12: {
    id: 12
    username: Dean_of_Arts_and_Sciences,
    email: dean@u.rochester.edu,
    member since: December 1st, 2015
   },
   92: {
    id: 92
    email: igainedthefreshman15@u.rochester.edu,
    member since: August 31st, 2020
   },
   23 {
    id: 23
    email: libraian@u.rochester.edu,
    member since: June 1st, 2016
   }
  },
  notes: {
   1: {
    id: 1,
    title: "Alas, we are back for yet another school year.",
    authorId: 5,
    created: 'Two days ago'
   },
   12: {
    id: 12,
    title: "REMINDER!!111"
    body: "Don't forget to register for classes.",
    authorId: 92,
    notebookId: 1,
    created: 'a few seconds ago'
   },
   15: {
    id: 15,
    title: "Untitled" (default value)
    body: "Today's todos: Register for class, go to the gym. Talk to girl in 
    chem lab."
    authorId: 92,
    notebookId: 1
    created: '17 minutes ago'
   },
   28: {
    id: 28,
    title: "Pick a better mascot.",
    body: "Need more compelling mascot design if president is ever going to 
    oblige. A yellow jacket though...seriously?",
    authorId: 12,
    notebookId: 4,
    created: 'Yesterday'
   }
  },
  notebooks: {
   2: {
    id: 2,
    name: "Things I Need to Do Freshman Year",
    authorId: 92
   },
   4: {
    id: 4,
    name: "Mascot Ideas",
    authorId: 28
   }
  },
  tags: {
   4: {
    id: 4
    name: 'sports',
    authorId: 28
   },
   5: {
    id: 5,
    name: 'mascot_pitches',
    authorId: 28
   },
   6: {
    id: 6,
    name: 'important!'
    authorId: 92,
   }
  },
  taggedNotes: {
   1: {
    id: 1,
    tagId: 4,
    noteId: 28
  },
   3: {
    id: 3,
    tagId: 5, 
    noteId: 28
   }
  }
 },

 ui: {
  modal: false,
  loading: true
 },

 session: {
  currentUserId: 5
 },

 errors: {
  createTag: ['Tag name already present.'],
  login: ["Incorrect password"],
  login: ["There is no account for the username or email you entered."],
  createUser: ["This email address is already in use."],
  createUser: ["Password is a required field."]
 }
}
```