The package functions prefer to return types by this order:

 - iterable
 - set
 - tuple
 - dict
 - function

It should never return:

 - list
 - plain object
