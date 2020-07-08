First thing in the morning we all met together for defining the day's goals and randomly deciding our pair partners.

Straight after that Anthony and I started our day working on defining a couple of feature tests regarding the users possibility to edit and delete their posts. We thought it was going to take longer than it actually did because we thought we had to find a way to empty our db before every test (something we needed to manually do with Sinatra). (Un)surprisingly we noticed that rails has a built in function that does exactly that while running on testing environment!

After working on the posts related branch we moved to the users one and we started refactoring its entire routing structure. Now the the website looks like the way we pictured it in our initial mockup: landing page with login form + signup link, signup link that's redirecting to users/new route with the related form etc. After login, the user gets redirected to the posts route.
We then started refactoring our tests adding several feature tests related to user login and sign up.

While we were doing that **I "broke" my db** xD
We were trying to make some changes and I had the brilliant idea to change our 'create table user' method in the DB migration folder and, not happy enough, I tried to manually delete my users table locally in order to recreate it. Yeah, I thought that DB:migrate would have helped but it didn't. I spent around 1 hour trying to understand how to bring back the db as it was before. FYI: 'db:drop db:create db:migrate' is the magic command! :)

We kept on working on tests till 4:45 when we all decided to gather back for trying to merge posts and users branches to the master one but then.....TRAVIS, our worst enemy!! It kept on returning the same error for ages but we managed to solve it and to merge the users branch eventually.

Tomorrow morning we'll tackle the posts branch merge. Fingers crossed!

Keep you posted ;) 