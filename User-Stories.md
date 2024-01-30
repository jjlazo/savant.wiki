# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modal to allow me to visit the site as a guest without signing up.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the poem of the day.
      * So that I can easily log out to keep my information secure

## Poems

### Creating Poems

* As a logged in user, I want to be able to post new Poems.
  * When I'm on the `/poems/new` page:
    * I can write and submit a new Poem.
      * So I can share poems that do not exist on the site already, and a recording of it being read if I so choose

### Reading Poems

* As a logged out user, I want to be able to view a splash page that has the poem of the day and a search bar wherein I can search for a poem by title or author.
  * When I'm on the `/` page:
    * I can read the poem of the day.
    * I can search for a poem by title or author name.

* As a logged in _or_ logged out user, I want to be able to view a specific Poem, its annotations and its associated comments.
  * When I'm on the `/poems/:id` page:
    * I can view the content of the Poem, as well as the annotations, and associated comments.

### Updating Poems

* As a logged in user, I want to be able to edit my Poems by clicking an Edit button associated with the Poem on the Poem's detail page.
  * When I'm on the `/poems/:id` page:
    * I can click "Edit" to make permanent changes to Poems I have posted.
      * So that I can fix any errors I make in the Poems.

### Deleting Poems

* As a logged in user, I want to be able to delete my Poems by clicking a Delete button associated with the Poem on the Poem's detail page.
  * When I'm on the `/poems/:id` page:
    * I can click "Delete" to permanently delete a Poem I have posted.
      * So that when I realize a poem is not in the public domain I can reverse my copyright infringement, or otherwise delete poems I no longer wish to share.

## Comments

### Creating Comments

* As a logged in user, I want to be able to post new Comments.
  * When I'm on the `/poems/:id/new-comment` modal:
    * I can write and submit a new Comment.
      * So that I can share my thoughts and ideas with the poetry community.

### Reading Comments

* As a logged in _or_ logged out user, I want to be able to view Comments on poems.
  * When I'm on the `/poems/:id` page:
    * I can view the associated Comments.
      * So that I can read and interact with the thoughts and ideas of the poetry community.

### Updating Comments

* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment anywhere that Comment appears.
  * When I'm on the `/poems/:id` page:
    * I can click "Edit" to make permanent changes to Comments I have posted.
      * So that I can fix any errors I make in my Comments.
    * The comment will indicate that it has been updated with an (Edited) indicator next to the Edit button.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment anywhere that Comment appears.
  * When I'm on the `/poems/:id` page:
    * I can click "Delete" to permanently delete a Comment I have posted.
      * So that when I realize I no longer wish to have my innermost thoughts about a poem published, I can easily remove it.

## Bookmarks

### Create Bookmark

* As a logged in user, I want to be able to Bookmark a Poem by clicking a Bookmark button associated with the Poem I am viewing.
  * When I'm on the `/poems/:id` page:
    * I can choose to bookmark a specific poem.
      * So that I can save poems I want to be able to find easily later.

### Delete Bookmark

* As a logged in user, I want to be able to delete my Bookmark by clicking an Unbookmark button associated with the Poem I am viewing.
  * When I'm on the `/poems/:id` page:
    * I can click "Unbookmark" to permanently unbookmark from any poems I have bookmarked.
      * So that when I realize I no longer need the poem bookmarked, I can easily remove it from my bookmarks.

## Annotations

### Create Annotation
* As a logged in user, I want to be able to create a new Annotation.
    * When I'm on the `/poems/:id/new-annotation` modal:
        * I can annotate a line in a Poem to share what I believe the intention of the line is, and/or to provide historical context.

### Reading Annotations
* As a logged in _or_ logged out user, I want to be able to view any annotations on the Poem that I am viewing.

### Updating Annotations
* As a logged in user that is the author of an annotation I can:
    * Change the content of the annotation.
        * For when I realize the content of my annotation contains errors and need to correct them.

### Deleting Annotations
* As a logged in user that is the author of an annotation I can:
    * Remove the annotation from the Poem
        * For when I realize the content of my annotation is completely incorrect and wish to remove it.

## Votes

### Create Upvote

* As a logged in user, I want to be able to Upvote an Annotation on Poem by clicking an upvote arrow associated with the annotation I am viewing.
  * When I'm on the `/poems/:id` page:
    * I can choose to upvote a specific annotation on that poem.
      * So that I can show others on the site that the annotation is positively peer-reviewed.

### Create Downvote

* As a logged in user, I want to be able to Downvote an Annotation on Poem by clicking a downvote arrow associated with the annotation I am viewing.
  * When I'm on the `/poems/:id` page:
    * I can choose to downvote a specific annotation on that poem.
      * So that I can show others on the site that the annotation is negatively peer-reviewed.

## Search

### Searching by Title

* As a logged in _or_ logged out user, I want to be able to search for a Poem by it's title.
    * When I am on any page:
        * I can type the title of the poem I am searching for into a search bar and see a list of poems that have similar titles.

### Searching by Author

* As a logged in _or_ logged out user, I want to be able to search for a Poem by it's author.
    * When I am on any page:
        * I can type the author of the poem I am searching for into a search bar and see a list of poems that have authors with that name or similar.
