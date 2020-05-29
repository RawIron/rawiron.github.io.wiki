# windows

* tool windows: scratch, preview, quickfix, help, loclist, errors
* editor windows (buffers?)
* plugin windows: tagbar, nerdtree

resize all windows to equal size
```
ctrl-w-=
```

### maximize current window
usually just temporarily
for example maximize help window to read the help text of *syntastic*
```
ctrl-w-_
```
it is not possible to restore the previous size of the window.
for example in *terminator* this is done with:
```
ctrl-a-x
```

## tool windows

### open and close tool windows

* scratch window

* preview window
```
ctrl-w-z
:pc[lose]
```

* quickfix window
```
:ccl[ose]
:cope[n]

nnoremap <ctrl-w-q> :cclose<CR>
nnoremap <leader>cc :cclose<CR>
nnoremap <leader>co :copen<CR>
```

* help window
```
nnoremap <leader>h :help
nnoremap <leader>hc :helpclose<CR>
```

* errors window
tool window which lists all the errors reported by *syntastic*
```
" open
nnoremap <leader>eo :Errors<CR>
" close
nnoremap <leader>ec :SyntasticReset<CR>
```

### commands: tagbar tool window
```
nnoremap <leader>t :TagbarOpenAutoClose<CR>
nnoremap <leader>tc :TagbarClose<CR>
```

collapse or expand all
```
*
=
```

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

