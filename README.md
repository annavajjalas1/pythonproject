# pythonproject
created the calculator 
import math

def area_calculator():
    while True:
        print("\n======================")
        print("   Area Calculator 🧮 ")
        print("======================")
        print("1) Triangle")
        print("2) Rectangle")
        print("3) Square")
        print("4) Circle")
        print("5) Quit")

        choice = input("Which shape: ")

        if choice == "1":  # Triangle
            base = float(input("Base: "))
            height = float(input("Height: "))
            area = (base * height) / 2
            print("The area is", area)

        elif choice == "2":  # Rectangle
            length = float(input("Length: "))
            width = float(input("Width: "))
            area = length * width
            print("The area is", area)

        elif choice == "3":  # Square
            side = float(input("Side: "))
            area = side ** 2
            print("The area is", area)

        elif choice == "4":  # Circle
            radius = float(input("Radius: "))
            area = math.pi * (radius ** 2)
            print("The area is", area)

        elif choice == "5":  # Quit
            print("Goodbye!")
            break

        else:
            print("Invalid choice, try again.")

# Run the calculator
area_calculator()
