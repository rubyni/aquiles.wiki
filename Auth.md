# Get code

    $ git clone https://github.com/rubyni/aquiles.git
    $ git fetch https://github.com/rubyni/aquiles.git base-auth:base-auth
    $ git merge base-auth

# Dependencies

    $ gem install rails
    $ gem install bundler
    $ bundle install

# Environment vars to heroku

    $ heroku config:set DEVISE_SECRET_KEY=$(rake secret)
    $ heroku config:set SECRET_KEY_BASE=$(rake secret)
    $ heroku config:set SECRET_TOKEN=$(rake secret)