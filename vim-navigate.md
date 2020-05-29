## navigate code

_llist_
_clist_ 
changelist
jumplist
taglist

### jump to definition, declaration

```
" jump to tag under cursor
<ctrl-]>
" previous tag
<ctrl-t>

" ycm
:YcmCompleter GoToDefinition

" key map intelliJ
nnoremap <c-b> :YcmCompleter GoTo<CR> 
nnoremap <c-s-b> :YcmCompleter GoToDefinition<CR> 
```

### jump to next or previous error
in the list of all errors detected by *syntastic* in the source
```
" jumps in the location list of the current window
:lprevious
:lnext
```

```
" jumps in quickfix window
:cprevious
:cnext
```

### select surrounding block
Tim Pope _surround.vim_
```
" not really but something like that ..
yap
ya}
```

### move to next or previous method/function
curly braces **{}** as pattern
```
[[
]]
```

workaround in case the above does not work
```
" jump to tagbar
" one line down = next method
" jump to method
<leader>t 
k
<CR>
```

### cursor position history movements
```
<ctrl-i> " next
<ctrl-o> " previous
```

### change list history movement
```
:changes

" previous
g;
" next 
g,
```
## navigate code

### jump to tag
```
<ctrl-]>
<ctrl-t>
```

### jump to definition, declaration
```
nnoremap <c-b> :YcmCompleter GoTo<CR>
nnoremap <c-s-b> :YcmCompleter GoToDefinition<CR>
nnoremap <c-a-b> :YcmCompleter GoToDeclaration<CR>

nnoremap <leader>dj :YcmCompleter GoToDefinition<CR>
nnoremap <leader>dcj :YcmCompleter GoToDeclaration<CR>
```

### show call hierarchy

### jump to next or previous error
in the list of all errors detected by *syntastic* in the source
```
# location list window
lprevious
lnext

# quickfix window
cprevious
cnext

# open a new window and jump to error there
ctrl-W_<enter>
```

### move to next or previous method
might be a feature of tagbar or ctags
```
[m
]m
```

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

## edit the code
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