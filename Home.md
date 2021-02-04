Welcome to the rails-api wiki!

Here is what we need to do to add new models. In this case, I'm adding a new model called `Industry` with an attribute named `name`:

1. We start by writing in the console `rails g model Industry name:string`. This will create us the `industry.rb` with its rspec file and a migration with the following:

```ruby
class Industry < ApplicationRecord
end
```

```ruby
class CreateIndustries < ActiveRecord::Migration[6.0]
  def change
    create_table :industries do |t|
      t.string :name

      t.timestamps
    end
  end
end
```

2. Now we need to create the controller and route for this model. Start by adding this to `/controllers/api/v1/industries_controller.rb`

```ruby
class Api::V1::IndustriesController < ApplicationController
  load_and_authorize_resource
end
```

And then add the corresponding routes to `routes.rb` with

```ruby
jsonapi_resources :industries
```

3. Finally add the jsonapi resource to `/resources/api/v1/industry_resource.rb`

```ruby
class Api::V1::IndustryResource < Api::V1::BaseResource
  attributes :name
end
```


