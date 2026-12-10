# Algorithm for File Updates in Python — IP Allow-List Automation

**Course:** Automate Cybersecurity Tasks with Python
**Skills:** File I/O, `with` statements, string/list methods, loops, conditionals, access-control automation

## Project Description
At my organization, access to restricted content is controlled with an allow list of IP addresses stored in `allow_list.txt`. A separate remove list identifies IP addresses that should no longer have access. I created an algorithm that automatically updates `allow_list.txt` by removing those addresses.

## Full Algorithm

```python
def update_file(import_file, remove_list):
    # Read the current allow list
    with open(import_file, "r") as file:
        ip_addresses = file.read()

    # Convert the string into a list of IP addresses
    ip_addresses = ip_addresses.split()

    # Remove any IP address that appears on the remove list
    for element in remove_list:
        if element in ip_addresses:
            ip_addresses.remove(element)

    # Convert the list back into a string, one IP per line
    ip_addresses = "\n".join(ip_addresses)

    # Overwrite the file with the updated allow list
    with open(import_file, "w") as file:
        file.write(ip_addresses)
```

---

## Step-by-Step Breakdown

### 1. Open the file that contains the allow list
```python
# Assign `import_file` to the name of the file
import_file = "allow_list.txt"

# Build `with` statement to read in the initial contents of the file
with open(import_file, "r") as file:
```
The `with` statement opens the file with `open()` in read mode and automatically closes it when the block ends. `open()` takes two arguments: the file to open and the mode — `"r"` for read. The `as` keyword assigns the file object to the variable `file`.

### 2. Read the file contents
```python
with open(import_file, "r") as file:
    # Use `.read()` to read the imported file and store it in a variable named `ip_addresses`
    ip_addresses = file.read()
```
`.read()` returns the file's contents as a string, which is stored in `ip_addresses` for further processing.

### 3. Convert the string into a list
```python
# Use `.split()` to convert `ip_addresses` from a string to a list
ip_addresses = ip_addresses.split()
```
By default, `.split()` separates a string on whitespace. Converting the IP addresses into a list makes it possible to remove individual entries.

### 4. Iterate through the remove list
```python
# Build iterative statement
# Name loop variable `element`
# Loop through `remove_list`
for element in remove_list:
```
The `for` loop applies the same code to every item in a sequence. Here, `in` tells Python to iterate through `remove_list`, assigning each IP address to the loop variable `element`.

### 5. Remove IP addresses that are on the remove list
```python
for element in remove_list:
    # Create conditional statement to evaluate if `element` is in `ip_addresses`
    if element in ip_addresses:
        # Use the `.remove()` method to remove elements from `ip_addresses`
        ip_addresses.remove(element)
```
The conditional checks that `element` exists in `ip_addresses` first, because calling `.remove()` on a value not in the list raises an error. Since `ip_addresses` contained no duplicates, `.remove()` (which deletes the first match) removes each address completely.

### 6. Update the file with the revised list
```python
# Convert `ip_addresses` back to a string so that it can be written into the text file
ip_addresses = "\n".join(ip_addresses)

# Build `with` statement to rewrite the original file
with open(import_file, "w") as file:
    # Rewrite the file, replacing its contents with `ip_addresses`
    file.write(ip_addresses)
```
`.join()` combines the list into a single string, using `"\n"` so each IP address is on its own line. Opening the file with `"w"` overwrites its contents, and `.write()` saves the updated allow list — so removed IP addresses can no longer reach the restricted content.

## Summary
The algorithm opens `allow_list.txt`, reads it into a string, converts it to a list, iterates through `remove_list`, removes any matching IP addresses, joins the remaining addresses back into a string, and overwrites the file with the updated allow list.

[← Back to labs](../README.md)
