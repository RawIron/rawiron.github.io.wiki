
### highlight lines
Use v to get into visual mode.
```
<shift-v> will highlight the entire line.
<ctrl-v> will take you into visual block mode so you can highlight columns.
```

### cursor movement

#### cursor position history movements
```
<ctrl-i> previous
<ctrl-o> next
```

#### change list history movement
```
:changes

" previous
g;
" next 
g,
```

marks
```
:marks

m{a-zA-Z}
'{a-zA-Z}
`{a-zA-Z}
```

move line under the cursor to the top,bottom,center of window
```
zt
zb
z.
```

### manipulations

redo a change
```
<ctrl-r>
```

repeat last colon command
```
@:
@@
```

### registers

choose a register with _"_

There are several special registers.

clipboard register is _+_
```
paste register +
"+p

yank line into register +
"+yy
```