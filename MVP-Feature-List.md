# MVP List
GoodMovies is a clone of GoodReads that allows users to track movies they've watched or plan to watch as well as leave reviews for other users to decide what to put on their own lists.

## Account System
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (creating movie lists, writing reviews).
* Logged in users are directed to a page showing their movie lists.
* Logged out users are directed to a page showing recently released movies.
* Users can choose their favorite genres to easily browse movies that are relevant to them.

## Hosting on Heroku

## Movies
* Anyone can view the list of movies present on the website
    * Can be sorted by genre/rating/cast/etc.
* Anyone can view the information for a specific movie including a list of user reviews.
* Logged in users can add movies to their movie lists.
* Logged in users can write, edit, and remove reviews for a movie.
* Stretch Goals for Movies
    * Ability for users to see "recommended" movies based on their favorite genres.

## Movie Lists
* Logged in users have 2 main movie lists that can not be deleted.
    * Watched, To Watch
* Logged in users can create custom movie lists that can be deleted.
* Logged in users can change the name of any of their custom movie lists.
* Logged in users can add or remove movies from any list.
    * A movie can be added to multiple lists.
* Logged in users can view all movies in a list.
* Stretch Goals for Movie Lists
    * Ability to sort lists by genre/rating/cast/etc.
    * Ability to make a list public or private.
    * Ability for logged in users to 'follow' another person's movie list.
    * Logged out users can browse public lists.

## Ratings
* Logged in users can rate movies out of 5 stars.
    * Users can change their rating at any time.
* Ratings can exist without reviews, but not the other way around.

## Reviews
* Logged in users have the option of writing a review when they rate a movie.
    * Logged in users can add a review to past ratings they have made.
    * The date of creation is saved to allow for easier sorting.
* Logged in users can edit or delete their past reviews.
* Stretch Goals for Reviews
    * Ability for logged in users to like others' reviews.
    * Ability for logged in users to comment on others' reviews.

## Production README
* Brief explanation of what the app is and does.
* How to start development environment
* Technologies used
* Link to live site
* Link to Wiki docs
* Discussion of two features that show off the team's technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## Bonus Features
* Ability to create communities for multiple users to maintain and discuss the same movie list.
* Populating the website with movies from an API rather than developers creating their own seeder files.
* Ability for users to tag movies so that others can search for them by those tags.
    * Pre-defined tags as well as allowing users to create their own.