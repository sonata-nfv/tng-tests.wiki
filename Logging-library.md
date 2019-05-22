# 5GTANGO logging library

## Java

## Python

## Ruby
In 5GTANGO Logging ruby version, we are using an [internal logging library](https://github.com/sonata-nfv/tng-gtk-utils). The gem is available in [rubygems.org](tng-gtk-utils), you just need to include it in your `Gemfile`:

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