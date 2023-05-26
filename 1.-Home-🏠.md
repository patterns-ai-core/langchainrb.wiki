Langchain.rb is a library that's an abstraction layer on top many emergent AI, ML and other DS tools. The goal is to abstract complexity and difficult concepts to make building AI/ML-supercharged applications approachable for traditional software engineers.

# Installation
Install the gem and add to the application's Gemfile by executing:
```ruby
$ bundle add langchainrb
```

If bundler is not being used to manage dependencies, install the gem by executing:
```ruby
$ gem install langchainrb
```

# Logging
LangChain.rb uses standard logging mechanisms and defaults to :debug level. Most messages are at info level, but we will add debug or warn statements as needed. To show all log messages:
```ruby
Langchain.logger.level = :info
```
