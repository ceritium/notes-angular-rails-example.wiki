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

- turbolinks (and remove require from application.js)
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

Uncomment `root 'welcome#index'` from config/routes.rb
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

Replace `app/assets/javascripts/app.js` with:

```js
var notes = angular.module('notes', [
  'templates',
  'ngRoute',
  'ngResource',
  'controllers'
]);

notes.config([
  '$routeProvider', function($routeProvider) {
    return $routeProvider.when('/', {
      templateUrl: "index.html",
      controller: 'NotesController'
    });
  }
]);

controllers = angular.module('controllers',[]);
```

Create `app/assets/javascripts/controllers/NotesController.js` with:
```js
controllers = angular.module('controllers');

controllers.controller("NotesController",
    ['$scope', '$routeParams', '$location', '$resource', function($scope, $routeParams, $location, $resource) {
      $scope.notes = [
        {title: 'a title'},
        {title: 'other title'},
      ];
}]);
```
Which will be automatically loaded thanks to the `require_three .` of `application.js`

Replace `app/views/welcome/index.html.erb` with:

```html
<div ng-app="notes">
  <div class="view-container">
    <div ng-view class="view-frame animate-view"></div>
  </div>
</div>
```

Create `app/assets/javascripts/templates/index.html` with:
```html
<div class="col-md-6 col-md-offset-3">
  <h1> TODO </h1>
  <input ng-model="text" class="form-control" type="text" placeholder="Write something" autofocus="true">
  <ul class="list-group">
    <li ng-repeat="note in notes" class="list-group-item"> {{ note.title }}
      <div class="pull-right">
        <button class="btn btn-xs btn-success">Edit</button>
        <button class="btn btn-xs btn-danger">Delete</button>
      </div>
    </li>
  </ul>
</div>
```

Will be loaded on angular thanks to `angular-rails-templates`.

WIP....