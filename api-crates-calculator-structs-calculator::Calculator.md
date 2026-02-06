# Struct `calculator::Calculator`

### pub struct Calculator(/\* private fields \*/);

A calculator that performs basic arithmetic operations.

The `Calculator` struct maintains a history of all operations performed, allowing users to review previous calculations.

## Examples

```rust
use calculator::Calculator;  let mut calc = Calculator::new(); let sum = calc.add(10.0, 5.0); assert_eq!(sum, 15.0); 
```
