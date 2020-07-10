The original plan was to have a full day of pairing with our usual morning, lunch and end of day check ins, Al and I would start tackling the photo feature, with Bene and Ant finishing off the comments feature, this is what we had left to do with each:

Comments to do:

* Edit a comment (within 10 mins of creation)
* Delete a comment
* Have the user’s name displayed above their comments

Photos:
* Use active record to upload/store photos
* Create an album to store these photos 
* Allow a user to own these albums
* Allow a user to pick a profile picture
* CRUD:
* Allow user to display the albums
* Display the albums
* Allow a user to edit their albums
* Allow a user to delete these albums or an individual photo

However we discovered that in order to use active record we would have to upgrade our version of rails from 5.1 to 5.2. Our options where to user paper clip and/or carrierwave with our current version or upgrade to use active record, both options where going to take both time and research, but we decided to update our version of rails, as the carrierwave and paperclip where becoming depreciated and we would like to work with gems that may have more real world application beyond the course. This ended up taking up the whole teams morning as we mobbed to figure it out. The actual update did not take too long, however it broke almost all of our capybara feature tests in the process, and as we later discovered, required us to change our production configurations in order to deploy safely to Heroku. A huge under taking for half way through our project, but untimely a great thing to learn as I’m sure updating project versions is something we will be doing in the future. 

Our coach Tatsiana joined us for a check up in the afternoon where we extended the deadline to finish the photos feature by one day, we felt after spending so much time updating our rails we needed more time to do this cool feature justice.

In the afternoon Bene and Ant finished off all the outstanding work on the comments feature with tests to match, they added the functionality to edit or delete their own comments and have the users name displayed above their comments, it was really great at the end of the day to see it all come together in our retro. Al and I decided to start the album feature by adding the ability to upload a single or multiple images into an album, as this we so new to both of us the progress was slow, but very rewarding. By the end of the day we had implemented an albums page, which displayed a users chosen images, resized as thumbnails to fit uniformly on the page, and added a form to our profile page for users to upload their own photos to their profile.

We ended the sprint feeling like made great progress in development, had a much better understanding of rails architecture, with a clear plan on how to move forward the next day. Although we did have a few setbacks which led us to not complete the photo’s feature by the end of this sprint like originally planned, it didn’t make us feel unmotivated, we honestly assessed the goal and the situation and realised that we had still made very good progress and felt confident going into the next day.
