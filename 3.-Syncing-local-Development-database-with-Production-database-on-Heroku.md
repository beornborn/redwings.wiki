Syncing your local database with your production environment is a smart thing to do.

Here are few reasons why:

1. When tuning for speed, you're working with the same amount of data that production is dealing with. 
2. It reduces the differences between development and production environments, making bugs easier to reproduce.
3. It keeps your user accounts and authentication in sync.

In this app it can be accomplished with following Rake task:
```
$ rake db:sync