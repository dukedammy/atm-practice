alc_balance = 5000
name = input("What's your name? ")
print(f"Hello {name}")
correct_pin = "1234"
attempts = 3

while attempts > 0:
    pin = input("Enter your 4-digit PIN: ").strip()

    if pin == correct_pin:
        print("PIN accepted")
        break

    attempts -= 1
    print(f"Wrong PIN. Attempts left: {attempts}")

if attempts == 0:
    print("Card blocked. Goodbye!")
    raise SystemExit

while True:                      # keeps showing the menu
    operation = input("\n1 = withdraw, 2 = balance, 3 = change PIN, 4 = exit:").strip()

    if operation == "1":
        try:
            withdraw = int(input("How much do you want to withdraw? "))
        except ValueError:
            print("Numbers only, please.")
            continue             # go back to the menu

        if withdraw <= 0:
            print("Please enter a value greater than 0")
        elif withdraw > alc_balance:
            print("Insufficient balance")
        elif withdraw % 10 != 0:
            print("You need to withdraw a multiple of 10")
        else:
            alc_balance -= withdraw
            print(f"{name} has withdrawn {withdraw}. Remaining balance: {alc_balance}")

    elif operation == "2":
        print(f"Hey {name}, your balance is {alc_balance}")
    elif operation == "3":
        new_pin = input("Enter your new 4-digit PIN: ").strip()
        if len(new_pin) == 4 and new_pin.isdigit():
            correct_pin = new_pin
            print("PIN changed successfully")
        else:
            print("Invalid PIN format. Please enter a 4-digit number.")
    elif operation == "4":
        print("Goodbye!")
        break                    # leave the loop

    else:
        print("Invalid choice, try again")
    
