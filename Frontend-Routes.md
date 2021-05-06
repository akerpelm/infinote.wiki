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

### `notes`
*`/` redirects to `/notes`
* `/notes`
  * `notesContainer`
    * `notesIndex`
  * `updateNotesFormContainer` - rendered along with `notesContainer` to provide the ability to edit in place. 
    * `updateNotesForm`
* `/notes/:noteId`
  * `notesContainer
    * `notesIndex`
    *   `notesIndexItem` - filtered by `noteId`
* `/notes/:tagId`
  * `notesIndexContainer`
    * `notesIndex` - filtered by `tagId`

###`notebooks`
* `/notebooks`
  * `notebooksContainer`
    * `notebooksIndex`
* `/notebooks/:notebookId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebookIndexItem` - filtered by `notebookId`
    * `notesContainer`
      * `notesIndex`
        * `notesIndexItem` - filtered by `notebookId
    * `updateNotesFormContainer`
      * `updateNotesForm`
* `/notebooks/:notebookId/:noteId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebooksIndexItem
  * `notesContainer`
    * `notesIndex`
      * `notesIndexItem` - filtered by `noteId`
  * `updateNotesFormContainer`
    * `updateNotesForm`
* `/notebooks/:notebookId/:tagId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebooksIndexItem
  * `notesContainer`
    * `notesIndex` - filtered by `tagId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

###`tags`
* `/tags`
  * `tagsContainer`
    *`tagsIndex
  

* `/notebooks`






