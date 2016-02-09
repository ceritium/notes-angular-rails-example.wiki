# Tutorial

## Step 1
```
$ rails new notes --quiet --database=postgresql
$ rake db:create
```

Remove some useless gems for this example:

- turbolinks
- webconsole

And add:
- sass
- pry-byebug for development and test groups

```
$ bundle
```
Tag: step-1

## Step 2
Now install some javascript stuff

```
$ brew install node
$ npm install -g bower

Add `bower-rails` gem.

```
$ bundle install
```

```ruby
asset 'angular'
asset 'bootstrap-sass-official'
# vim: ft=ruby
```
