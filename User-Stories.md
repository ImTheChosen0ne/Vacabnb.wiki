# **User Stories**

### **Users**

`Sign Up`

    As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
        When I'm on the /signup page:
            I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
            I would like the website to log me in upon successful completion of the sign-up form.
                So that I can seamlessly access the site's functionality
        When I enter invalid data on the sign-up form:
            I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            So that I can try again without needing to refill forms I entered valid data into.

`Log in`

    As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
        When I'm on the /login page:
            I would like to be able to enter my email, username, or phone number and password on a clearly laid out form.
            I would like the website to log me in upon successful completion of the lob-up form.
                So that I can seamlessly access the site's functionality
        When I enter invalid data on the log-up form:
            I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
                So that I can try again without needing to refill forms I entered valid data into.

`Demo User`

    As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
        When I'm on either the /signup or /login pages:
            I can click on a Demo User button to log me in and allow me access as a normal user.
                So that I can test the site's features and functionality without needing to stop and enter credentials.

`Log Out`

    As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
        While on any page of the site:
            I can log out of my account and be redirected to a page displaying recent FauxTweets.
                So that I can easily log out to keep my information secure.

***

### **Spots**

`Create Spots`

    As a logged in user, I want to be able to post new spots.
        When I'm on the /spots/new page:
            I can write and submit a new video and caption.
                So that I can share my thoughts and memes with my friends.

`Viewing Spots`

    As a logged in or logged out user, I want to be able to view a selection of the most recent Spots.
        When I'm on the / page:
            I can view the most recently posted spots.
                So that I can read and interact with the spots.

    As a logged in or logged out user, I want to be able to view a specific spot and its associated reviews.
        When I'm on the /spots/:id page:
            I can view the content of the spots, as well as the associated reviews.

`Updating Spots`

    As a logged in user, I want to be able to edit my spots by clicking an Edit button associated with the spot in the users profile.
        When I'm on the, /spots/current, /spots/:id/edit pages:
            I can click "Edit" to make permanent changes to spots I have posted.
                So that I can fix any errors I make in my spot.

`Deleting Spots`

    As a logged in user, I want to be able to delete my spots by clicking a Delete button associated with the spot anywhere that spot appears.
        When I'm on the /spots/current pages:
            I can click "Delete" to permanently delete a spot I have posted.

***

### **Reviews**

`Create Reviews`

    As a logged in user, I want to be able to post new reviews.
        When I'm on the /spots/:id page:
            I can write and submit a new reviews.
                So that I can share my thoughts with my friends.

`Viewing Reviews`

    As a logged in or logged out user, I want to be able to view a selection of the most recent review.
        When I'm on the /spots page:
            I can view the most recently posted reviews.

    As a logged in or logged out user, I want to be able to view a specific reviews and its associated reviews.
        When I'm on the /spots page:
            I can view the content of the spot, as well as the associated reviews.

`Updating Reviews`

    As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review in the spot.
        When I'm on the, /spots/:id pages:
            I can click "Edit" to make permanent changes to reviews I have made.
                So that I can fix any errors I make in my reviews.

`Deleting Reviews`

    As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the spot anywhere that spot appears.
        When I'm on the /spots/:id page:
            I can click "Delete" to permanently delete a review I have posted.
                So that when I realize I shouldn't have publicly said something, I can easily remove it.

### **Bookings**

`Create Bookings`

    As a logged in user, I want to be able to book a spot.
        When I'm on the /spots/:id page:
            I can submit a new booking.

`Viewing bookings`

    As a logged in or logged out user, I want to be able to view a selection of the most recent bookings.
        When I'm on the /bookings/current page:
            I can view the most recently posted bookings.


    As a logged in or logged out user, I want to be able to view a specific reviews and its associated reviews.
        When I'm on the /bookings/current  page:
            I can view the content of the spots that the user booked.
.

`Updating Bookings`

    As a logged in user, I want to be able to edit my bookings by clicking an Edit button associated with the spot in the booking.
        When I'm on the, /spots/:id pages:
            I can click "Edit" to make permanent changes to bookings I have made.
                So that I can fix any errors I make in my booking.

`Deleting Bookings`

    As a logged in user, I want to be able to delete my booking by clicking a Delete button associated with the spot anywhere that spot appears.
        When I'm on the /bookings/current page:
            I can click "Delete" to permanently delete a bookings I have posted.
