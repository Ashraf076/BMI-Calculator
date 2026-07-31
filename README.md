def get_positive_float(prompt: str) -> float:
    """Prompt user for a numeric float input and ensure it is strictly positive."""
    while True:
        try:
            value = float(input(prompt))
            if value > 0:
                return value
            print("Error: Value must be greater than zero. Please try again.")
        except ValueError:
            print("Error: Invalid input. Please enter a valid numerical value.")

def calculate_bmi(weight_kg: float, height_m: float) -> float:
    """Calculate BMI using the standard formula: weight / (height^2)."""
    return weight_kg / (height_m ** 2)

def classify_bmi(bmi: float) -> str:
    """Classify BMI value into standard WHO health categories."""
    if bmi < 18.5:
        return "Underweight"
    elif 18.5 <= bmi <= 24.9:
        return "Normal weight"
    elif 25.0 <= bmi <= 29.9:
        return "Overweight"
    else:
        return "Obese"

def main():
    print("=" * 45)
    print("         🏋️  BODY MASS INDEX (BMI) CALCULATOR 🏋️")
    print("=" * 45)

    # Requirement: Prompt user for positive weight (kg) and height (m) with validation
    weight = get_positive_float("\nEnter your weight in kilograms (kg): ")
    height = get_positive_float("Enter your height in meters (m) (e.g., 1.75): ")

    # Requirement: Calculate BMI = weight / (height^2)
    bmi_value = calculate_bmi(weight, height)

    # Requirement: Classify into standard health categories
    category = classify_bmi(bmi_value)

    # Requirement: Display BMI rounded to 2 decimal places and category
    print("\n" + "=" * 45)
    print(f" Your BMI:      {bmi_value:.2f}")
    print(f" Health Status: {category}")
    print("=" * 45)

if __name__ == "__main__":
    main()
