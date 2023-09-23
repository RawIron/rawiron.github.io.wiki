## build

Each project might have a different build configuration.
The configuration for a build should be saved inside the project root folder.

_vim_ is foremost a powerful text editor.
A good solution for _vim_ could be a build script written in _bash_ or _python_.
Then configure the _vim_ build to call the build script.

IDEs like _VS Code_ or _Eclipse_ integrate very well with build systems.

* Python, PHP, Ruby
* C, C++
* D
* Go
* Elixir
* Haskell

```
:make
:set makeprg=mvn
:set makeprg?
```

## run
* name of a executable
* name of a file which contains _main_

### module

### highlighted lines, block
plugin _vim-slime_ transfers selection to a REPL running in _tmux_

what about buffers?
	highlight the text, send to a buffer, execute python on the buffer’s content

http://stackoverflow.com/questions/1533565/how-to-get-visually-selected-text-in-vimscript
http://vim.wikia.com/wiki/Evaluate_current_line_using_Python
vim.wikia.com/wiki/VimTip609

#### single function
* select the function block
* run the selected block
```
```

### tests

#### single test

