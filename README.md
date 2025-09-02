# Equation Solver

A Python project that defines an abstract `Equation` class along with `LinearEquation` and `QuadraticEquation` implementations.  
The program can **solve equations** and provide **detailed analysis** such as slope, intercept, concavity, and min/max points.  

---

## Features
- Object-Oriented Design using **Abstract Base Classes (ABC)**.
- Supports:
  - **Linear Equations** (degree 1).
  - **Quadratic Equations** (degree 2).
- Implements:
  - Equation solving (`solve` method).
  - Equation analysis (`analyze` method).
- Nicely formatted output showing:
  - Equation type
  - Solutions
  - Equation details (slope, intercept, concavity, min/max point)

---

## Project Structure

- **Equation (Abstract Class)**  
  Base class enforcing `solve` and `analyze` methods. Ensures validation of coefficients.

- **LinearEquation**  
  - Solves equations of the form `ax + b = 0`.  
  - Analyzes slope and y-intercept.

- **QuadraticEquation**  
  - Solves equations of the form `ax² + bx + c = 0`.  
  - Provides analysis of:
    - Concavity (upwards / downwards).
    - Minimum or maximum vertex point.

- **solver function**  
  - Accepts any `Equation` object.  
  - Returns a **formatted string** with the solutions and details.  

---

## Example Usage

```python
lin_eq = LinearEquation(6, 12)
quadr_eq = QuadraticEquation(8, 12, 11)

print(solver(lin_eq))
print(solver(quadr_eq))
