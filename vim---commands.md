### history

The command-line history is one of 5 history lists kept by _vim_.

Use the arrow keys to move up and down in the list
```
:<up>
:<down>
```

Search is limited to a _startswith_ pattern search.
For example find the youngest command starting with _echo_, then find the second youngest:
```
:echo<up><up>
```

Set the size of the history
```
:set history=1000
```

### airline plugin