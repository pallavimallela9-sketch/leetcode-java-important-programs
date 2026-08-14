# Valid Parentheses

## LeetCode Problem

**Problem Number:** 20 - Valid Parentheses

## Problem Description

Given a string containing brackets `()`, `{}`, and `[]`, determine whether the brackets are valid and correctly matched.

## Example

### Input

```text
({[]})
```

### Output

```text
True
```

## Approach

A **Stack** is used to store opening brackets.

* Push opening brackets into the stack.
* When a closing bracket is found, compare it with the top of the stack.
* If the brackets match, continue.
* If they do not match, the string is invalid.
* At the end, the stack must be empty.

## Concepts Used

* Stack
* String
* Character comparison
* Conditional statements

## Time Complexity

`O(n)`

## Space Complexity

`O(n)`

## Language

Java

## File Name

`ValidParentheses.java`

## Author

**M. Pallavi**
