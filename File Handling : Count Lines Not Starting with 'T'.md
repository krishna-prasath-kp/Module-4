# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```py
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith("T"):
            count += 1

print(count)
```

## Output
Sample `story.txt`:
```
The sun rose early.
a bird sang nearby.
Then the village woke up.
Everyone went to work.
it was a calm day.
```

Output:
```
2
```

## Result
Successfully wrote a Python program that reads the file `story.txt` and counts the lines that do not start with `'T'`. In the sample file, only the lines beginning with `a` and `it` do not start with `'T'`, so the count is 2.

**Note:** The file `story.txt` must be in the same folder as the program, otherwise Python raises a `FileNotFoundError`. A blank line also counts as "not starting with T", since `startswith("T")` is `False` for it.
