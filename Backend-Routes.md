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

# Extra
* MongoDB - NoSQL database in mLab to save user information 
* Express - Router to handle API calls to the database
* Git - version control software for team collaboration
* Heroku - deployment of application to the internet
* Google API - Obtaining an API key to access transporation guidance
* Amadeus API - Obtaining an API key to access flight pricing and data
* Flightradar24 API - Obtaining an API key to access live flight tracking
* Mashery API - Obtaining an API key to access flight pricing and data