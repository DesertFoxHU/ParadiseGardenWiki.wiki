# Built-in conditions:
* `[hasNeighbour]` - Returns true if the block have any neighbour

# Operators
* `>` - Lesser
* `<` - Greater
* `=` - Equals
* `<=` - Greater and equals
* `>=` - Lesser and equals
* `!=` - Not equals

# Placeholders
* `{BlockCount}` - The current count of blocks

***
# Tutorial

Conditions is like a very **low-level scripting**.

Lets break down a simple `example`:
```yaml
regenerate:
  conditions:
  - '[hasNeighbour]'
```
You can see the `example` only contains one line and it does the following:<br>
* If the broken block has had a nearby neighbour (6 locations) the statement is going to be `true`
* Which condition is between `[ ]` brackets is called `Built-in condition`


***

Okay so the example only regenerates the block if it has `neighbouring blocks`<br>
but lets say we don't want to regenerate this block if the `tree's only have a few blocks` remaining from its original shape.<br>
Every `element` in the `conditions` means an `AND` operator, which means `every element needs to be true` order to the condition met.
Lets add a `new element`:
```yaml
regenerate:
  conditions:
  - '[hasNeighbour]'
  - '{BlockCount} > 10'
```
So above the `condition` looks like this: `Regenerate` this block if it has neighbours `AND` the tree's remaining blocks greater than `10`<br>
Between `{}` called Placeholders and obviously `>` is an operator
