## Local dev environment

```
# install gems
bundle install

# run db migrations (if any)
bundle exec rake db:migrate

# load default records
bundle exec rake load_data

# install yarn modules 
yarn install

# create config file for environment variables
cp config/local_env.example.yml config/local_env.yml

# create config file for the application
cp config/config.example.yml config/config.yml
cp config/application_config.example.yml.erb config/application_config.yml.erb

# set CAS_BASE_URL, CAS_VALIDATE_URL, KIOSKS_DRUPAL_USERNAME, KIOSKS_DRUPAL_PASSWORD, KIOSKS_DRUPAL_HOST, KIOSKS_ROOMRES_USERNAME, KIOSKS_ROOMRES_PASSWORD and KIOSKS_ROOMRES_HOST variables in config/config.yml
vim config/config.yml

# run yarn instance (new terminal/tab)
yarn run prod

# run server (new terminal/tab)
rails s


```

Setup Admin Users:

```
# 1. Login with ONID username
# 2. Start session via console (in a new tab or terminal):

RAILS_ENV=development bundle exec rails c
> u = User.find_by_username("onid_username")
> u.admin = true
> u.save

# 3. Exit with Ctrl+C
```

## Docker Development:

1. `git clone https://github.com/osulp/kiosks.git`
2. create config file for environment variables
```
cp config/local_env.example.yml config/local_env.yml
```

3. create config file for the application
```
cp config/config.example.yml config/config.yml
cp config/application_config.example.yml.erb config/application_config.yml.erb
```
3. `docker-compose build`
4. `docker-compose up`
5. Re-install yarn to fix issues related to sass if any
```
docker-compose run web bash
> yarn install
```
7. `bundle exec rake load_data`
8. Update hosts file `vim /etc/hosts` to point to an appropriate host for CAS
9. Become an admin user using the console:
```
docker-compose run web bash
> bundle exec rails c
> u = User.find_by_username("onidusername")
> u.admin = true
> u.save
```
