# ===============================
# PART 1: Hardcoded Addition
# ===============================
a = 10
b = 20
result = a + b
print("Hard coded addition:", a, "+", b, "=", result)


# ===============================
# PART 2: Addition using Keyboard Input
# ===============================
try:
    x = int(input("\nEnter the first number: "))
    y = int(input("Enter the second number: "))
    result = x + y
    print("User input addition:", x, "+", y, "=", result)

except ValueError:
    print("Please enter valid integers")


# ===============================
# PART 3: Read Single Input from File
# File name: single_input.txt
# ===============================
try:
    with open("single_input.txt", "r") as f:
        num = int(f.read().strip())
        result = num * 2
        print("\nSingle input read from file:", num, "* 2 =", result)

except FileNotFoundError:
    print("single_input.txt file not found")

except ValueError:
    print("Invalid data in single_input.txt")


# ===============================
# PART 4: Read Multiple Inputs from File
# File name: multiple_input.txt
# ===============================
try:
    with open("multiple_input.txt", "r") as f:
        numbers = [int(line.strip()) for line in f]
        result = sum(numbers)
        print("\nMultiple inputs read from file")
        print("Sum =", result)

except FileNotFoundError:
    print("multiple_input.txt file not found")

except ValueError:
    print("Invalid data in multiple_input.txt")
