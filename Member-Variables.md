## Definition

### Member Variables

A member variable is any variable that is declared inside a class. It can either be an instance variable (specific to each object) or a class variable (shared across all instances).

## Basic Code Example

```
class Car:
    wheels = 4  # class variable (also a member variable)

    def __init__(self, color):
        self.color = color  # instance variable (also a member variable)
```

In this example wheels is a class-level member variable and color is an instance-level member variable.

## Image
![image](https://github.com/user-attachments/assets/5355753d-5d5e-4ce6-ac30-75b3760abb7a)

## Additional Resources

https://stackoverflow.com/questions/10198046/c-member-variables
http://www.btechsmartclass.com/c_plus_plus/theory_tutorials/cplusplus_variables.html

