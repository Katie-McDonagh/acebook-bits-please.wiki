Bene and I kicked off the morning with the aim of creating a session for a user when the log in and then destroys that session when they log out. After the issues with Clearance yesterday the idea of building it ourselves meant that we had more control over it and what it can do. This took longer than we hoped as we came into some issues trying to pass the user id as a param for the route when logging in. We managed to solve the issue and got all functionality working again by the time we grouped up again.

Rails automatically created tests for us that used ‘Email’ as the user email and “” as the password. As we had created our own checks for the length and complexity of passwords as well as a correct email format, all of those tests were failing. We also need to have a query that truncates our test database prior to running Rspec as we also cannot have duplicate email addresses.

We briefly looked at deploying our app to Heroku in the afternoon but didn’t quite tackle it so that will be one pair’s challenge in the morning, while the other finish a couple of tasks outstanding on the posts and user functionality. These are just redirection rather than any code changes.

At the start of our sprint we tasked ourselves with being able to:

* Sign up
* Log in
* Log out
* CRUD a post

We have successfully added all of this functionality in so very pleased with our progress so far. Some next steps will be for the user ID to be associated with each post so that a user can only edit or delete those that they created. From that point we will be looking at some new user stories to work on. Bring it on.