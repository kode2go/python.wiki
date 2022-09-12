#Args and Kwargs

```python
# https://www.geeksforgeeks.org/args-kwargs-python/

def myFun(*mylist):
    print(mylist)

myFun("chair","table","cat")

# 2
def myFun(var, *mylist):
    print(var)

    print(mylist)

myFun("chair","table","cat")


def myFun(**kwargs):
    for key, value in kwargs.items():
        print(f" key = {key} value = {value}")

myFun(first="Bismillah",two='map',three="timeline")

def myFun(*args, **kwargs):
    print("args: ", args)
    print("kwargs: ", kwargs)
 
 
# Now we can use both *args ,**kwargs
# to pass arguments to this function :
myFun('geeks', 'for', 'geeks', first="Geeks", mid="for", last="Geeks")
```