def count_negative_numbers(numbers):
    return sum(1 for number in numbers if number < 0)

if __name__ == "__main__":
    values = [10, -5, 3, -8, 0, 7, -2]
    print(f"Values: {values}")
    print(f"Negative numbers count: {count_negative_numbers(values)}")
