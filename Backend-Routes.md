## API Endpoints

**`users`**
* GET /api/users - User Sign Up form
* POST /api/users - Signs up a new user (create user)

**`session`**
* POST /api/users - Log in/Sign In (create session)
* DELETE /api/users - Log out (delete session)

**`events`**
* GET /api/events - Returns all events for a particular user
* PATCH /api/events/:id - Allows a user to edit a note
* DELETE /api/events/:id - Removes a note (destroy)
* POST /api/events/:event_id/tags - Creates a new tag (create)