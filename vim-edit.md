
### highlight lines
Use v to get into visual mode.
```
<shift-v> will highlight the entire line.
<ctrl-v> will take you into visual block mode so you can highlight columns.
```

### cursor position history movements
```
<ctrl-i> previous
<ctrl-o> next
```

### change list history movement
```
:changes

" previous
g;
" next 
g,
```

move line under the cursor to the top,bottom,center of window
```
zt
zb
z.
```

redo a change
```
<ctrl-r>
```

repeat last colon command
```
@:
@@
```

clipboard register
```
"+p
"+yy
```