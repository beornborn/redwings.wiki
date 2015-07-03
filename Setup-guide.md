#### 1. Install Ruby

```
$ rvm install version
```

#### 2. Install PostqreSQL [more](http://www.postgresql.org/download/linux/ubuntu/)

Install Postgres:
```
$ sudo apt-get install postgresql-version
```

Install pgAdmin III:
```
$ sudo apt-get install pgadmin3
```

#### 3. Bundler install [more](http://bundler.io)
```
$ gem install bundler
```

#### 4. Configuration 
```
$ git clone https://github.com/kiev-ruby/redwings.git
``` 
```
$ bundle
```


#### 5. Setup your database [more](https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres)
```
copy database.yml from config/examples/database.yml to config/database.yml
```
Type this command in the terminal to switch into the Postgres user:
```
$ sudo su - postgres
```
To log into the prompt interface:
```
$ pgql 
```
To create a role (user) for the application (type your Linux OS user name instead of linuxusername):
```
$ create role linuxusername with createdb login password 'redwingpassword'; 
```
To check that the new role has been created:
```
$ \du 
```
To quit prompt:
```
$ \q 
```
Next, fill in your credentials into database.yml like this:
```
    development:
      adapter: postgresql
      encoding: unicode
      database: redwings_development
      pool: 5
      username: linuxusername
      password: redwingpassword

    test:
      adapter: postgresql
      encoding: unicode
      database: redwings_test
      pool: 5
      username: linuxusername
      password: redwingpassword
```
Then run:
```
$ rake db:create
```

#### 6. Run
```
$ rails s 
```

#### 7. Work with git flow [more](http://danielkummer.github.io/git-flow-cheatsheet/)
```
$ git init flow
```

#### 8. Work with Heroku. [more](https://devcenter.heroku.com/articles/getting-started-with-rails4#dyno-sleeping-and-scaling)

* Set up ([more](https://devcenter.heroku.com/articles/getting-started-with-ruby#set-up)):
```
$ heroku login
```

* Migrate your database:
```
$ heroku run rake db:migrate
```

* Visit your application:
```
$ heroku open
```

* Deploy your code:
```
$ git push heroku master
```

* Run console:
```
$ heroku run console
```


* View the logs:
```
$  heroku logs
```

* [Heroku multiple environments](https://devcenter.heroku.com/articles/multiple-environments)