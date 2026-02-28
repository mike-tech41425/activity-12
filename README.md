# part a: for loop
print("number 1 - 10:")
for number in range(11):
    print(number)

print("\n Even number:")
for number in range(2, 22, 2):
    print(number)

print("\n Items with Index")
list = ["Apple","banana", "orange"]
for fruits in range(len(list)):
    print(f"index:  {list[fruits]}")

print(numbers)
numbers -= 1

if numbers== 0:

print("Blast off!\n")

print("Welcome to my Guessing game\n")

secret_number = 3

print("A secret message is betwwen 1 to 5.")

while True:
    guess = int(input("Enter Guess: "))

    if guess == secret_number:
        print("gotcha! kape tayo!!")
        break

    if guess < secret_number:
        print("failed. too low Try again.")

    if guess > secret_number:
        print("failed. Too high! Try again.")
