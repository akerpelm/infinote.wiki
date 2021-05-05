```js 
{
entities: {
users: {
  5 {
  id: 5
  username: The_Prezident,
  email: president@u.rochester.edu,
  member since: May 4th, 2021
 },
  12 {
  id: 12
  username: Dean_of_Arts_and_Sciences,
  email: dean@u.rochester.edu,
  member since: December 1st, 2015
 },
  92 {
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
  author_id: 5,
  created: 'Two days ago'
 }
 12: {
  id: 12,
  title: "REMINDER!!111"
  body: "Don't forget to register for classes.",
  author_id: 92,
  notebook_id: 1,
  created: 'a few seconds ago'
 },
 15: {
  id: 15,
  title: "Untitled" (default value)
  body: "Today's todos: Register for class, go to the gym. Talk to girl in 
  chem lab."
  author_id: 92,
  notebook_id: 1
  created: '17 minutes ago'
 },
 28: {
  id: 28,
  title: "Pick a better mascot.",
  body: "Need more compelling mascot design if president is ever going to 
  oblige. A yellow jacket though...seriously?",
  author_id: 12,
  notebook_id: 4,
  created: 'Yesterday'
 }
 },
notebooks: {
 2: {
  id: 2,
  name: "Things I Need to Do Freshman Year",
  author_id: 92
 },
 4: {
  id: 4,
  name: "Mascot Ideas",
  author_id: 28
 }
},
tags: {
 4: {
  id: 4
  name: 'sports',
  author_id: 28
 },
 5: {
  id: 5,
  name: 'mascot_pitches',
  author_id: 28
 },
 6: {
 id: 6,
 name: 'important!'
 author_id: 92,
 }
}
 

ui: {
modal: false

}


```