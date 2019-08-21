PostgreSQL Shell - _A GUIDE BY PETER, YOUR SALVATION_

To start a server - easy on a Mac

# $ brew services start postgres

`$ \l`

`# view databases`  big picture

`$ \c database_name ` to get into them

`$ \dt` shows data tables within database

`$ \d` describes a table to you, shows data inside, in column row format

`case` isn't read by postgreSQL so camel case doesnt work very well

`$ select * from locations` shows all data within your table

`$ select * from locations where search_query='boston';` this lets you see if anyone has looked for boston before

`create table test(` This creates a table called test

`database(# id SERIAL PRIMARY KEY, ` gives the id to your table

`database(# name text, NICKNAME VARCHAR(255)  ` gives a name key with value text, gives a nickname key with the value VARCHAR, the value is max 255 characters, which is one less than the max amount of possible characters computed with an 8bit architecture. 

`database(# )` closes the new table








