In Bash shell scripting, loops allow you to automate repetitive tasks. While Bash natively provides `for` and `while` loops, it does not have a native `do-while` loop. Instead, you emulate a `do-while` behavior using an infinite loop paired with a `break` statement. [1, 2, 3, 4, 5]

---

## 1. The `for` Loop

Use a `for` loop when you know in advance how many times you want to iterate or when you want to loop over a defined list of items (like files or numbers). [2, 4]

## Syntax A: Iterating over a list or range

```bash
# Using a range of numbers {start..end}
for i in {1..5}; do
    echo "Iteration $i"
done
```

## Syntax B: C-Style Three-Expression Loop

```bash
# Perfect for numerical increments
for ((i=1; i<=5; i++)); do
    echo "Count is $i"
done
```

---

## 2. The `while` Loop

A `while` loop continuously executes a block of code as long as the specified condition remains true. The condition is evaluated _before_ entering the loop, meaning the code inside might never run if the condition is false from the start. [4, 6]

## Syntax & Example

```bash
count=1

while [ $count -le 5 ]; do
    echo "Count is $count"
    ((count++)) # Increment the variable to prevent an infinite loop
done
```

---

## 3. Emulating a `do-while` Loop

A true `do-while` loop always executes its code block at least once before checking the exit condition.

Because Bash doesn't have a built-in `do-while` command, developers on [Stack Overflow](https://stackoverflow.com/questions/16489809/emulating-a-do-while-loop-in-bash) agree that the standard workaround is to construct an infinite `while` loop and place a conditional `break` statement at the very end of the block. [1]

## Syntax & Example

```bash
while true; do
    # 1. The loop body runs first
    read -p "Enter a number (0 to quit): " num
    echo "You entered $num"

    # 2. The condition is checked at the bottom
    if [ "$num" -eq 0 ]; then
        break # Exit the loop immediately
    fi
done
```

_Note: You can also use `while : ; do` instead of `while true; do`. The `:` is a built-in Bash shortcut that always returns a successful exit status._ [1]

---

## Quick Comparison

|Loop Type|When to Use|Minimum Executions|
|---|---|---|
|`for`|When iterating over a known list, array, or numeric range.|`0` (if list is empty)|
|`while`|When checking a condition _before_ running the loop code.|`0` (if condition starts false)|
|`do-while` (Emulated)|When the code _must_ run at least once before checking the condition.|`1`|

If you are working on a specific script, let me know what task you are trying to automate or how you are managing your data (e.g., reading a file line-by-line, processing arguments). I can provide the exact loop structure you need.

  