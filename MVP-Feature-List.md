# MVP List
Yelp Jr. is a clone of Yelp that allows users to search for businesses anywhere as well as leave reviews and ratings for other users to decide which businesses to try.

## Account System
* Users can sign up, log in, and log out.
* Users can't use certain features without logging in (adding review, adding rating).

## Hosting on Heroku

## Businesses
* Anyone can view the list of businesses present on the website
* Anyone can view the information for a specific business
* Logged in users can add rate and review businesses.
* Businesses are fetched from Yelp using the Yelp Fusion API
 * The homepage fetches from Yelp if there is search data in the Local Storage
 * The /businesses page renders a list of businesses fetched from Yelp based on the search input

## Ratings
* Logged in users can rate businesses out of 5 stars.
  *Stretch
    * Users can change their rating at any time.
    * Ratings can exist without reviews, but not the other way around.
    * Ratings will be displayed on the /businesses/:id page

## Reviews
* Logged in users have the option of writing a review.
    * Logged in users can add a review to any business.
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