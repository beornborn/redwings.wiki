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

#### 9. Heroku configuration. [more](https://devcenter.heroku.com/articles/getting-started-with-rails4#dyno-sleeping-and-scaling)

* Git cloning the app repository:
```
$ heroku git:clone -a 'app_name'
```

* Add ruby version in Gemfile:
```
ruby 'version'
```

* Add gems for production in Gemfile:
```
group :production do
  gem 'rails_12factor', 'version'
  gem 'puma', 'version'
end
```
* Create Procfile in root of application:
```
# Procfile
web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}
```

* Create a configuration file for Puma:
```
# config/puma.rb
workers Integer(ENV['WEB_CONCURRENCY'] || 2)
threads_count = Integer(ENV['MAX_THREADS'] || 5)
threads threads_count, threads_count

preload_app!

rackup      DefaultRackup
port        ENV['PORT']     || 3000
environment ENV['RACK_ENV'] || 'development'

on_worker_boot do
  # Worker specific setup for Rails 4.1+
  # See: https://devcenter.heroku.com/articles/deploying-rails-applications-with-the-puma-web-server#on-worker-boot
  ActiveRecord::Base.establish_connection
end
```

* Database configuration:
```
# config/database.yml
default: &default
  adapter: postgresql
  encoding: unicode
  pool: 5
```

* Migrate your database:
```
$ heroku run rake db:migrate
```

* Deploy your code:
```
$ git push heroku master
```