# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:
   Area = π × r²
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```py
import math

r = float(input())


class cse:
    def mech(self, radius):
        return math.pi * radius ** 2


obj = cse()
print(round(obj.mech(r), 2))
```

## Output
Sample run:
```
5
78.54
```

## Result
Successfully wrote a Python program that uses a class `cse` and its method `mech` to calculate the **area of a circle**. For a radius of 5, the area is 78.54.

**Note:** Some labs expect `pi = 3.14`, which would give 78.5 for the same input. If your sample output uses that value, replace `math.pi` with `3.14` and remove the rounding if needed.
