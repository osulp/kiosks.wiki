Dev environment

```
# install gems
bundle install

# run db migrations (if any)
bundle exec rake db:migrate

# install yarn modules 
yarn install

cp config/local_env.example.yml config/local_env.yml

cp config/config.example.yml config/config.yml

# set CAS_BASE_URL and CAS_VALIDATE_URL variables in config/config.yml
vim config/config.yml

# run yarn instance (new terminal/tab)
yarn run prod

# run server (new terminal/tab)
rails s


```

Setup Admin Users:

