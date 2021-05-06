##Frontend Structural Hierarchy

* Root
  * App
    * Nav Bar
    * Left Nav Bar
      * Dropdown menus, note creation
  * Main

## Logged out?
* `/`
  * `Splash`
* `/register`
  *RegistrationForm
* `/login`
  *LoginForm

## Logged in?
*`/` redirects to `/notes`
* `/notes`
  * `notesContainer`
    * `notesIndex`
  * `updateNotesContainer` - rendered along with `notesContainer` to provide the ability to edit in place. 
* `/notes/noteId`
    * `notesIndexItem` - filtered by `noteId`

* `/notebooks`
  * `notebooksContainer`
    * `notebooksIndex`
* `/notebooks/notebookId
  * `notebooksContainer`
    * `notebookIndexItem` - filtered by `notebookId`
* `/notebooks/notebookdId/noteId
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebookIndexItem` - filtered by `noteId`

* `/tags`
  * `tagsContainer`
    *`tagsIndex
  

* `/notebooks`






