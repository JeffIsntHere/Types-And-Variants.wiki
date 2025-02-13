## Note
* make sure to put all configs in config/types_and_variants/config.txt
* To check all configs, run the command `/typesAndVariants dumpConfig`
* both types and variants have the normal type which always has a weight of 1.0f

### Including mobs
to include a mob, simply just insert
```
types{minecraft:husk}
```
[replace the minecraft:husk with whatever mob you want]

there are also aliases [to make including mobs easier]

* `all` an alias for all mobs.
* `monster` an alias for all hostile mobs or monsters.
* `neutral` an alias for all mobs that are neutral. (Endermen, Iron golem, etc.)
* `animal` an alias for all animals.


### Excluding mobs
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
### How to disable / enable
all types or variants can be disabled by including this line.
```
enable{false}
```

### How to set chance
in this mod, all Types and Variants have a weight to them.

the formula for getting the chance is like such: 

`weight/sum of all weights`

for example, if there were only giants and normal types, and the weight of giants is 0.1

then the chance for giants will be: 

`0.1/1.1` which is equal to `0.0909090909` or `9.09090909%`

[the weight of the normal type is 1.0f]

### Example

make sure to put all configs in config/types_and_variants/config.txt

=== example 1 ===
```
giant
{
types{monster}
weight{1.0}
}
```
in this example, giants are only available for monsters, and giants have a weight of 1.0

=== example 1 ===

=== example 2 ===
```
giant
{
types{all,monster}
weight{0.06}
}
```
in this example, giants are disabled for monsters, and giants have a weight of 0.06

=== example 2 ===

=== example 3 ===
```
joe
{
types{minecraft:husk}
}
```
in this example, giants are only available for husks.

=== example 3 ===

=== example 4 ===
```
giant
{
types{all,monster,minecraft:husk}
}
```
in this example, giants are disabled for monsters except for husks.

=== example 4 ===


=== example 5 ===
```
giant
{
types{monster,minecraft:husk}
}
```
in this example, giants are enabled for all monsters except for husks.

=== example 5 ===

=== example 6 ===
```
giant
{
types{monster,minecraft:sheep,minecraft:cow}
}
```
in this example, giants are enabled for all monsters, sheep, and cows.

=== example 6 ===

=== example 7 ===
```
giant
{
enable{false}
types{monster,minecraft:sheep,minecraft:cow}
}
```
in this example, giants are disabled. (enable takes priority)

=== example 7 ===