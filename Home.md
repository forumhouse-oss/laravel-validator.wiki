Welcome to the laravel-validator wiki!

laravel-validator is a library to do easy and expressive validation in Laravel controllers or eloquent models. Please choose documentation section in sidebar to start reading ;)

Features:
-----------------------------------

 - Validation logic is completely separate from objects being validated
 - Validation rules and validation failure behaviour can be written in a declarative way in 90% of cases
 - Uses Laravel validator core and rules
 - Stateful model validation
 - Provides OOP way to write and register new validation rules
 - Serves as a replacer to a Input::get() to prevent unvalidated data from sneaking into your application
 - Rule-based data transformations of validated data before it reaches your application logic (in progress)
 - Provides unified way to write rules for controllers and models
 - Can validate and aggregate many types of input: $_GET/$_POST, $_FILES, HTTP headers, Session data, Cookies (both
   PHP native and Laravel's encrypted ones)
 - Two types of input validators: middleware (to be manually registered) and validate-when-resolved (just inject and 
 you are done)

Note: please do not link to specific documentation pages anywhere since their title can be changed (thus effectively changing page URL).