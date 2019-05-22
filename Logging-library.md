# 5GTANGO logging library

## Java

## Python

## Ruby
To use the ruby logging library, you just need to innclude it in your `Gemfile`:

```ruby
...
gem 'tng-gtk-utils', '0.4.1'
...
```

**Note:** the version might need to be updated.

The, in the file you want to use the logger, just require it:

```ruby
...
require 'tng/gtk/utils/logger'
...
```

And use it, like in 

```ruby
...
Tng::Gtk::Utils::Logger.debug(component:'component name', operation:'method name', message:'whatever message')
...
```