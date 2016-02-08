    $ git fetch https://github.com/paulomcnally/aquiles.git base-auth:base-auth
    $ git merge base-auth

# Environment vars to heroku

    $ heroku config:set DEVISE_SECRET_KEY=$(rake secret)
    $ heroku config:set SECRET_KEY_BASE=$(rake secret)
    $ heroku config:set SECRET_TOKEN=$(rake secret)