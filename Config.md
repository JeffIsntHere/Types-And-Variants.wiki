## Types
make sure to put all configs in config/types_and_variants/config.txt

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
### How to disable
all types or variants can be disabled by including this line.
```
enable{false}
```

### Example

make sure to put all configs in config/types_and_variants/config.txt

=== example 1 ===
```
giant
{
types{monster}
}
```
in this example, giants are only available for monsters.

=== example 1 ===

=== example 2 ===
```
giant
{
types{all,monster}
}
```
in this example, giants are disabled for monsters.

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