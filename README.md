# Calculator Unit Testing Project (.NET)

## Overview
This project implements a simple calculator in C# with basic arithmetic operations. It also includes unit tests using MSTest to verify correctness and handle edge cases like division by zero.

## Features
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero exception handling
- Unit testing for all methods

## Technologies Used
- C#
- .NET (Console Application)
- MSTest Framework
- Visual Studio

## Project Structure
CalculatorApp
 ├── Calculator.cs
 └── Program.cs

Calculator_test
 └── Test1.cs

## Calculator Methods
- Add(double a, double b)
- Subtract(double a, double b)
- Multiply(double a, double b)
- Divide(double a, double b)

## Running the Project
1. Open the solution in Visual Studio.
2. Build the solution.
3. Run the console application (optional).

## Running Tests
1. Open Test Explorer in Visual Studio.
2. Click "Run All" to execute all test cases.
3. Verify that all tests pass.

## Notes
- Division by zero is handled using an exception.
- Unit tests validate both normal and edge cases.
- Ensure the test project references the main project.
