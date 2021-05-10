## Frontend Structural Hierarchy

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

## The left sided `Nav Bar` will be present for all logged in functionality.

### `notes`
*`/` redirects to `/notes`
* `/notes`
  * `notesContainer`
    * `notesIndex`
      * `notesIndexItem` - filtered by `noteId`

  * `updateNotesFormContainer` - rendered along with `notesContainer` to provide the ability to edit in place. 
    * `updateNotesForm`

note: to view all notes and have ability to edit notes.
***
* `/notes/:noteId`
  * `notesContainer
    * `notesIndex`
    *   `notesIndexItem` - filtered by `noteId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

note: to view singular note and have ability to edit note.
***
* `/notes/:tagId`
  * `notesIndexContainer`
    * `notesIndex` - filtered by `tagId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

note: to view singular note and have ability to edit note.
***
### `notebooks`
* `/notebooks`
  * `notebooksContainer`
    * `notebooksIndex`

note: to view all notebooks
***
* `/notebooks/:notebookId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebookIndexItem` - filtered by `notebookId`
    * `notesContainer`
      * `notesIndex`
        * `notesIndexItem` - filtered by `notebookId`
    * `updateNotesFormContainer`
      * `updateNotesForm`

note: to view a notebook by id, including each individual note, and the ability to edit in place.
***
* `/notebooks/:notebookId/:noteId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebooksIndexItem
  * `notesContainer`
    * `notesIndex`
      * `notesIndexItem` - filtered by `noteId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

note: to view a note through the notebook id, with the ability to edit.
***
* `/notebooks/:notebookId/:tagId`
  * `notebooksContainer`
    * `notebooksIndex`
      * `notebooksIndexItem
  * `notesContainer`
    * `notesIndex` - filtered by `tagId`
  * `updateNotesFormContainer`
    * `updateNotesForm`

note: to view all notes in a notebook based on a tag.
***
### `tags`
* `/tags`
  * `tagsContainer`
    *`tagsIndex`

note: to view all tags.

