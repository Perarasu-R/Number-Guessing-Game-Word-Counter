# PROJECT 02: Number Guessing Game & Word Counter

import random


def number_guessing_game():
    print("\n--- Number Guessing Game ---")

    secret_number = random.randint(1, 100)
    attempts = 0

    print("Guess a number between 1 and 100")

    while True:
        try:
            guess = int(input("Enter your guess: "))
            attempts += 1

            if guess < 1 or guess > 100:
                print("Enter a number between 1 and 100")
            elif guess < secret_number:
                print("Too low! Try again.")
            elif guess > secret_number:
                print("Too high! Try again.")
            else:
                print("Congratulations! You guessed correctly.")
                print("Number of attempts:", attempts)
                break

        except ValueError:
            print("Please enter a valid integer.")


def word_counter():
    print("\n--- File-Based Word Counter ---")

    filename = input("Enter file name: ")

    try:
        with open(filename, "r", encoding="utf-8") as file:
            content = file.read()

            words = content.split()
            lines = content.splitlines()
            characters = len(content)

            print("\n--- File Analysis ---")
            print("Total words:", len(words))
            print("Total lines:", len(lines))
            print("Total characters:", characters)

    except FileNotFoundError:
        print("File not found! Please check the file name.")
    except OSError:
        print("Unable to read the file.")


while True:
    print("\n===== MAIN MENU =====")
    print("1. Number Guessing Game")
    print("2. Word Counter")
    print("3. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        number_guessing_game()
    elif choice == "2":
        word_counter()
    elif choice == "3":
        print("Thank you!")
        break
    else:
        print("Invalid choice")
