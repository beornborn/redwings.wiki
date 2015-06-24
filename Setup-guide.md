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

* copy and configure database.yml from config/examples/database.yml to config/database.yml

#### 5. Setup your database [more](https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres)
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

#### 8. Testing. [more](http://guides.rubyonrails.org/testing.html)

* Migration for test enviroment:
```
$ rake db:migrate RAILS_ENV=test
```
* Run tests:
```
$ rake test
```

#### 9. Work with Heroku. [more](https://devcenter.heroku.com/articles/getting-started-with-rails4#dyno-sleeping-and-scaling)

* Git cloning the app from repository:
```
$ heroku git:clone -a 'app_name'
```


* View the logs:
```
$  heroku logs
```

##### Staging enveroment
* Create staging app:
```
$ heroku create --remote staging
```
* Deploy your code:
```
$ git push staging master
```

##### Production enviroment
* Create production app:
```
$ heroku create --remote production
```
* Deploy your code:
```
$ git push production master
```
More info about multiple enviroments. https://devcenter.heroku.com/articles/multiple-environments