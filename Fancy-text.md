# In-text commands

(unfinished)

# Custom in-text commands

(unfinished)

### text_add_func

```gml
text_add_func(name: string, func: method) -> undefined
```
Add a command that calls the given method when typed.

### text_add_variable

```gml
text_add_variable(name: string, value_or_func: any) -> undefined
```
Add a command that inserts any value into the text.  If a method is given it will be called and the returned value will be inserted. If the inserted value is a string it may contain more commands that will be ran.

### text_add_transform_effect

```gml
text_add_transform_effect(name: string, func: method) -> undefined
```
(unfinished) Add an effect command that uses the syntax `{name}text{/name}`. The supplied method will be called for each character.