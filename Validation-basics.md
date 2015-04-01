1. [Validation rules](https://github.com/fhteam/laravel-validator/wiki/Validation-basics#validation-rules)
1. [Customizing validation process](https://github.com/fhteam/laravel-validator/wiki/Validation-basics#customizing-validation-process)

# Validation basics

## Validation rules

Validation rules are defined on validator object as a `protected $rules` property. This property is an array of Laravel validation rules for specified object states.

### States
* Controllers: for controller state is a name of currently executing controller method
* Eloqent models: for a model state is returned by validator's `getState()` method (empty by default). For example, your order has user_id which can be left empty in some order states. But in the `in_progress` state, user_id should be required.

#### State definition

States can be defined like this:
 - `*` - rules, defined under this mark are automatically copied into every other state. This can be regarded as an object's independent rules, affecting all states
 - `stateName` - defines rules for one specific object state
 - `stateName1, stateName2` - define rules for comma separated list of states (spaces are ignored)

State rules, defined at the bottom of the `$rules` array overwrite those at the top.

Consider rules for the simple `Order` model:

```php
use FHTeam\LaravelValidator\Validator\Eloquent\EloquentModelValidator;

class MyModelValidator extends EloquentModelValidator
{
    protected $rules = [
        '*' => [
            'user_id' => 'numeric',
        ],
        'in_progress, closed' => [
            'user_id' => 'required|numeric',
            'data' => 'array'
        ]
    ];
}
```

This effectively means, that `user_id` is numberic, but can be omitted unless the model is in the `in_progress` or `closed` states.

## Customizing validation process

### Setting up validator: `setupValidator()`
Right before validation occures, validator's `setupValidator()` method is called. Laravel's Validator instance is passed into this method as well as data under validation. You can implement whatever custom validation logic you want here. This method has empty implementation by default.

### Rule template replacements: `addTemplateReplacements()`
Sometimes you have to put some value into the rule, which is known only at runtime. For example, you might want to use [`unique` validation rule](http://laravel.com/docs/5.0/validation#rule-unique) to validate new user email when user changes it. But you want to exempt user's own email from this check.

If you add some template replacement in `setupValidator()` using `$this->addTemplateReplacements('userEmail', 'Vasya@mail.ru')` call, the following replacement will be made:

`unique:table,column,{userEmail}` => `unique:table,column,{Vasya@mail.ru}`

### Custom rules preprocessing
Right before rules are passed into the validator, validator's `preProcessRules()` method is called. You may do whatever you want with rule list there. Don't forget to return new (or unchanged) rule array from it. Don't forget to call parent method also because it is doing template replacements for you.

### Getting validated data
When validation passes successfully, you can read validated data from validator itself. Validator will allow you to read only data, for which validation rules were defined and only when validation has passed. This is useful to prevent accidental dirty or malicious data read.

Each validated field is available as a property on validator. Validator also provides `ArrayAccess` for convenience. You may iterate it with `foreach` as well. If some field was not `require`'d by rule, and was not given, requesting it via property will give you exception. But you may use `getItemOrDefault()` method on validator to ask for some reasonable default if field was not present in the input data. For convenience you may also use field's name as a method on validator and pass default value as the only parameter to it: `$this->validator->myValue($defaultOne)`.

### Case normalizer
By default all validated data keys are converted into camelCase (since they are going to be read mostly by using valiator properties and convenience methods). 

But you can change this behavior by declaring `protected $keyCase` field on your validator. Check `ArrayDataStorage::KEY_CASE_XXX` constants for available key case normalizers. 

You may also assign a closure to this variable. This closure will be then called each time a key needs to be converted. Key value will be passed as an only parameter to the closure. You must return new key value from the closure.

## Tips
For convenience declare your data as 
 - `@property-read string $myVar`
 - `@method string myVar(string $default)` 
on validator class. This way you will gey syntax auto complete in almost all IDE's by using simple `$this->validator->` construction.