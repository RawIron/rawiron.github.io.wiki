## if

it is a predicate and a block of statements
```
if <predicate> <block>
```

### as a function which has a predicate and a function as parameters

as an example use this _if_ statement:
```
funds = 20
withdraw = 12
if(sufficientFunds) { funds -= withdraw }
```

replace the block of statements with an anonymous function
```
myScope = {
  funds = 20
  withdraw = 12
}
if(sufficientFunds) { &scope => scope.funds -= scope.withdraw }
```

```
myScope = {
  funds = 20
  withdraw(amount) { funds -= amount }
}
if(sufficientFund) { &scope => scope.withdraw(12) }
```

implementation of the _if_ function:
```
def if(myScope, predicate){func}:
  when(predicate) = func(myScope)
  otherwise = myScope
```