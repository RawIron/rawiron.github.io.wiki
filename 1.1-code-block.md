* _closed_ blocks are not very useful
* needed is a way to pass arguments to the block
```
{ 2 + 3 }
{ 5 + 6 }

{
  a = 5
  b = 4
  a + b
}
```

### sync
* pass all arguments
* return result after the end of block was reached
```
(a,b) -> [2,3]
         { a + b }
 c  <- [5]
```

* pass arguments one at a time
* return result after the end of block was reached
```
a     -> [2,_]
b     -> [2,3]
         { a + b }
 c  <- [5]
```

* there can be many blocks
* always exactly one block is _active_
```
    [a,b]
    block_1
    {
      a+b
    }
[a+b]


   [a]
   block_2
   {
     -a
   }
[-a]


(a1,b1) -> [2,4]block_1
  c1    <- [5]
             ...
  a2    -> [3]block_2
  c2    <- [-3]
```

### co-routines, async
* return result while the block is still _active_
```
(a,b) -> [2,4]
         { 
           range(a,b)
 c  <- [2]
           ...
 c  <- [3]
         }
        []
```

* there can be many _active_ blocks
```
    [a,b]
    block_1
    {
      range(a,b)
  [a]
     ...
[a+1]
    }
   []


   [a]
   block_2
   {
     -a
   }
[-a]


(a1,b1) -> [2,4]block_1
  c1    <- [2]block_1
             ...
  a2    -> [3]block_2
  c1    <- [3]block_1
  c2    <- [-3]block_2
  c1    <- []block_1
```

### stashes
* a block is an aggregate of statements
* a stash is an aggregate of data
```
|9, "brave"|
```

* attach a stash to a block
```
  |9,"brave"|
  [4]
  {
  }
 []
```

* pass a stash into a block
``` 
  [|9,"brave"|, 4]
  {
  }
 []
```