## if

it is a predicate and a block of statements
```
if <predicate> <block>
```

### _if_ as a function which has a predicate and a function as parameters

as an example use this _if_ statement:
```
funds = 20
withdraw = 12
if(sufficientFunds) { funds -= withdraw }
```

replace the block of statements with an anonymous function
```
scope = {
  funds = 20
  withdraw = 12
}
if(sufficientFunds) { &scope => scope.funds -= scope.withdraw }
```

```
scope = {
  funds = 20
  withdraw(amount) { funds -= amount }
}
if(sufficientFunds) { &scope => scope.withdraw(12) }
```