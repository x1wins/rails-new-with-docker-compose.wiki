### Scaffolding 
```bash
docker-compose run --no-deps web rails g scaffold category title:string published:boolean user:references 
docker-compose run --no-deps web rails g scaffold post title:string body:text published:boolean user:references category:references
docker-compose run --no-deps web rails g scaffold comment body:string post:references published:boolean user:references
```

```ruby
add_column :category, :disabled, :published, default: true
add_column :post, :disabled, :published, default: true
add_column :comment, :disabled, :published, default: true
```

```bash
docker-compose run --no-deps web rails db:migrate
```

> https://gist.github.com/cdesch/2f8de645cad1d83aa251c0a20b0f7097

### Scaffold with bootstrap

```bash
docker-compose run --no-deps web rails g erb:scaffold category title:string published:boolean user:references 
```

> https://dev.to/kbed/build-great-views-fast-custom-view-scaffolding-on-rails-with-bootstrap-4-4m73


### Ownership
> https://github.com/x1wins/rails-new-with-docker-compose/wiki/Devise-User#ownership