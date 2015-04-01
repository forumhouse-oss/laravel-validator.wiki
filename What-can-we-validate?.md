# What can we validate?

1. [Input (controller) validators](https://github.com/fhteam/laravel-validator/wiki/What-can-we-validate%3F#input-controller-validators)
1. [Eloquent model validators](https://github.com/fhteam/laravel-validator/wiki/What-can-we-validate%3F#eloquent-model-validators)

## Input (controller) validators

### Types

There are several types of input validators:

 - **Front end controller validators** are for validating controllers, that interact with the user. On validation failure they usually make a redirect to the specified page, forwarding everything you want: errors, old user input etc.
 - **API controller validators** are much like front end controller validators, but instead of redirect they return json message to the caller, which includes all failed rules

### Injection methods
Any validator type can be used in controller in one of two forms:
 - **ValidateWhenResolved** 
   - Constructor injection: validation will be run even before controller class is instantiated. If validation fails, controller constructor is never even called
   - Controller method injection: validation will be run before this method is called. If validation fails, controller method is never even called
 - **Routing middleware** - validators with this injection type behave like regular routing middleware

### Example

```php
class OrderControllerValidator extends FrontendControllerValidatorWhenResolved
{
    protected $rules = [
        '*' => [
            'user_id' => 'required|numeric',
        ],
        'getCreate, getShow, getEdit' => [],
        'postOpen, postDelete, postAssignContractor, postCancelContractorAssignment' => [],
        'postCreate' => [
            'title' => 'required|max:100',
            'categoryId' => 'required|numeric',
            'description' => 'required|max:4096',
        ],
        'postEdit, postFileDelete, postFileUpload' => [
            'title' => 'required|max:100',
            'categoryId' => 'required|numeric',
            'description' => 'required|max:4096',
        ],
    ];

    protected $errorRedirects = [
        'getShow' => ['route' => 'home'],
        'postCreate' => ['route' => 'orders_create'],
        'postEdit, postFileUpload, postFileDelete' => ['route' => ['orders_edit', ['orderId' => '#orderId']]],
    ];
}

class OrderController extends Controller
{
    /**
     * @var OrderControllerValidator
     */
    protected $validator;
    
    /**
     * IoC invoked constructor
     *
     * @param OrderControllerValidator $validator
     * @param OrderServiceInterface    $orderService
     * @param CategoryServiceInterface $categoryService
     * @param FileServiceInterface     $files
     * @param LocationServiceInterface $locations
     *
     * @throws Exception
     */
    public function __construct(OrderControllerValidator $validator) {
        $this->validator = $validator;
    }
    
    public function getShowValidatedData() {
        return Response::make($this->validator->description);
    }
```

## Eloquent model validators

Eloquent model validators are used for:
 - Automatic Eloquent model validation before saving it into DB (can be disabled)
 - Manual Eloquent model validation

### Example
```php
class MyModelValidator extends EloquentModelValidator {
        protected $rules = [
            'title' => 'required|max:100',
            'categoryId' => 'required|numeric',
            'description' => 'required|max:4096',
        ],
}

class MyModel extends Eloquent {
    use EloquentValidatingTrait;
}
```