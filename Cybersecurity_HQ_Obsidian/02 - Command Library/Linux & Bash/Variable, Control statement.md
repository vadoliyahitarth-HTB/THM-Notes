**Shell Scripting Basics**

- **Purpose:** Automates repetitive tasks by combining multiple terminal commands into a single file with a `.sh` extension.
- **Shebang (`#!/bin/bash`):** Placed at the very top of the script to specify which interpreter should execute the code.

**Creating and Executing**
1. **Write the script:** Use a text editor (like `nano`) to write the code and save it (e.g., `script.sh`).
 
2. **Grant permissions:** Make the file executable using `chmod +x script.sh`.
 
3. **Run it:** Use `./script.sh`. The `./` tells the system to execute the script located in the current working directory.

**Core Building Blocks**

- **Variables:** Store data (like names, URLs, or file paths) for reuse.
    - Use `read variable_name` to take input from the user.
    - Use `echo $variable_name` to output the stored value.

- **Loops:** Repeat an action multiple times automatically.
    
      
    - Starts with `for` or `while`, executes the commands between `do` and `done`.
    - Example: `for i in {1..10}; do echo $i; done` prints numbers 1 through 10.

- **Conditional Statements:** Execute specific code only if certain criteria are met.

    - Uses `if`, `then`, `else`, and `fi` (to end the statement).
    - Example: Checks if a user is authorized before revealing a secret message.

- **Comments:** Explanatory text meant for humans reading the code.
    
      
    - Started with a `#` symbol.
    - Ignored by the interpreter during execution.



This script automates setting up a basic project folder. It asks for a name, checks if the folder already exists, creates it if it doesn't, and then generates three placeholder files inside it.

  

Bash

```
#!/bin/bash

# --- VARIABLES & INPUT ---
# Ask the user for a project name and store it in a variable
echo "Enter the name for your new project folder:"
read project_name

# --- CONDITIONAL STATEMENT ---
# Check if a directory (-d) with that name already exists
if [ -d "$project_name" ]; then
    # If the condition is true, show an error message
    echo "Error: A folder named '$project_name' already exists. Aborting."
else
    # If the condition is false, create the directory
    mkdir "$project_name"
    echo "Success: Created directory '$project_name'."
    
    # --- LOOP ---
    # Loop 3 times to create 3 placeholder files in the new folder
    for i in {1..3}; do
        # Combine strings and variables to make a filename
        file_name="document_${i}.txt"
        
        # Create the empty file inside the project folder
        touch "$project_name/$file_name"
        
        echo " - Generated $file_name"
    done
    
    echo "Project setup complete!"
fi
```

**How it utilizes the core concepts:**

  

- **Variables:** `project_name` stores the user's input, and `file_name` dynamically creates names like `document_1.txt`.
    
      
    
- **Conditionals:** `if [ -d "$project_name" ]` prevents the script from accidentally overwriting or crashing if the folder is already there.
    
      
    
- **Loops:** `for i in {1..3}` prevents you from having to write the `touch` command three separate times.
    
      
    
- **Comments:** The lines starting with `#` explain exactly what the next line of code is about to do.