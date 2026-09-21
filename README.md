# Food Ordering System

menu = {
    1: ("Fried chicken", 35),
    2: ("Watermelon", 40),
    3: ("Kool aid", 15),
    4: ("Grapes", 15),
    5: ("Siomai", 30), 
    6: ("Bottled Water", 15),
    7: ("Rice", 15)
}
#Staff Menu

while True:
    print("\n ---LOG IN--- ")
    print("      ")

    print("Staff")
    print("Student")
    print("      ")
    choice = input("Enter User: ")

    if choice == "Staff":
        print("Hello, Staff")

        while True:
            print("\n STAFF MENU ")
            print("1. View Menu")
            print("2. Add Food")
            print("3. Continue to Food Ordering System")
            print("4. Exit")

            staff_choice = input("Choose an option: ")

            if staff_choice == "1":
                print("\n MENU ")
                for number, food in menu.items():
                    print(number, "-", food[0], "₱", food[1])

            elif staff_choice == "2":
                number = int(input("Enter food number: "))
                name = input("Enter food name: ")
                price = int(input("Enter food price: "))

                menu[number] = (name, price)
                print("Food added successfully!")

            elif staff_choice == "3":
                break

            elif staff_choice == "4":
                exit()

            else:
                print("Invalid Choice")

        break

    elif choice == "Student":
        print("Hello, Student")
        break

    else:
        print("Invalid, Please Try Again")

        # food ordering system

cart = []

while True:
    print("\n  FOOD ORDERING SYSTEM ")
    print("1. View Menu")
    print("2. Add to Cart")
    print("3. View Cart")
    print("4. Place Order")
    print("5. Exit")

    choice = input("Choose an option: ")
    if choice == "1":
        print("\n MENU ")
        for number, food in menu.items():
            print(number, "-", food[0], "₱", food[1])

    elif choice == "2":
        number = int(input("Enter your number: "))
        quantity = int(input("Enter your quantity: "))

        if number in menu:
            cart.append((menu[number][0], menu[number][1], quantity))
            print("Added to cart")

        else:
            print("Invalid Food Number!")

    elif choice == "3":
        total = 0
        print("\n YOUR CART ")

        for item in cart:
            subtotal = item[1] * item[2]
            total += subtotal
            print(item[0], "x", item[2], "= ₱", subtotal)

            print("Total: ₱", total)

    elif choice == "4":
        total = sum(item[1] * item[2] for item in cart)
        print("\nOrder placed!")
        print("Total Amount: ₱", total)
        cart.clear

    elif choice == "5":
        print("Thank you for using the system!")
        break

    else:
        print("Invalid Choice")
