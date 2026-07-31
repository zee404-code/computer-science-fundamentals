#Slightly new stuff that i need to get comfortable with
- Unpack a list or tuple (extract values into a variable)
```python
fruits = ["apple", "banana", "cherry"]
x, y, z = fruits
print(x)
print(y)
print(z)
```
- To change the value of a global variable inside a function, refer to the variable by using the global keyword:
```python
x = "awesome"

def myfunc():
  global x
  x = "fantastic"

myfunc()

print("Python is " + x)
```
- The else keyword in a for loop specifies a block of code to be executed when the loop is finished //see loop file
