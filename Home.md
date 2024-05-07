# Backend API AirBnB clone- landBnB post project notes-
Overall, the project was a success. The biggest challenge was the bookings routes.
## What was learned
* Best practice is to establish the SQL database migrations without associations and add the associations once the DB is working without them.
* Best practice is to remember to test locally very thoroughly before committing and deploying to production.
* Through the project I became more proficient with errors and error handling but there is much more to learn.
* Importance of and challenges with DRYing up code and making it more modular/reusable.
## Challenges
* Migrating database from Sqlite3 to Postgres. Postgres is much more sensitive IE case-sensitivity.
* Struggled, at first, to debug Postgres problems but learned to use the logs on Render for better identification of causes of deployment failure. Also learned to use Postgres CLI better to understand what is going on under the hood.
* Bookings were a challenge to get the correct error codes, behavior and date settings. I will continue to work on this item to get a better understanding.
## General thoughts
The backend project was a very good experience. I gained strength in writing routes, began to understand DRY principle and making modular, re-useable code. I feel much more confident navigating Postgres from the CLI and with writing error handling, middleware and manipulating object properties. 
