The aim behind this document is to let you know how to set the database for this project up as well as some other important comments.

Steps
===

1. Make sure the new database is created in mongo
2. On the terminal, run `# mongo` to connect to mongo daemond
3. Now that you are connected to mongo, go ahead and run `> use admin`
4. Create a new user by running
```
db.createUser(
  {
    user: "[username_of_the_new_db]",
    pwd: "[password_for_the_new_db]",
    roles: [ { role: "[role_on_new_db]", db: "[name_of_your_new_db]" }, "[role_on_new_db]" ]
  }
)
```
More info about roles and privileges for users [MongoDb documentation about roles](https://docs.mongodb.com/manual/reference/built-in-roles/). For development purposes, I recommend `dbOwner`. It gives us permissions enough to admin the db and read & write privileges.

After all of this, you will have the new user with privileges enough for the development phase. Rmember that `DB_USER` and `DB_PASSWORD` should match the user and password for the user creation command previously exposed.

***


If you are using docker, you can connect to mongo container by
```
docker exec -it [name_of_your_mongo_container] bash
```
This will let you connect to bash on that mongo container.

Once inside the machine