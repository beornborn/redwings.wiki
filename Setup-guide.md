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
Copy database.yml from config/examples/database.yml to config/database.yml
```
Next, fill in your credentials into database.yml like this (type your Linux OS user name instead of **linuxusername** and change the **password**):
```
    development:
      adapter: postgresql
      encoding: unicode
      database: redwings_development
      pool: 5
      username: linuxusername
      password: change_me_now

    test:
      adapter: postgresql
      encoding: unicode
      database: redwings_test
      pool: 5
      username: linuxusername
      password: change_me_now
```
Then run:
```
$ rake db:create db:sync
```


#### 6. Run
```
$ rails s 
```

#### 7. Work with git flow [more](http://danielkummer.github.io/git-flow-cheatsheet/)
```
$ git init flow -fd
```

#### 8. Work with Heroku. [more](https://devcenter.heroku.com/articles/getting-started-with-rails4#dyno-sleeping-and-scaling)

* Set up ([more](https://devcenter.heroku.com/articles/getting-started-with-ruby#set-up)):
```
$ heroku login
```

* Add remote heroku:
```
$ git remote add heroku git@heroku.com:redwings.git
```

* If heroku is set up correctly you should be able to, for example, migrate your database:
```
$ heroku run rake db:migrate
```

* Visit your application:
```
$ heroku open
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


#### 9. Work with sidekiq on local machine

* Install sidekiq gem:
```
$ gem install sidekiq
```
* Install and run redis ([more](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis)) :
```
$ wget http://download.redis.io/redis-stable.tar.gz
$ tar xvzf redis-stable.tar.gz
$ cd redis-stable
$ make
$ sudo make install
$ cd utils
$ sudo ./install_server.sh
```

* Run sidekiq:
```
$ bundle exec sidekiq
```