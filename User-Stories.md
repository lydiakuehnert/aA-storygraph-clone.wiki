# User Stories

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
    * I can log out of my account and be redirected to a page displaying the landing page.
      * So that I can easily log out to keep my information secure.


## 1. Books

### Create Books

* As a logged in user, I want to be able to create new books.
  * When I'm on the `/books/new` page:
    * I can create and submit a new book.
      * So that I can share my book with the world.
    * Once I've created the book, I should be redirected to its book detail page.

### Viewing Books

* As a logged in _or_ logged out user, I want to be able to view the 20 most recently created books.
  * When I'm on the `/books` page:
    * I can view the 20 most recently created books.
      * So that I can review and look at other authors' books.

* As a logged in _or_ logged out user, I want to be able to view a specific book and its associated reviews.
  * When I'm on the `/books/:id` page:
    * I can view the details of the book, as well as the associated reviews.
      * So that I can read and interact with the books of other artists, and add my own reviews.

### Updating Books

* As a logged in user, I want to be able to edit my books by clicking an Edit button associated with the books.
  * When I'm on the `/books/user` page:
    * I can click "Edit" to make permanent changes to books I have created.
      * So that I can fix any errors I make in my books.

### Deleting Books

* As a logged in user, I want to be able to destroy my books by clicking a Delete button associated with the book.
  * When I'm on the `/books/user` page:
    * I can click "Delete" to permanently delete a book I have created.
      * So that when I realize I shouldn't have made my book public, I can easily remove it.
    * I want to be prompted to confirm deleting a book before it happens.


## 2. Reviews

### Create Reviews

* As a logged in user, I want to be able to create new reviews about a book.
  * When I'm on the `/books/:id` page:
    * I can write and submit a new review as long as I haven't submitted one already on that particular book.
    * As an authenticated user, when posting a review, if I forgot to enter text for the message, I want to see a friendly error.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view all reviews associated with a book.
  * When I'm on the `/books/:id` page:
    * I can view all reviews associated with a book.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review.
  * When I'm on the `/books/:id` page:
    * I can click "Edit" to make permanent changes to reviews I have created.
      * So that I can fix any errors I make in my review.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review.
  * When I'm on the `/books/:id` page:
    * I can click "Delete" to permanently delete a review I have created.
      * So that when I realize I shouldn't have written that review, I can easily remove it.
    * I want to be prompted to confirm deleting a review before it happens.


# Future Implementations

## 3. ReadAlready

### Creating ReadAlready

* As a logged in user, I want to be able to add an existing book to my list of books read.
  * When I'm on the `/books/:id` page and `/books` page:
    * I can use a button to add it to my list of read books.

### Viewing ReadAlready

* As a logged in, I want to be able to view my books I've already read. 
  * When I'm on the `/books/read` page:
    * I can view the books I've read.


## 4. Tags

### Creating Tags

* As a logged in user, I want to be able to add a tag to an existing book.
  * When I'm on the `/books/:id` page:
    * I can use an input bar to add a tag to a book.

### Viewing Tags

* As a logged in or logged out user, I want to be able view the tags on an existing book.
  * When I'm on the `/books/:id` page and `/books` page:
    * I can see the tags a book already has on it.


# Bonus Features

## 5. Search

### Searching Books

* Users should be able to search for products by the book name, tag, and author name  of a book in a search bar on the `/books` page.

## 6. AWS

### Images

* Users should be able to add images for books and profile pictures using AWS.




