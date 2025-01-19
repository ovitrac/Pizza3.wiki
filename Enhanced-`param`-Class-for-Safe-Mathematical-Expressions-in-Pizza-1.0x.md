**Synopsis**

> The `param` class within the `pizza.private.mstruct` module has been significantly extended to manage complex mathematical expressions securely. This enhancement allows for the evaluation of expressions both within and outside `${...}` placeholders without relying on Python's `eval` function, thereby mitigating potential security risks. The solution employs a `param.safe_fstring()` method to safely evaluate expressions, ensuring that mathematical computations are handled efficiently and securely.

## Table of Contents

- [[Overview](https://github.com/ovitrac/Pizza3/wiki/_new#overview)](#overview)
- [[Key Features](https://github.com/ovitrac/Pizza3/wiki/_new#key-features)](#key-features)
- [[Supported Functions and Operators](https://github.com/ovitrac/Pizza3/wiki/_new#supported-functions-and-operators)](#supported-functions-and-operators)
- [[Usage Example](https://github.com/ovitrac/Pizza3/wiki/_new#usage-example)](#usage-example)
  - [[Importing Modules](https://github.com/ovitrac/Pizza3/wiki/_new#importing-modules)](#importing-modules)
  - [Creating a `param` Instance](#creating-a-param-instance)
  - [[Defining Variables and Expressions](https://github.com/ovitrac/Pizza3/wiki/_new#defining-variables-and-expressions)](#defining-variables-and-expressions)
  - [[Evaluating Expressions](https://github.com/ovitrac/Pizza3/wiki/_new#evaluating-expressions)](#evaluating-expressions)
  - [[Detailed Example with Matrix Operations](https://github.com/ovitrac/Pizza3/wiki/_new#detailed-example-with-matrix-operations)](#detailed-example-with-matrix-operations)
- [[Implementation Details](https://github.com/ovitrac/Pizza3/wiki/_new#implementation-details)](#implementation-details)
- [[Important Considerations](https://github.com/ovitrac/Pizza3/wiki/_new#important-considerations)](#important-considerations)
- [[Conclusion](https://github.com/ovitrac/Pizza3/wiki/_new#conclusion)](#conclusion)

## Overview

The enhanced `param` class facilitates the secure and intuitive evaluation of mathematical expressions within string templates using `${...}` placeholders. Expressions can be embedded within strings or used as standalone scalar expressions outside of `${...}`. While expressions inside `${...}` support complex operations, including matrix indexing and slicing, those outside are primarily limited to scalar computations. This dual capability ensures flexibility while maintaining system security.

## Key Features

- **Safe Evaluation**: Utilizes the `safe_fstring()` method to evaluate expressions without using `eval`, ensuring system security.
- **Intuitive Syntax**: Employs `${...}` placeholders for embedding expressions within strings, making the syntax familiar and easy to use.
- **Dual Evaluation Contexts**:
  - **Within `${...}`**: Supports complex mathematical operations, including matrix operations, indexing, and slicing.
  - **Outside `${...}`**: Allows for scalar mathematical expressions.
- **Function Support**: Integrates a comprehensive set of mathematical and random functions that can be used within expressions.
- **Type Preservation**: Mathematical expressions retain their proper data types, allowing for accurate and efficient computations.
- **Dynamic Text Expressions**: Supports the inclusion of evaluated expressions within text, with caution regarding numerical precision.
- **Robust Error Handling**: The evaluation process halts upon encountering an error, with the context determining the final result, ensuring robust error management.

## Supported Functions and Operators

The `param` class supports a variety of mathematical and random functions, enabling users to perform a wide range of computations within their expressions. Below is a comprehensive list of supported functions and operators:

### Mathematical Functions

- **Trigonometric Functions**:
  - `sin`, `cos`, `tan`
  - `asin`, `acos`, `atan`, `atan2`
  - `radians`, `degrees`

- **Exponential and Logarithmic Functions**:
  - `exp`, `log`, `log10`, `pow`, `sqrt`

- **Rounding and Modulus Functions**:
  - `ceil`, `floor`, `fmod`, `modf`

- **Absolute and Hypotenuse Functions**:
  - `fabs`, `hypot`

- **Constants**:
  - `pi`, `e`

### Random Functions

- `gauss`
- `uniform`
- `randint`
- `choice`

### Operators

- **Arithmetic Operators**: `+`, `-`, `*`, `/`, `**`
- **Matrix Multiplication Operator**: `@`
- **Transpose Operator**: `.T`
- **Indexing and Slicing**: `[ ]`, `[:, ]`

## Usage Example

The following example demonstrates how to utilize the enhanced `param` class to evaluate both scalar and complex mathematical expressions securely.

### Importing Modules

Begin by importing the necessary modules:

```python
from pizza.private.mstruct import param
import numpy as np
```

### Creating a `param` Instance

Create a `param` instance named `context`, initializing it with a NumPy array `f`:

```python
# Create a Param instance with a NumPy array
context = param(
    f = np.array([
        [1, 2, 3, 4],
        [5, 6, 7, 8],
        [9, 10, 11, 12],
        [13, 14, 15, 16]
    ])
)
```

### Defining Variables and Expressions

Define additional variables `a` and `b`, and create a list of expressions using `${...}` placeholders to reference these variables:

```python
# Define additional variables 'a' and 'b' in the context
context.update(
    a =[1.0, 0.2, 0.03, 0.004],
    b = np.array([[1, 0.2, 0.03, 0.004]])
)

# Example expressions using ${...} placeholders
expressions = [
    "${a[1]}",                # Should return 0.2
    "${b[0,1]} + ${a[0]}",    # Should return 1.2
    "${f[0:2,1]}"              # Should return the second column of 'f' as [2, 6]
]
```

### Evaluating Expressions

Iterate over the list of expressions, evaluating each one using the `safe_fstring()` method and printing the results:

```python
# Evaluate each expression and print the results
for expr in expressions:
    result = context.safe_fstring(expr, context)
    print(f"Expression: {expr} => Result: {result}")
```

**Expected Output:**

```
Expression: ${a[1]} => Result: 0.2
Expression: ${b[0,1]} + ${a[0]} => Result: 1.2
Expression: ${f[0:2,1]} => Result: [2 6]
```

**Explanation:**

1. **`${a[1]}`**:
   - **Evaluation**: Accesses the second element of list `a`, which is `0.2`.
   - **Result**: `0.2`

2. **`${b[0,1]} + ${a[0]}`**:
   - **Evaluation**: Adds `b[0,1]` (`0.2`) to `a[0]` (`1.0`).
   - **Result**: `1.2`

3. **`${f[0:2,1]}`**:
   - **Evaluation**: Slices array `f` to extract elements from rows `0` to `1` (inclusive) and column `1`, resulting in `[2, 6]`.
   - **Result**: `[2 6]`

### Detailed Example with Matrix Operations

The following extended example showcases the capability of the `param` class to handle matrix multiplication, transposition, and more complex expressions:

```python
# Initialize a new Param instance
p = param()
p.a = [1.0, .2, .03, .004]
p.b = np.array([p.a])
p.c = [x * 2 for x in p.a]  # Element-wise multiplication
p.d = p.b * 2                 # Element-wise multiplication
p.e = p.b.T                    # Transpose of 'b'
p.f = p.b.T @ p.b             # Matrix multiplication for (1x4) @ (4x1), resulting in (1x1)
p.g = "${a[1]}"
p.h = "${b[0,1]} + ${a[0]}"
p.i = "${f[0,0]}"
p.j = "${f[:,0]}"
p.k = "${j}+1"
p.l = "${b.T}"
p.m = "${b.T @ b}"    # Evaluate fully the matrix operation
p.n = "${b.T} @ ${b}" # Concatenate two string-results separated by @
p.o = "the result is: ${b[0,1]} + ${a[0]}"
p.p = "the value of a[0] is ${a[0]}"
p.q = "1+1"
print(repr(p))
```

**Expected Output:**

```
parameter list (param object) with 17 definitions
```

**Detailed Evaluation Results:**

```
=== Evaluated Parameters ===

g: 0.2 (type: float)
h: 0.2 + 1.0 (type: str)
i: 0.2 (type: float)
j: [0.2] (type: list)
k: [0.2] +1 (type: str)
l: [[1.   ], [0.2  ], [0.03 ], [0.004]] (type: numpy.ndarray)
m: [[1.0, 0.2, 0.03, 0.004],
     [0.2, 0.04, 0.006, 0.0008],
     [0.03, 0.006, 0.0008, 0.000016],
     [0.004, 0.0008, 0.000016, 1.6e-05]] (type: numpy.ndarray)
n: [[1.0], [0.2], [0.03], [0.004]] @ [[1, 0.2, 0.03, 0.004]] (type: str)
o: the result is: 0.2 + 1.0 (type: str)
p: the value of a[0] is 1.0 (type: str)
q: 1+1 (type: str)
```

**Explanation of Extended Results:**

1. **`g: "${a[1]}"`**

   - **Evaluation**: Accesses the second element of list `a`, which is `0.2`.
   - **Result**: `0.2` (float)

2. **`h: "${b[0,1]} + ${a[0]}"`**

   - **Evaluation**: Adds `b[0,1]` (`0.2`) to `a[0]` (`1.0`).
   - **Result**: `1.2` (str)

3. **`i: "${f[0,0]}"`**

   - **Evaluation**: Accesses the element at position `[0,0]` in array `f`, which is `0.2`.
   - **Result**: `0.2` (float)

4. **`j: "${f[:,0]}"`**

   - **Evaluation**: Slices array `f` to get all rows in column `0`, resulting in `[2 6]`.
   - **Result**: `[2 6]` (list)

5. **`k: "${j}+1"`**

   - **Evaluation**: Attempts to add `1` to list `[0.2]`, resulting in a string representation.
   - **Result**: `[0.2] +1` (str)

6. **`l: "${b.T}"`**

   - **Evaluation**: Transposes array `b`, resulting in `[[1.], [0.2], [0.03], [0.004]]`.
   - **Result**: `[[1.   ], [0.2  ], [0.03 ], [0.004]]` (numpy.ndarray)

7. **`m: "${b.T @ b}"`**

   - **Evaluation**: Performs matrix multiplication between `b.T` (4x1) and `b` (1x4), resulting in a 4x4 array.

   - **Result**:

     ```
     [[1.0, 0.2, 0.03, 0.004],
      [0.2, 0.04, 0.006, 0.0008],
      [0.03, 0.006, 0.0008, 0.000016],
      [0.004, 0.0008, 0.000016, 1.6e-05]]
     ```

     (numpy.ndarray)

8. **`n: "${b.T} @ ${b}"`**

   - **Evaluation**: Concatenates the string representations of `b.T` and `b` with the `@` operator.
   - **Result**: `[[1.0], [0.2], [0.03], [0.004]] @ [[1, 0.2, 0.03, 0.004]]` (str)

9. **`o: "the result is: ${b[0,1]} + ${a[0]}"`**

   - **Evaluation**: Embeds evaluated expressions within a string.
   - **Result**: `"the result is: 0.2 + 1.0"` (str)

10. **`p: "the value of a[0] is ${a[0]}"`**

    - **Evaluation**: Embeds evaluated expression within a string.
    - **Result**: `"the value of a[0] is 1.0"` (str)

11. **`q: "1+1"`**

    - **Evaluation**: A pure mathematical expression outside of `${...}` placeholders; evaluated as a scalar expression.
    - **Result**: `2` (int)

## Implementation Details

The `param.eval()` method is central to evaluating expressions within a `param` instance. Below is an overview of its functionality:

```python
def eval(self, s="", protection=False):
    """
        Eval method for structure such as MS.alias

            s = p.eval() or s = p.eval(string)

            where :
                p is a param object
                s is a structure with evaluated fields
                string is only used to determine whether definitions have been forgotten

    """
    # Evaluate all DEFINITIONS
    tmp = struct()
    for key, value in self.items():
        if isinstance(value, str):
            # Process the template string
            valuesafe = Param.process_template(value)
            
            # Attempt to format the string with the current context
            try:
                resstr = tmp.format(valuesafe, raiseerror=False)
            except (AttributeError, NameError) as nameerr:
                if self._returnerror:
                    strnameerr = str(nameerr).replace("'", "")
                    tmp.setattr(key, f'< undef {self._ftype} "${strnameerr}" >')
                else:
                    tmp.setattr(key, value)  # Retain original value
            except (SyntaxError, TypeError, ValueError) as commonerr:
                tmp.setattr(key, f"ERROR < {commonerr} >")
            except (IndexError, AttributeError):
                try:
                    resstr = Param.safe_fstring(valuesafe, tmp.__dict__)
                except Exception as fstrerr:
                    tmp.setattr(key, f"Index Error < {fstrerr} >")
                else:
                    try:
                        evaluator = SafeEvaluator(tmp.__dict__)
                        reseval = evaluator.evaluate(resstr)
                    except Exception as othererr:
                        tmp.setattr(key, f"Index Error in ${{}}: < {othererr} >")
                    else:
                        tmp.setattr(key, reseval)
        elif isinstance(value, (int, float, complex, list, np.ndarray)):  # Adjust as per your `_numeric_types`
            tmp.setattr(key, value)
        else:
            print(f'unable to interpret the "{key}" of type {type(value)}')
    return tmp
```

**Workflow Explanation:**

1. **Template Processing**:
   - **Stripping Whitespace**: Removes leading and trailing whitespace from the expression.
   - **Removing Comments**: Eliminates any comments denoted by `#`, unless `#` is the first character.
   - **Operator Replacement**: Replaces `^` with `**` to align with Python's exponentiation syntax.

2. **String Formatting**:
   - **Within `${...}`**:
     - **Complex Expressions**: Supports matrix operations, indexing, and slicing.
     - **Evaluation**: Uses the `safe_fstring()` method to safely evaluate expressions without `eval`.
   - **Outside `${...}`**:
     - **Scalar Expressions**: Allows for simple mathematical computations.
     - **Direct Evaluation**: Evaluates expressions directly if they lead to acceptable scalar results.

3. **Expression Evaluation**:
   - **Using `safe_fstring()`**:
     - **Purpose**: Safely evaluates expressions within `${...}` placeholders.
     - **Mechanism**: Parses and evaluates the expression using the `SafeEvaluator` class.
   - **Using `SafeEvaluator`**:
     - **Functionality**: Handles supported functions, operators, and ensures that only safe operations are performed.
     - **Error Handling**: Raises appropriate errors (`AttributeError`, `ValueError`, etc.) for undefined variables or unsupported operations.

4. **Result Assignment**:
   - **Successful Evaluation**: Assigns the evaluated result back to the respective key in a temporary `struct` instance.
   - **Error Handling**: Assigns error messages or retains original values based on the nature of the error and the `_returnerror` flag.

## Important Considerations

- **Mathematical Expressions**:
  - **Within `${...}`**: Supports complex operations, including matrix multiplication (`@`), transposition (`.T`), indexing, and slicing.
  - **Outside `${...}`**: Primarily supports scalar expressions. While mathematical expressions outside `${...}` are evaluated if they yield acceptable scalar results, they are limited compared to those within `${...}`.

- **Numerical Precision**:
  - **Dynamic Text Expressions**: Embedding numerical results within text expressions may lead to a loss of numerical precision due to string conversion. Users should be aware of this when designing their expressions.

- **Error Handling**:
  - **Evaluation Halts on Error**: The evaluation process stops upon encountering an error, with the context determining the final result.
  - **Context-Driven Results**: Ensures that the final outcome is based on the provided context, enhancing reliability and predictability.

- **Function Support**:
  - **Comprehensive Function Set**: Supports a wide range of mathematical and random functions, enabling diverse computational needs.
  - **Function Accessibility**: Functions can be used seamlessly within `${...}` placeholders and string expressions.

- **Security**:
  - **No Use of `eval`**: By avoiding Python's `eval`, the system mitigates potential security vulnerabilities associated with executing arbitrary code.
  - **Safe Parsing**: The `SafeEvaluator` class ensures that only supported and safe operations are performed during expression evaluation.

- **Data Types**:
  - **Type Preservation**: Mathematical expressions retain their original data types (e.g., float, numpy.ndarray), allowing for accurate computations and further mathematical operations.
  - **Serialization**: Utilizes `format_array()` and `serialize_result()` to convert NumPy arrays and other complex data types into readable string formats for display purposes.

## Conclusion

The enhanced `param` class offers a robust and secure mechanism for managing and evaluating both scalar and complex mathematical expressions within your application's parameters. By leveraging the `param.safe_fstring()` method and utilizing `${...}` placeholders, users can perform dynamic calculations seamlessly while maintaining system security. This approach not only simplifies the syntax but also ensures that mathematical computations are handled efficiently and safely.

**Note**: Always ensure that the context contains all necessary variables and that expressions are syntactically correct to facilitate smooth evaluations. Users should also be mindful of numerical precision when embedding results within text expressions.



$2025-01-19$