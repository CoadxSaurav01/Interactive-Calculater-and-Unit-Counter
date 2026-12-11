# Interactive-Calculater-and-Unit-Counter
#  Interactive Calculator & Unit Converter



# ---------- Helper: safe number input ----------
def get_number(prompt):
    """Keep asking until the user types a valid number."""
    while True:
        try:
            return float(input(prompt))
        except ValueError:
            print("Invalid input. Please enter a number.")


# ---------- 1. Calculator ----------
def calculator():
    print("\n--- Calculator ---")
    while True:
        operator = input("Enter the operator (+ - * /): ").strip()
        if operator in ("+", "-", "*", "/"):
            break
        print(f"'{operator}' is not a valid operator. Try again.")

    num1 = get_number("Enter the first number: ")
    num2 = get_number("Enter the second number: ")

    if operator == "+":
        result = num1 + num2
    elif operator == "-":
        result = num1 - num2
    elif operator == "*":
        result = num1 * num2
    else:  # "/"
        if num2 == 0:
            print("Error: you cannot divide by zero.")
            return
        result = num1 / num2

    print(f"Result: {round(result, 3)}")


# ---------- 2. Currency converter ------
# Sample rates (1 USD = ...). Update these to current rates!
RATES = {
    "USD": 1.0,
    "EUR": 0.92,
    "GBP": 0.78,
    "INR": 85.0,
}


def currency_converter():
    print("\n--- Currency Converter ---")
    print("Available currencies:", ", ".join(RATES))
    print("(Rates are fixed sample values, not live.)")

    while True:
        from_cur = input("Convert from: ").strip().upper()
        if from_cur in RATES:
            break
        print("Currency not supported. Try again.")

    while True:
        to_cur = input("Convert to: ").strip().upper()
        if to_cur in RATES:
            break
        print("Currency not supported. Try again.")

    amount = get_number("Enter the amount: ")

    # Convert to USD first, then to the target currency
    in_usd = amount / RATES[from_cur]
    result = in_usd * RATES[to_cur]
    print(f"{amount} {from_cur} = {round(result, 2)} {to_cur}")


# ---------- 3. Weight converter --------
def weight_converter():
    print("\n--- Weight Converter ---")
    weight = get_number("Enter your weight: ")

    while True:
        unit = input("Is it in kilograms or pounds? (K or L): ").strip().upper()
        if unit in ("K", "L"):
            break
        print(f"'{unit}' is not valid. Please enter K for kilograms or L for pounds.")

    if unit == "K":
        print(f"{weight} kg = {round(weight * 2.20462, 1)} lbs")
    else:
        print(f"{weight} lbs = {round(weight / 2.20462, 1)} kg")


# ------- 4. Temperature converter ----------
def temperature_converter():
    print("\n--- Temperature Converter ---")

    while True:
        unit = input("Is the temperature in Celsius or Fahrenheit? (C/F): ").strip().upper()
        if unit in ("C", "F"):
            break
        print(f"'{unit}' is not valid. Please enter C or F.")

    temp = get_number("Enter the temperature: ")

    if unit == "C":
        print(f"{temp}°C = {round(temp * 9 / 5 + 32, 1)}°F")
    else:
        print(f"{temp}°F = {round((temp - 32) * 5 / 9, 1)}°C")


# -------- Main menu ---------
def main():
    print("=== Interactive Calculator & Unit Converter ===")
    while True:
        print("\nMain Menu")
        print("1. Calculator")
        print("2. Currency converter")
        print("3. Weight converter")
        print("4. Temperature converter")
        print("5. Exit")

        choice = input("Choose an option (1-5): ").strip()

        if choice == "1":
            calculator()
        elif choice == "2":
            currency_converter()
        elif choice == "3":
            weight_converter()
        elif choice == "4":
            temperature_converter()
        elif choice == "5":
            print("Thanks for using the converter, have a great day!")
            break
        else:
            print("Invalid choice. Please enter a number from 1 to 5.")


main()
