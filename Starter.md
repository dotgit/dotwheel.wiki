# Dotwheel starter guide

The most effective introduction to the Dotwheel engine is by example. Let's build a small static mockup website consisting of a homepage, a sign-in page and a user profile page. We will want to use Twitter Bootstrap CSS libraries for our site.

## Project bootstrapping

The page structure in out doc root folder will be as follows:

```
htdocs/
  index.php
  signin.php
  profile.php
```

Now we create a new project (use your favorite IDE for this). In our project we will need some additional folders which will contain Dotwheel sources and your application sources and we sure don't want them in our document root. So now we create those at the same level as our `htdocs` folder:

```
src/
  app/
  htdocs/
    index.php (empty file)
    profile.php (empty file)
    signin.php (empty file)
  vendor/
```

Ensure that you may access `htdocs/index.php` file from your browser.

As soon as the file structure is in place and you may access the homepage, clone Dotwheel engine into the `vendor` folder:

```
cd src/vendor
git clone https://github.com/dotgit/dotwheel.git
```

## Autoloader

For the Dotwheel engine to work correctly with php standard autoloader mechanism ([`spl_autoload()`](http://php.net/spl_autoload) function) the path of our `vendor` folder must be present in PHP `include_path` directive. We may either add it in `php.ini` file, or create an `autoload.php` file in our `app/` folder and call it at the beginning of each request. The contents of a typical `app/autoload.php` file:

### /src/app/autoload.php

```php
<?php

set_include_path(
    __DIR__.PATH_SEPARATOR.
    __DIR__.DIRECTORY_SEPARATOR.
        '..'.DIRECTORY_SEPARATOR.
        'vendor'.PATH_SEPARATOR.
    get_include_path()
);
spl_autoload_register();
```

This one authorizes the scan of for `app` and `vendor` folders when looking for the autoloaded classes.

## Initialization

In our exemple we use classic approach to resource naming, a separate PHP file per request. Each file must start with a call to `autoload.php` and some kind of initialization method which will initialize necessary ressources. These include a `Request` class and other application-specific environment.

This method may be put in `app/config.php` file and must be called at every request right after the call to autoloader.

Here is a simple Config class which may be later expanded for the specific needs of our application:

### /src/app/config.php

```php
<?php

use Dotwheel\Http\Request;

class Config
{
    public static function init()
    {
        Request::init([]);
    }
}
```
## File structure

Now the file structure is as follows:

```
src/
  app/
    autoload.php
    config.php
  htdocs/
    index.php
    profile.php
    signin.php
  vendor/
    dotwheel/
      ...
```

Each file in `htdocs` folder starts with the following lines:

```php
require_once ('../app/autoload.php');
Config::init();
```

These two lines at the beginning of each request guarantee that the autoloader will scan our `app` and `vendor` folders allowing the `use` keyword to work. This also initializes the `Request` class.

We can now proceed to create the HTML documents.

## Wrapping the page

The concept of constructing a page based on inheritance concept is discussed in details in [HTTP Response][].

For our exemple we will create a generic template, implemented as a descendant of `Response` class:

```php
class GenericResponse extends Response
{
}
```

It will be stored in `src/app/view` folder:

```
src/
  app/
    view/
      genericresponse.php
```

Controllers (files placed in document root and accessible from the web) will inherit from `GenericResponse` class. This way their return value will be passed to `GenericResponse`, which will wrap it with its standard header and footer and then pass to `Response` class. `Response` class will add some HTTP headers, set page title and description, add DOCTYPE declaration and finally output the whole.

## Generic HTML template

The generic HTML template contains the common formatting that will be used to display normal HTML pages and pages with error messages.

Normally, this template defines the basic elements each your HTML page will use, like links to CSS and JavaScript files, meta tags definitions etc. You are strongly advised to use `HtmlPage::add()` method to define head tags content and page footers. Please refer to the [handling output][] page for discussion about how to handle HTML meta tags, CSS styles and scripts on your page.

The simplest method to produce HTML output from the script is to return a string value from its `exec()` method. This value is then passed to `Request::outputHtml()` static method which outputs it as is. Our generic templates's `outputHtml()` is a good place to define the CSS file, to wrap the received HTML into some kind of container with a navigation bar (also defined here) and to pass the whole to the parent `Response` class:

### /src/app/view/genericresponse.php

```php
<?php

namespace View;

use Dotwheel\Http\Response;
use Dotwheel\Ui\HtmlPage;

class GenericResponse extends Response
{
    public static function navBar()
    {
        return
<<<EOtxt
<nav class="navbar navbar-inverse">
  <div class="container-fluid">
    <a class="navbar-brand" href="index.php">Yo!</a>
    <ul class="nav navbar-nav navbar-right">
      <li><a href="signin.php">Sign-in</a></li>
      <li><a href="profile.php">Profile</a></li>
    </ul>
  </div>
</nav>
EOtxt;
    }

    public static function outputHtml($html)
    {
        HtmlPage::add([
            HtmlPage::STYLE_SRC=>
                '//maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css',
            HtmlPage::META=>[
                'charset'=>' charset="utf-8"',
                'x-ua-compatible'=>' http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"',
                'viewport'=>' name="viewport" content="width=device-width, initial-scale=1.0"',
            ],
        ]);

        $newHtml =
            '<div class="container">'
            . static::navBar()
            . $html
            . '</div>';

        parent::outputHtml($newHtml);
    }
}
```

## Controllers

As already mentioned, we will name *Controller* the scripts located in document root subtree and thus visible from internet.

> **PLEASE NOTE** Every script located in your document root is an entry point to the website. All dynamic content on our website is generated by calling `index.php`, `signin.php` or `profile.php` controllers. Since no other entry points exist, a field for eventual attacks is considerably limited. As a matter of thumb, do not ever put auxiliary code, like frameworks or application libraries in your document root, since attacker may use these as unintentional entry points.

All controllers have similar structure.

First, as mentioned above, they call an autoloader.

Second, they call an initializer.

Third, they define a worker class, descendant of `Response`, normally having one of templates as its parent.

Finally, they call the 'run()' method of this defined class.

The worker class in its simplest form will implement static `exec()` method to return the HTML code of the page. In a bit more advanced form it will implement an `init()` method to set the page name and validate input parameters.

### /src/htdocs/index.php

```php
<?php

require_once ('../app/autoload.php');
Config::init();

use View\GenericResponse;

class Index extends GenericResponse
{
    public static function exec($context)
    {
        return
<<<EOtxt
<div class="jumbotron text-center">
<h1>Hello world!</h1>
<p class="lead">Here we are!</p>
</div>
EOtxt;
    }
}

Index::run();
```

### /src/htdocs/signin.php

```php
<?php

require_once ('../app/autoload.php');
Config::init();

use View\GenericResponse;

class SignIn extends GenericResponse
{
    public static function exec($context)
    {
        return
<<<EOtxt
<div class="row">
  <div class="col-md-4 col-md-offset-4">
    <h1 class="page-header">Sign-in</h1>
    <form class="well">
      <div class="form-group">
        <label for="email">Email address</label>
        <input type="email" class="form-control" id="email" placeholder="Email">
      </div>
      <div class="form-group">
        <label for="pass">Password</label>
        <input type="password" class="form-control" id="pass" placeholder="Password">
      </div>
      <button type="submit" class="btn btn-default">Submit</button>
    </form>
  </div>
</div>
EOtxt;
    }
}

SignIn::run();
```

### /src/htdocs/profile.php

```php
<?php

require_once ('../app/autoload.php');
Config::init();

use View\GenericResponse;

class Profile extends GenericResponse
{
    public static function exec($context)
    {
        return
<<<EOtxt
<h1 class="page-header">User profile</h1>
<div class="well form-horizontal">
  <div class="form-group">
    <label class="col-sm-2 control-label">Email address</label>
    <p class="col-sm-4 form-control-static">john@doe.com</p>
    <label class="col-sm-2 control-label">Full Name</label>
    <p class="col-sm-4 form-control-static">John Doe</p>
  </div>

  <div class="form-group">
    <label class="col-sm-2 control-label">Privileges</label>
    <p class="col-sm-4 form-control-static">Normal user</p>
    <label class="col-sm-2 control-label">Groups</label>
    <p class="col-sm-4 form-control-static">wheel, www</p>
  </div>
</div>
EOtxt;
    }
}

Profile::run();
```

[handling output]: handling-output
[http response]: http-response
