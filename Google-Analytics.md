Google Analytics was **enabled** by default. 
Use `disableGoogleAnalytics` method to disable it.

```php
class Category extends Resource
{
    //...

    public function fields(Request $request)
    {
        //...
        $items = Item::all()->pluck('name', 'id');
        
        return [
            //...
            Select2::make('Items', 'itemList')
                ->sortable()
                ->disableGoogleAnalytics(),
            //...                        
        ];
    }
}
```