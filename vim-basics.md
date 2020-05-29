## Files and Buffers
```
:vnew
```

```
:open
ctrl-p
```


# Work on the code

## search
```
:Ack 
<leader>a
```

turn off search highlight
```
nnoremap <leader><space> :nohlsearch<CR>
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


# Execute the Code

## build
```
:make
set makeprg
```

## run

### module

### single function

### highlighted lines
what about buffers?
	highlight the text, send to a buffer, execute python on the buffer’s content

http://stackoverflow.com/questions/1533565/how-to-get-visually-selected-text-in-vimscript
http://vim.wikia.com/wiki/Evaluate_current_line_using_Python
vim.wikia.com/wiki/VimTip609

### tests

### single test

