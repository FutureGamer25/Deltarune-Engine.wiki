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
Add a command that inserts any value into the text.  If a method is given it will be called to before inserting the value.