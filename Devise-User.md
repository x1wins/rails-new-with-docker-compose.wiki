* Device for User
```bash
docker-compose run --no-deps web rails g model user name:string:uniq
```

https://github.com/heartcombo/devise
```bash
docker-compose run --no-deps web rails generate devise:install
docker-compose run --no-deps web rails generate devise User
docker-compose run --no-deps web rails db:migrate
docker-compose run --no-deps web rails generate devise:views:bootstrap_templates
```
```ruby
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```