# Python Basics
- print("hello world") or print('hello world')
- use blackslash '\' to use quotation in a print statement or alternate " and '
```python 
print("He said \"Hi!\" ")
print("He said 'Hi' ")
```
- print ends with a new line, to keep same line use end parameter  
```python
print("Hello", end=" ") #if it were end="" then output: Helloworld!
print("world!")
#output: Hello world!
#without end param, output:
#Hello
#world!
```
- concatenate within string using ',' (works for bith str and num, + only works for str but performs add on num and doesnt work on 
num and str)
- no need to declare variable type like java direct x = 5 instead of int x = 5
- variable type can change in code
```python
x = 4
print(type(x))
x = sally
print(type(x))
```
- can type cast variables x = str(3); x = int(3); x = float(3)
- variable names are case sensitive
- varname can only start with letter or _, only special char allowed is _, cant be a python keyword
- Python allows you to assign values to multiple variables in one line
```python
x, y, z = 3, 4, 5
```
- you can assign the same value to multiple variables
```python
x = y = z = 3
```