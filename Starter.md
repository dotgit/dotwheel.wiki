# Dotwheel starter guide

The most effective introduction to the Dotwheel engine is by example. Let's build a small static mockup website consisting of a homepage, a sign-in page and a user profile page.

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

This one authorizes the scan of for 'app/' and 'vendor/' folders when looking for the autoloaded classes.

## Initialization

In our exemple we use classic approach to resource naming, a separate PHP file per request. Each file must start with a call to `autoload.php` and some kind of initialization method which will initialize necessary ressources. These include a `Request` class and other application-specific environment.

This method may be put in `app/config.php` file and must be called at every request right after the call to autoloader.

Here is a simple Config class which may be later expanded for the specific needs of our application:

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
<?php
require_once ('../app/autoload.php');
Config::init();
```

These two lines at the beginning of each request guarantee that the autoloader will scan our `app` and `vendor` folders allowing the `use` keyword to work. This also initializes the `Request` class.

We can now proceed to create the HTML documents.

## Wrapping the page

The concept of constructing a page based on inheritance concept is discussed in details in [HTTP Response][].

For our exemple we will create the following templates, implemented as descendants of `Response` class:

- generic HTML template as `GenericResponse` class extending `Response`
- common HTML template as `CommonResponse` class extending `GenericResponse`
- home page HTML template as `HomeResponse` class extending `GenericResponse`

All 3 will be stored in `src/app/view/tpl` folder:

```
src/
  app/
    view/
      tpl/
        commonresponse.php
        genericresponse.php
        homeresponse.php
```

## Generic HTML template

The generic HTML template file with common formatting that will be used to display normal HTML pages and pages with error messages.

Normally, this template defines the basic elements each your HTML page will use, like links to CSS and JavaScript files, meta tags definitions etc. You are strongly advised to use `HtmlPage::add()` method to define head tags content and page footers. Please refer to the [handling output][] page for discussion about how to handle inline styles and scripts on your page.

The simplest method to produce HTML output from the script is to return string value from its `exec()` method. This value is then passed to `outputHtml()` static method which outputs it as is. Our generic templates's `outputHtml()` is a good place to wrap this value into something like the following:

```php
$newValue =
    '<html>'
    . HtmlPage::getHeader()
    . '<body>'
    . $value
    . HtmlPage::getFooter();
```

and pass this to the upper level:

```php
parent::outputHtml($newValue);
```

**PLEASE NOTE** Even if a page normally does not output user-readable content (like data-modification commands that redirect a user to another page after execution of a requested action), it may also need to produce a page with an error message in case of wrong user arguments or failing action. In this case the generated error page will likely use the same generic template as normal html pages of the site.

## Common HTML template

Inheriting from generic template, this class will define the standard page layout that most pages of our site use. For example, this may include main menu header, main container and page footer sections.

The `outputError()` static method will be called instead of `outputHtml()` method if `init()` or `exec()` return false {HOW IS IT HANDLED THEN?}. Given that we used `self::addError()` calls when identified errors prior to return false from `init()` or `exec()` methods, actual error messages will be collected in `Response::$errors` static variable as HTML-formatted strings. Common template is then a good place to implement the `outputError()` method to define how error messages will be displayed, something like this:

```php
header('400 Application error');

if (static::$errors)
    return
        '<ul><li>'
        . implode('</li><li> ', static::$errors)
        . '</li></ul>';
else
    return '';
```

The return value of `outputError()` will be passed to `outputHtml()` static method (if the page is run in HTML context). See [handling errors][] page for detailed discussion.

## Home HTML template

Some pages will intentionally use layout that differs from other pages of the site. Our home page is implemented without a main menu and uses another grid to display content. In this case we define this special template as a child of generic template.

[handling output]: handling-output
[handling errors]: handling-errors
[http response]: http-response