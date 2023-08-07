## Users
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the home page.
      * So that I can easily log out to keep my information secure.

## Movies
### Create Movies
* As a registered user, I want to be able to add new movies to the platform.
  * When I'm on the `/add-movie` page, I should have an option to create and submit a new movie.
    * So that I can contribute to the movie collection and ratings.

### Viewing Movies
* As a user, I want to be able to see a list of all available movies on the platform.
  * When I'm on the home page, I should see a list of movies.
    * So that I can explore and discover a variety of movies.

Viewing Movie Details
* As a user, I want to be able to click on a movie to see its details, including title, release year, genre, director, and description.
  * When I'm on `/movies/:id` page, I should be directed to a page displaying all the movie details.
    * So that I can gather more information about the movie before deciding to watch it.

Updating Movie Details
* As a registered user and movie creator, I want to be able to edit the details of a movie I have added.
  * When I'm on `/movies/:id` page, I should see an Edit button that allows me to modify the movie's information.
    * So that I can keep the movie details accurate and up-to-date and fix any errors in my Movies

Deleting Movies
* As a registered user and movie creator, I want to be able to delete a movie I have added from the platform.
  * When I'm on the `/movies/:id` page, I should see an Delete button that allows me to remove the movie.
    * So that I can easily remove movies that were posted in error.

## Reviews / Ratings
### Creating Reviews and Ratings
* As a user, I want to be able to write reviews and give ratings for movies I've watched.
  * When I'm on the `movies/:id` page:
    * I can create and submit new reviews / ratings
    * So I can share my opinions with other moviegoers.

### Viewing Reviews and Ratings
* As a user, I want to see the reviews and ratings for a particular movie when I view its details.
  * When I'm on the `/movies/:id` page, I should be able to read the reviews and view the ratings submitted by other users.
    * So that I can gather different perspectives on the movie.

### Updating My Reviews and Ratings
* As a registered user, I want to be able to edit my own reviews and ratings for movies I've watched.
  * When I'm viewing my own review on a movie's details (`/movies/:id`) page, I should see an Edit button that allows me to make changes.
    * So I can fix any errors in my reviews or update it if I change my mind down the line. 

### Deleting My Reviews and Ratings
* As a registered user, I want to be able to delete my own reviews and ratings for movies I've watched.
  * When I'm on the `movies/:id` page, I can click 'Delete' to permanently delete a review / rating. 
    * So if I don't want to have reviewed / rated the movie, I can easily remove it.