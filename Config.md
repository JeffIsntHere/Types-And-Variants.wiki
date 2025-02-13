## Types
The way Types And Variant processes types is unique.

### Aliases
* `all` an alias for all mobs.
* `monster` an alias for all hostile mobs or monsters.
* `neutral` an alias for all mobs that are neutral. (Endermen, Iron golem, etc.)
* `animal` an alias for all animals.

### How to exclude
* if you want to include all mobs except an husk you would do this:
```
types{all,minecraft:husk}
``` 
* you can also do this:
```
types{all,monster}
```
(excludes all monsters)
* excluding a type twice will cancel out.
```
types{all,all}
```
is equal to
```
types{}
```

### Example
