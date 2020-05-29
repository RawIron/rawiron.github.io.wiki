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

# windows

* tool windows: scratch, preview, quickfix, help, loclist, errors
* editor windows (buffers?)
* plugin windows: tagbar, nerdtree

```
:PluginUpdate
```

## windows, buffers
configure
```
" visual autocomplete for command menu
set wildmenu
" jump to first open window that contains buffer
set switchbuf+=useopen
```
### manage windows, buffers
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

" make window equal size
<ctrl-w>=

" maximize window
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

## tool windows

### open, close and jump: tool windows

* scratch window


* preview window
```
<ctrl-w-z>
:pc[lose]
```

* quickfix window
```
:ccl[ose]
:cope[n]

nnoremap <ctrl-w-q> :ccl<CR>
nnoremap <leader>cq :cclose<CR>
nnoremap <leader>oq :copen<CR>
```

* help window
```
nnoremap <leader>h :help
nnoremap <leader>ch :helpclose<CR>
```

* errors window
tool window which lists all the errors reported by *syntastic*

```
" open
nnoremap <leader>oe :Errors<CR>
" close
nnoremap <leader>ce :SyntasticReset<CR>
```

# Work on the code

## search within files

results are in the quickfix buffer

```
" Ack plugin
:Ack

nnoremap <leader>a ":Ack "
```

turn off search highlight
```
nnoremap <leader><space> :nohlsearch<CR>
```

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

# Execute the Code

Python, PHP, Ruby
C, D, C++
Elixir

## build
```
:make
set makeprg
```

## run

### program

### tests
