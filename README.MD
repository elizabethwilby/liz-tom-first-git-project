# My 4 Favorite Ruby methods

### `+`
This adds two values together
```ruby
5 + 3
# => 8

"Hello " + "world"
# => "Hello world"
```

### `strip`
Removes leading and trailing characters, most commonly whitespace.

```ruby
"   hello   ".strip
# => "hello"
```
### `push`
Takes a value and adds it to the end.

```ruby
numbers = [1, 2]
numbers.push(3, 4, 5)
# =>1, 2, 3, 4, 5
```
### `keys`
Retrieves all keys from a hash. It returns only the keys, not the associated values.

```ruby
inventory = { apples: 10, bananas: 5, oranges: 8 }
all_fruits = inventory.keys
# => [:apples, :bananas, :oranges]
```
