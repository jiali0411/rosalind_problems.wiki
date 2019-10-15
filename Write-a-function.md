Reference: https://www.w3schools.com/python/python_functions.asp

A function is a block of code which only runs when it is called.
#### Create a function
```python
def my_function():
    print("Hello world!")
```
#### Call a function
```python
def main():
    my_function()
main()
```
#### Add parameters
```python
def my_function(name):
    print("Hello " + name)

def main():
    my_function(jiali)
main()
```
#### Return value
```python
def multiply(a, b):
    return a * b

def main():
    print(multiply(3,5))
    print(multiply(2,6))
main()
```