# Users

## Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
	- When I'm on the `/signup` page:
		- I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
		- I would like the website to log me in upon successful completion of the sign-up form.
			- So that I can seamlessly access the site's functionality

	- When I enter invalid data on the sign-up form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
			- So that I can try again without needing to refill forms I entered valid data into.

## Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	- When I'm on the `/login` page:
		- I would like to be able to enter my email and password on a clearly laid out form.
		- I would like the website to log me in upon successful completion of the lob-up form.
			- So that I can seamlessly access the site's functionality
	- When I enter invalid data on the log-up form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
			- So that I can try again without needing to refill forms I entered valid data into.

## Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login pages` to allow me to visit the site as a guest without signing up or logging in.
	- When I'm on either the `/signup` or `/login` pages:
		- I can click on a Demo User button to log me in and allow me access as a normal user.
			- So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	- While on any page of the site:
		- I can log out of my account and be redirected to a page displaying recent Pins.
			- So that I can easily log out to keep my information secure.

# Pins

## Create Pins
- As a logged in user, I want to be able to create a new pin so that I can save images with descriptions and links.
    -  When I'm on the `/new-pin` page:
        - I can add an image, title, description, link, and tags
            - So that I can share an image that might inspire others

## Viewing Pins
- As a logged in or logged out user, I want to be able to view a selection of images related to pins that I have on my boards.

    - When I'm on the `/pins` page:
        - I can view a page full of pins
            - So that I can favorite pins or add them to one of my inspiration boards
- As a logged in or logged out user, I want to be able to view a specific Pin an it's associated comments and amount of likes.
    - When I'm on the `/pins/:pin_id`:
        - I can view the content of the Pin, as well as the associated comments and likes.
            - So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

## Updating Pins
- As a logged in user, I want to be able to edit my Pins by clicking an Edit button associated with the Pin anywhere that Pin appears.
    - When I'm on the `/pins` or `/pins/:pin_id` pages:
        - I can click "Edit" to make permanent changes to Pins I have posted.
            - So that I can fix any errors in the title, description, or tags section I make in my Pins.

## Deleting Pins
- As a logged in user, I want to be able to delete my Pin by clicking a Delete button associated with the Pin anywhere that Pin appears.
    - When I'm on the  `/pins` or `/pins/:pin_id` pages:
        - I can click "Delete" to permanently delete a Pin I have posted.
            - So that when I realize I accidentally added the wrong image, I can easily delete the pin

# Boards

## Create Boards
- As a logged in user, I want to be able to create new Boards.
    - When I’m on the /new-board page:
        - I can name and create a new Board
        - I can choose to make Boards private or public
        - I can add/remove Pins to my Boards
            - So that I can sort the Pins I’m inspired by into categories.

## Viewing Boards
- As a logged in or logged out user, I want to be able to view a selection of Boards.
    - When I’m on a user’s /profile page:
        - I can view all the boards created by that user
            - So that I can explore the collections of specific users As a logged-in or logged-out user, I want to be able to view a specific Board and its associated pins, comments, and likes.
    - When I’m on a /board/:board_id page:
        - I can view the content of the Board, as well as the associated pins, comments, and likes.
            - So that I can interact with the collections of others, and add my own comments and likes to the pins.

## Updating Boards
- As a logged-in user, I want to be able to edit my Boards by clicking an Edit button associated with the board anywhere that board appears.
    - When I’m on the /profile or /board/:board_id page:
        - I can click "Edit" to make permanent changes to Boards I have created.
        - I can add new pins to my Board.
        - I can remove existing pins from my Board.
            - So that I can update and reorganize my collections as needed.

## Deleting Boards
- As a logged-in user, I want to be able to delete my Boards by clicking a Delete button associated with the Board.
    - When I’m on the /board/:board_id page:
        - I can click "Delete" to permanently delete a Board I have created.
            - So that I can remove collections that I no longer want to share publicly.

# Comments

## Create Comments
- As a logged in user, I want to be able to post new comments under a pin .
    - When I’m on the `/pins/:pin_id` page:
        - I can write and submit a new comment.
            - So that I can share my thoughts on the pin with everyone.

## Viewing Comments
- As a logged in or logged out user, I want to be able to view the comments on a pin.
    - When I’m on the `/pins/:pin_id` page:
        - I can view the comments posted in each pins comment section.
            - So that I can read and interact with the comments of others.


- As a logged in or logged out user, I want to be able to view the replies under a specific comment
    - When I’m on the `/pins/:pin_id` page:
        - I can view the replies under each specific comment posted in a pin.
            - So that I can read and interact with the comments of others and add my own thoughts as a reply to others.

## Updating Comments
- As a logged in user, I want to be able to edit my comments by clicking on the edit button associated with my specific comment.
    - When I’m on the `/pins/:pin_id` page:
        - I can click “Edit” to make permanent changes to the comment I posted.
            - So that I can fix any errors I make in my comment.

## Deleting Comments
- As a logged in user, I want to be able to delete my comments by clicking the delete button associated with my comment
    - When I’m on the `/pins/:pin_id` page:
        - I can click “Delete” to permanently delete the comment I posted.
            - So that I can remove a comment I no longer want to be public

# Favorites

## View Favorites
- As a logged in user, I want to be able to view all my liked pins.
    - When I’m on the `/:user_id/your-(website name)-likes` page:
        - I can view all the pins I liked.
            - So that I can have all my liked pins in one page to browse through.

## Create Favorite
- As a logged in user, I want to be able to favorite pins.
    - When I am on the `pins/:pin_id` page:
        - I can click  ‘Like’ to favorite a pin.
            - So that I can show people what I like.

## Delete Favorite
- As a logged in user, I want to be able to unfavorite pins.
    - When I am on the `pins/:pin_id` page:
        - I can unclick  ‘Like’ to unfavorite a pin
            - So that I can remove my like when I am no longer interested in the pin



