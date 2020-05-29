# windows

* tool windows: scratch, preview, quickfix, help, loclist, errors
* editor windows (buffers?)
* plugin windows: tagbar, nerdtree

### configure
```
" visual autocomplete for command menu
set wildmenu

" jump to first open window that contains buffer
set switchbuf+=useopen
```

### resize
all windows to equal size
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

## buffers
```
" list of open buffers in wildmenu
:b <TAB>

" list of open buffers
:b <ctrl-d> 

" show buffer list
:buffers!

" jump to buffer N
N <ctrl-^>
```

```
" jump to buffer
:b <Tab>

" jump to buffer N directly
N <ctrl-^>
```

### open
```
" search for file
:find <Tab>
:find <ctrl-d>

" open buffer in vertical split
:vsb

" open file in a vertical split
:vsp =filename=
```