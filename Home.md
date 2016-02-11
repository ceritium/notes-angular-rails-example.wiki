# Tutorial

### Summary

Describe how to setup an application Rails + Angular. 

- assets management
- precompile
- authentication with Devise
- consume resources with authentication
- CSRF token
- run common angular tests with Rails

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
```

Add `bower-rails` gem.

```
$ bundle install
```

Create a `Bowerfile`
```ruby
asset 'angular'
asset 'bootstrap-sass-official'
# vim: ft=ruby
```

Install assets with:

```
$ rake bower:install
```

Add paths of vendor assets to the precompile configuration on `config/application.rb`
```ruby
    config.assets.paths << Rails.root.join("vendor", "assets", "bower_components")
    config.assets.paths << Rails.root.join("vendor", "assets", "bower_components", "bootstrap-sass-official", "assets", "fonts")

    config.assets.precompile << %r(.*.(?:eot|svg|ttf|woff|woff2)$)
```

On `app/assets/javascript/application.js` remove `turbolinks` and add angular with:

```
//= require angular/angular
```

Rename `application.css` to `application.css.scss`

```
$  mv app/assets/stylesheets/application.css app/assets/stylesheets/application.css.scss
```

And add:

```scss
@import "bootstrap-sass-official/assets/stylesheets/bootstrap-sprockets";
@import "bootstrap-sass-official/assets/stylesheets/bootstrap";
```
Tag: step-2

## Step 3

```
$ rails g controller welcome index
```

Create the file `app/assets/javascripts/app.js` with:
```javascript
var notes = angular.module('notes', []);
```

Replace `app/views/welcome/index.html.erb` with:
```html
<div class="container" ng-app="notes">
  <input ng-model="text" class="form-control" type="text" placeholder="Write something" autofocus>
  <h1 ng-if="text">{{text}}</h1>
</div>
```
Tag: step-3

## Step 4

Scaffold for notes
```
$ rails g scaffold notes title description --no-stylesheets --no-assets --no-fixture --no-helper
$ rake db:migrate
$ rm -rf app/views/notes/*.html.erb
```

Add to `Bowerfile`:
```ruby
asset 'angular-route'
asset 'angular-resource'
```

Add to `Gemfile`:
```ruby
gem 'angular-rails-templates', '1.0.0.beta2'
```
Right now the gem has a bug with Rails that is solved in the beta.

Add to `app/assets/javascripts/application.js`
```js
//= require angular-route/angular-route
//= require angular-resource/angular-resource
//= require angular-rails-templates
```

WIP....