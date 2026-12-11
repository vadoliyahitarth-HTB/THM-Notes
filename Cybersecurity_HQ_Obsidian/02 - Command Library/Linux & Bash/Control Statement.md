Control statements in Bash ==dictate the flow of execution inside a shell script==. They allow your script to make decisions (conditional statements), repeat blocks of code (loops), and control loop behavior (loop control). [1, 2, 3]

---

## 1. Conditional Statements (Decision Making)

## `if`, `if-else`, and `if-elif-else`

These statements execute a block of code only if a specific condition is met (returns an exit code of `0`). The statement must always close with `fi`. [4, 5, 6]

```bash
# Basic if-elif-else syntax
if [ $score -ge 90 ]; then
    echo "Grade: A"
elif [ $score -ge 80 ]; then
    echo "Grade: B"
else
    echo "Grade: C"
fi
```

> ⚠️ Note: Spaces are strictly required inside the single brackets `[ ]` around the operators and variables. [7]

## `case` Statement

Acts like a `switch` statement in other languages. It matches a variable against patterns and executes code until it hits a double semicolon `;;`. It closes with `esac`. [1, 5, 8, 9]

```bash
case "$1" in
    "start")
        echo "Starting service..."
        ;;
    "stop")
        echo "Stopping service..."
        ;;
    *)
        echo "Usage: $0 {start|stop}"
        ;;
esac
```

---

## 2. Looping Constructs (Repetitive Tasks)

## `for` Loop

Used to iterate over a fixed list of items, ranges, or arrays. [3, 10]

```bash
# Iterating through a range
for i in {1..5}; do
    echo "Number: $i"
done

# Iterating through files
for file in *.txt; do
    echo "Found text file: $file"
done
```

## `while` Loop

Executes a block of code as long as the specified condition remains true. [10]

```bash
count=1
while [ $count -le 3 ]; do
    echo "Count: $count"
    ((count++))
done
```

## `until` Loop

The opposite of `while`; it executes a block of code as long as the condition evaluates to false (it runs _until_ it becomes true). [3]

```bash
count=1
until [ $count -gt 3 ]; do
    echo "Count: $count"
    ((count++))
done
```

---

## 3. Loop Control Statements

These keywords alter the flow of execution within loops: [3]

- `break`: Immediately terminates the innermost loop entirely. [3]
- `continue`: Skips the rest of the current iteration and jumps directly to the next loop evaluation. [3]

```bash
for i in {1..10}; do
    if [ $i -eq 3 ]; then
        continue # Skip printing 3
    fi
    if [ $i -eq 6 ]; then
        break    # End the loop completely when reaching 6
    fi
    echo "Num: $i"
done
```

---

## 4. Common Comparison Operators

When writing conditions inside `[ ]` or `[[ ]]`, you must use specific operators depending on the data type: [4, 7]

|Category|Operator|Meaning|Example|
|---|---|---|---|
|Numeric|`-eq`, `-ne`  <br>`-gt`, `-lt`  <br>`-ge`, `-le`|Equal, Not equal  <br>Greater than, Less than  <br>Greater or equal, Less or equal|`[ $A -gt $B ]`|
|String|`=`, `!=`  <br>`-z`  <br>`-n`|Equal, Not equal  <br>String is empty  <br>String is not empty|`[ "$str" = "yes" ]`|
|File Tests|`-e`  <br>`-f`  <br>`-d`|Path exists  <br>Exists and is a regular file  <br>Exists and is a directory|`[ -f "log.txt" ]`|

If you are looking to write a specific automation task, let me know what your script needs to accomplish or which operator pattern you would like to expand on.