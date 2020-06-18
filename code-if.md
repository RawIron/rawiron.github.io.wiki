it is a predicate and a block of statements
```
if <predicate> <block>
```

### as a function which has a predicate and a function as parameters

as an example here is an _if_ statement:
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

the scope can contain functions
```
myScope = {
  funds = 20
  withdraw(amount) { funds -= amount }
}
if(sufficientFund, &scope => { scope.withdraw(12) })
```

implementation of the _if_ function:
* the challenge is that _if_ has to work for any _type_ of scope
```
def (myScope) if(predicate, func) newScope =
  when(predicate) = func(myScope)
  otherwise = myScope
```