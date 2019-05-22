# 5GTANGO logging library

## Java

## Python
In 5GTANGO Logging python version, we are using an [internal logging library](https://github.com/sonata-nfv/son-mano-framework/blob/master/son-mano-base/sonmanobase/logger.py), you just need to add this lib to your python project, and import them in your files.

```python
from xxxx.logger import TangoLogger as TangoLogger
```

Initialize the logging:
```python
LOG = TangoLogger.getLogger(__name__, log_level=logging.DEBUG, log_json=True)
TangoLogger.getLogger("your_module:main", logging.DEBUG, log_json=True)
LOG.setLevel(logging.DEBUG)
```

Use the logging system:
```python
 LOG.info("Hello world.")
```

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