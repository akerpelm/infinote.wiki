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
  * `updateNotesFormContainer` - rendered along with `notesContainer` to provide the ability to edit in place. 
    * `updateNotesForm`
* `/notes/noteId`
    * `notesIndexItem` - filtered by `noteId`

* `/notebooks`
  * `notebooksContainer`
    * `notebooksIndex`
* `/notebooks/notebookId`
  * `notebooksContainer`
    * `notebookIndexItem` - filtered by `notebookId`
* `/notebooks/notebookdId/noteId`
  * `noteContainer`
    * `notesIndex`
      * `notesIndexItem` - filtered by `noteId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

* `/tags`
  * `tagsContainer`
    *`tagsIndex
  

* `/notebooks`






