# MadCart Contributor's Guide

## The CRM/Store Class

The CRM/store class can be placed in the MadCart::Store module.
Integration hinges around the MadCart::Store::Base mixin. It provides a simple DSL for integrating stores.

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base

      [...]
    end
  end
end
```

The mixin adds four class methods: **create_connection_with**, **fetch**, **format**, and **after_initialize**.

## create_connection_with

This tells MadCart how to create the connection object that will interface with your CRM or store. This can be an HTTP object (MadCart's existing stores use [Faraday](https://github.com/lostisland/faraday) for HTTP connections), a store-specific gem, or any object that provides an interface to the external API.

create_connection_with allows the optional specification of required initializer arguments, which will be passed as a hash. These arguments can come from the MadCart.configure #add_store config, or the store initializer (or a combination of both). An ArgumentError will be raised if any of them are missing.

create_connection_with accepts a method reference:

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base

      create_connection_with :connection_method, requires: [:username, :password]

      def connection_method(args)
        # return the connection object here.
        # args[:username] and args[:password] are available
      end
    end
  end
end
```

...or a Proc:

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base

      create_connection_with Proc.new { 
                                        # return the connection object here. 
                                        # args[:api_key] is available.
                                       },
                                       requires: [:api_key]

    end
  end
end
```

The connection object will be available as #connection on the store instance.

## fetch

fetch sets up a named resource on the store object. It can be called as many times as you'd like.

It also accepts a method reference or a Proc.

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base
      fetch :products, :with => :fetch_method

      def fetch_method
        connection.get('/products') 
      end

    end
  end
end
```

## format (optional)

format specifies how to format the retrieved data for MadCart::Model initialization. It allows you to separate the MadCart-specific formatting from the CRM/store integration defined by **fetch**.
**format** acts like the map method in Ruby. Just like map, it takes one argument - a single instance of the list returned by the fetch method - and maps the fetch result to the formatted result.
This method can return any MadCart::Model instance, or a hash. If a hash is returned the MadCart::Model will be instantiated automatically using the hash as arguments.

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base
      fetch :products, :with => :fetch_method
      
      format :products, :with => Proc.new{|product| {:name => product[:title], :description => product[:description] } }

    end
  end
end
```

## after_initialize (optional)

after_initialize allows a hook point after initialise. It also accepts a method or Proc, and will receive whichever arguments are passed to the class initialiser.

```ruby
module MadCart
  module Store
    class MyStore
      include MadCart::Store::Base
      fetch :products, :with => :fetch_method
      
      after_initialize :log_connection

      def log_connection(init_args)
        puts "connection made to #{init_args[:store_name]}"
      end

    end
  end
end

o = MadCart::Store::MyStore.new(:store_name => "Super Great Store")
# connection made to Super Great Store
```

## TODO:
* A Rake task to list all currently supported model property names (to facilitate standardization).
* The ability to opt out of a model's default properties.
* Shopping cart integration.
* More stores!


## Contributing

1. Fork it
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create new Pull Request
