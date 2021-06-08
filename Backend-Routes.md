## HTML
* `GET / StaticPagesController#root`

## API Endpoints

## `users`
* `POST /api/users` - create account/sign up for application.
* `PATCH /api/users/:user_id` - edit account info for application.
notes: possible interaction between users in late bonus stages of production.

## `session`
* `POST /api/session` - login functionality.
* `DELETE /api/session` - logout functionality.

## `notes`
* `GET /api/notes` - show all notes created by a user.
* `GET /api/notes/:tag_id/` - show all notes that have a specific tag available to a user.
* `GET /api/notes/:id` - show a specific note. 
* `POST /api/notes` - create new note.
* `PATCH /api/notes/:id` - edit/update an existing note.
* `DELETE /api/notes/:id` - delete selected note.

## `notebooks`
* `GET /api/notebooks` - show all notebooks created by a user.
* `GET /api/notebooks/:id` - show specific notebook created by a user.
* `POST /api/notebooks` - create a new notebook.
* `PATCH /api/notebooks/:id` - edit an existing notebook.
* `DELETE /api/notebooks/:id` - delete selected notebook.
 

## `tags`
* `GET /api/tags` - show all tags available to a user.
* `GET /api/tags/:tag_id` - show all notes within a tag.
* `POST /api/tags` - create a new tag.
* `PATCH /api/tags/:id` - edit an existing tag.
* `DELETE /api/tags/:id` - delete selected tag.


