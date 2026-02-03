<a id="crate-calculator"></a>

# Crate `calculator`

Version: 0.1.0

<a id="calculator"></a>

### pub mod calculator;[\[source\]](code/calculator#rust-code-calculator)

<a id="calculator-library"></a>

## Calculator Library

A simple calculator library demonstrating Rust documentation with sphinx-rust.

This crate provides basic arithmetic operations and a calculator struct that maintains a history of operations.

<a id="example"></a>

### Example

```rust
use calculator::{Calculator, Operation};  let mut calc = Calculator::new(); let result = calc.calculate(5.0, 3.0, Operation::Add); assert_eq!(result, 8.0); 
```

<a id="id1"></a>

## Structs

| [`Calculator`](api-crates-calculator-structs-calculator::Calculator#calculator-Calculator)                               | A calculator that performs basic arithmetic operations.         |
|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [`ScientificCalculator`](api-crates-calculator-structs-calculator::ScientificCalculator#calculator-ScientificCalculator) | A scientific calculator with additional mathematical functions. |

<a id="id2"></a>

## Enums

| [`CalculatorError`](api-crates-calculator-enums-calculator::CalculatorError#calculator-CalculatorError)   | Errors that can occur during calculator operations.   |
|----------------------------------------------------------------------------------------|-------------------------------------------------------|
