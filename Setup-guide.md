# Setup guide

#### 1. Install Ruby

* terminal: rvm install version

#### 2. Install PostqreSQL [more](http://www.postgresql.org/download/linux/ubuntu/)

Install Postgres:

* terminal: sudo apt-get install postgresql-version

Install pgAdmin III:

* terminal: sudo apt-get install pgadmin3

#### 3. Bundler install [more](http://bundler.io)

* terminal: gem install bundler 

#### 4. Configuration

* terminal: git clone https://github.com/kiev-ruby/redwings.git 
 
* terminal: bundle install

* copy and configure database.yml from config/examples/database.yml to config/database.yml

#### 5. Setup your database [more](https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres)

* terminal: rake db:create

#### 6. Run

* terminal: rails s 

#### 7. Work with git flow [more](http://danielkummer.github.io/git-flow-cheatsheet/)

* git init flow