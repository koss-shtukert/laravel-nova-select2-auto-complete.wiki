Options method automatically detect optgroup, you must pass in options array **children** key like an array options.

```php
<?php namespace App\Nova;

use App\Models\Category as CategoryModel;
use Laravel\Nova\Fields\Image;
use Laravel\Nova\Fields\ID;
use Laravel\Nova\Fields\Textarea;
use Laravel\Nova\Fields\Text;
use Illuminate\Http\Request;
use KossShtukert\LaravelNovaSelect2\Select2;

class Category extends Resource
{
    /**
      * The model the resource corresponds to.
      *
      * @var string
      */
     public static $model = CategoryModel::class;
 
     /**
      * The logical group associated with the resource.
      *
      * @var string
      */
     public static $group = 'Catalog';
 
     /**
      * The single value that should be used to represent the resource when being displayed.
      *
      * @var string
      */
     public static $title = 'name';
 
     /**
      * The columns that should be searched.
      *
      * @var array
      */
     public static $search = [
         'name',
     ];
 
     /**
      * Get the fields displayed by the resource.
      *
      * @param  \Illuminate\Http\Request $request
      * @return array
      */
     public function fields(Request $request)
     {
         $users = [
            [
                'text'     => 'Group 1',
                'children' => [
                    1 => 'User 1',
                    2 => 'User 2',
                    3 => 'User 3',
                ]
            ],
            [
                'text'     => 'Group 2',
                'children' => [
                    4 => 'User 4',
                    5 => 'User 5',
                    6 => 'User 6',
                ]
            ],
        ];
 
         return [
             ID::make()->sortable(),
 
            Select2::make('Members', 'members')
                ->sortable()
                /**
                 * Set the options for the select menu.
                 */
                ->options($users, true)
                /**
                 * Display values using their corresponding specified labels.
                 */
                ->displayUsingLabels()
                /**
                 * Set the callback used to determine if the field is readonly.
                 */
                ->readonly()
                /**
                 * Show the selected field like a link to resource
                 */
                ->showAsLink()
                /**
                 * Set the default value
                 */
                ->default(array|value|null)
                /**
                 * Documentation
                 * https://select2.org/configuration/options-api
                 */
                ->configuration([
                    'placeholder'             => __('Choose an option'),
                    'allowClear'              => true,
                    'minimumResultsForSearch' => 1,
                    'multiple'                => false,
                ]),
 
             Text::make('Name')
                 ->sortable()
                 ->rules('required', 'max:255'),
 
             Text::make('Slug')
                 ->sortable()
                 ->creationRules('unique:categories,slug')
                 ->updateRules('unique:categories,slug,{{resourceId}}')
                 ->hideFromIndex(),
 
             Textarea::make('Description'),
 
             Image::make('Logo', 'logo')
                 ->hideFromIndex(),
         ];
     }
 
     /**
      * Get the cards available for the request.
      *
      * @param  \Illuminate\Http\Request $request
      * @return array
      */
     public function cards(Request $request)
     {
         return [];
     }
 
     /**
      * Get the filters available for the resource.
      *
      * @param  \Illuminate\Http\Request $request
      * @return array
      */
     public function filters(Request $request)
     {
         return [];
     }
 
     /**
      * Get the lenses available for the resource.
      *
      * @param  \Illuminate\Http\Request $request
      * @return array
      */
     public function lenses(Request $request)
     {
         return [];
     }
 
     /**
      * Get the actions available for the resource.
      *
      * @param  \Illuminate\Http\Request $request
      * @return array
      */
     public function actions(Request $request)
     {
         return [];
     }
}
```