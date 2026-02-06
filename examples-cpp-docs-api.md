# Calculator C++ API Documentation

This page demonstrates how to use breathe to document C++ code with yardang.

## Calculator Class

### class Calculator

A class for performing basic arithmetic operations.

The [Calculator](#calculatorclasscalc_1_1_calculator) class provides methods for addition, subtraction, multiplication, and division. It also maintains a history of operations performed.

Example usage:

```default
[calc::Calculator](#calculatorclasscalc_1_1_calculator) [calc](api#calculatornamespacecalc); double result = [calc](api#calculatornamespacecalc).add(5.0, 3.0); std::cout << "Result: " << result << std::endl;
```

#### NOTE

This is a thread-safe implementation.

Subclassed by [calc::ScientificCalculator](#calculatorclasscalc_1_1_scientific_calculator)

### Public Functions

### Calculator()

Default constructor.

Initializes an empty calculator with no operation history.

### virtual ~Calculator()

Destructor.

### double add(double a, double b)

Add two numbers.

#### SEE ALSO

[subtract()](#calculatorclasscalc_1_1_calculator_1a8a1a4353a488ca5a8e26e967df402b6c)

*   **Parameters:**
    *   **a** – The first operand.
    *   **b** – The second operand.
*   **Returns:**
    The sum of a and b.

### double subtract(double a, double b)

Subtract two numbers.

#### SEE ALSO

[add()](#calculatorclasscalc_1_1_calculator_1a02adca23edb571d1230a5b053a626c9a)

*   **Parameters:**
    *   **a** – The minuend.
    *   **b** – The subtrahend.
*   **Returns:**
    The difference (a - b).

### double multiply(double a, double b)

Multiply two numbers.

#### SEE ALSO

[divide()](#calculatorclasscalc_1_1_calculator_1af2da2c13c4da6cffa5b1752ab581e606)

*   **Parameters:**
    *   **a** – The first factor.
    *   **b** – The second factor.
*   **Returns:**
    The product of a and b.

### double divide(double a, double b)

Divide two numbers.

#### SEE ALSO

[multiply()](#calculatorclasscalc_1_1_calculator_1a530db79a3c237b4ef5721b601e8e5ae4)

#### WARNING

Division by zero will throw an exception.

*   **Parameters:**
    *   **a** – The dividend.
    *   **b** – The divisor.
*   **Throws:**
    – if b is zero.
*   **Returns:**
    The quotient (a / b).

### [std](api#_CPPv4St)::vector<[OperationResult](api#_CPPv4N4calc15OperationResultE)> getHistory() const

Get the history of all operations.

*   **Returns:**
    A vector containing all operation results.

### void clearHistory()

Clear the operation history.

### size\_t getOperationCount() const

Get the number of operations performed.

*   **Returns:**
    The count of operations in history.

### Protected Functions

### void recordOperation(const [OperationResult](api#_CPPv4N4calc15OperationResultE) \&result)

Record an operation in the history.

*   **Parameters:**
    **result** – The result to record.

## ScientificCalculator Class

### class ScientificCalculator : public [calc](api#_CPPv44calc)::[Calculator](api#_CPPv4N4calc10CalculatorE)

An extended calculator with scientific functions.

This class inherits from [Calculator](#calculatorclasscalc_1_1_calculator) and adds advanced mathematical operations like power and square root.

### Public Functions

### double power(double base, double exponent)

Calculate the power of a number.

*   **Parameters:**
    *   **base** – The base number.
    *   **exponent** – The exponent.
*   **Returns:**
    base raised to the power of exponent.

### double squareRoot(double value)

Calculate the square root of a number.

*   **Parameters:**
    **value** – The number to find the square root of.
*   **Throws:**
    – if value is negative.
*   **Returns:**
    The square root of value.

## Enumerations

### Operation Enum

### enum class [calc](api#_CPPv44calc)::Operation

Enumeration of supported arithmetic operations.

*Values:*

### enumerator ADD

Addition operation.

### enumerator SUBTRACT

Subtraction operation.

### enumerator MULTIPLY

Multiplication operation.

### enumerator DIVIDE

Division operation.

## Structures

### OperationResult

### struct OperationResult

Structure to hold the result of a calculation.

### Public Members

### double value

The calculated value.

### [Operation](api#_CPPv4N4calc9OperationE) operation

The operation that was performed.

### [std](api#_CPPv4St)::string description

Human-readable description of the operation.

## Functions

### formatNumber

### [std](api#_CPPv4St)::string [calc](api#_CPPv44calc)::formatNumber(double value, int precision = 2)

A helper function to format a number as a string.

*   **Parameters:**
    *   **value** – The number to format.
    *   **precision** – The number of decimal places.
*   **Returns:**
    A formatted string representation.

## Defines

### MAX\_HISTORY\_SIZE 1000

Maximum number of operations to store in history.

## Type Definitions

### typedef [std](api#_CPPv4St)::vector<[OperationResult](api#_CPPv4N4calc15OperationResultE)> [calc](api#_CPPv44calc)::HistoryList

Type alias for the operation history container.
