## Based on [spatie/laravel-permission](https://github.com/spatie/laravel-permission)

```php
class User extends Resource
{
    ...
    
    public function fields(Request $request)
    {
        //If you want to restrict list of the related model, you can
        //override model's all() method, or use corresponding resource
        //index query:
        $roles = RoleResource
                    ::indexQuery($request, \App\Models\Role::query())
                    ->get()
                    ->pluck('name', 'id');

        return [
            ...

            Select2::make(Roles, 'rolesList')
                ->options($roles->toArray())
                //validation, to make shure, there is no values, outside of provided with $roles
                ->rules('required', function($attr, $value, $fail) use($roles) {
                    $value = explode(',', $value);
                    $role_ids = (array) $roles->keys();
                    foreach($value as $item) {
                        if ( in_array($item, $role_ids) ) {
                            return $fail(__('nova::validation.not_allowed', ['attribute'=>$attr]));
                        }
                    }
                })
                ->configuration([
                    'placeholder'             => __('nova::user.roles_choose'),
                    'allowClear'              => false,
                    'minimumResultsForSearch' => 1,
                    'multiple'                => true,
                ])
                ->onlyOnForms(),
                
            ...
        ];
    }
    
    ...
    
}
```
Example of index query
```php
class Role extends Resource
{
    ...
    
    public static function indexQuery(NovaRequest $request, $query)
    {
        if ( ! $request->user()->hasPermissionTo('all', config('nova.guard', 'web')) ) {
            return $query->whereNotIn('name', ['Super admin'] );
        }

        return $query;
    }
    
    ...
    
}
```
User class
```php
class User extends Authenticatable
{
    ...
    
    use Spatie\Permission\Traits\HasRoles
    //Spatie roles have MorphToMany relation to models 
    
    public static function boot()
    {
        parent::boot();

        static::creating(function ($model) {
            //You need to unset excess properties before saving a model
            //to get rid of `Column not found: 1054 Unknown column 'rolesList' in 'field list'` error.
            unset($model->rolesList);
        });

        static::created(function ($model) {
            if (request()->has('rolesList')) {
                $roles = explode(',', request()->rolesList);

                //Some logic here to check permission to attaching roles
                //Remember: this field does not comply to policies 

                $model->roles()->attach($roles);
            }
        });

        static::updating(function ($model) {
            unset($model->rolesList);
        });

        static::updated(function ($model) {
            if (request()->has('rolesList')) {
                $roles = explode(',', request()->rolesList);

                $model->roles()->sync($roles);
            }
        });
    }
    
    //Multiselect getter
    public function getRolesListAttribute()
    {
        return $this->roles->pluck('id')->all();
    }
    
    ...
    
}
```
You can use [model observer](https://laravel.com/docs/master/eloquent#observers) instead of `boot()` method:
```php
class UserObserver
{
    protected $request;

    public function __construct(Request $request)
    {
        $this->request = $request;
    }

    public function creating(User $user)
    {
        unset($user->rolesList);
    }

    public function created(User $user)
    {
        if ($this->request->has('rolesList')) {
            $user->roles()->attach(explode(',', $this->request->rolesList));
        }
    }

    ...
}
```