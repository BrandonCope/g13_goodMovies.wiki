** Movies page **
   - A logged-in user may change the status of a movie to watched or unwatched without causing a refresh or redirect.
     POST /movies/:id/watched
     DELETE /movies/:id/watched

** Ratings **
   - A logged-in user can add, edit and remove a rating without causing a refresh or redirect.
     POST /ratings/:id
     PATCH /ratings/:id
     DELETE /ratings/:id

** Adding/edit/delete shelf **
   - A logged-in user may add, edit and delete a shelf without causing a refresh or redirect.
     POST /shelf/:id
     PATCH /shelf/:id
     DELETE /shelf/:id

** Watched/unwatched movies **
   - A logged-in user may change the status of a movie to watched or unwatched without causing a refresh or redirect.
     POST /movies/:id/watched
     DELETE /movies/:id/watched

** Create/edit/delete Reviews **
   - A logged-in user may create, edit and remove a review without causing a refresh or redirect.
     POST /reviews/:id
     PATCH /reviews/:id
     DELETE /reviews/:id

   