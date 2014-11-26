## To Do
1. Laravel classes used by Grids package must be replaced by adapters
2. Interfaces must be created for adapters

## To Discuss
1. Store adapters in main repository or move to separate one?


## Used Laravel Classes

| Class        | Usage          |
| ---          | ---            |
| Collection   | TRegistry::$components    |
| Collection   | GridConfig::$filters   |
| Collection   | GridConfig::$columns|
| Collection   | FieldConfig::$filters   |
| Collection   | Filtering::$filters   |
| Controller | Controller  |
| Input| GridInputProcessor |
| View | TRenderable | 
