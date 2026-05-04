# Introduction to conditional statements

- Are used to control the flow of code execution based on some condition
- Conditional statements can be used at the root level of `input`, `filter` and `output` blocks

Basic syntax:

```
if EXPR {
  ...
} else if EXPR {
  ...
} else {
  ...
}
```

Example:

```
if [type] == "access" {
  ...
} else if [type] == "error" {
  ...
} else {
  ...
}
```

If we wanted to write error logs to `file`, and access logs to `elasticsearch`:

```
if [type] == "access" {
  elasticsearch {...}
} else if [type] == "error" {
  file {...}
} else {
  ...
}
```

## Available conditional operators

Equality: `==, !=, <, >, <=, >=`

- Example:
  ```
  if [headers][content_length] >= 1000 {
  ...
  }
  ```

RegExp: `=~, !~` (matches or doesn't match, respectively)

- Example:
  ```
  if [some_field] =~ /[0-9]+/ {
    # some_field only contains digits
  }
  ```

Inclusion: `in, not in`:

- Checks if a string/array contains a value or not

  ```
  if "access" in [type] {
    # It's there!
  }

  if [field1] in [field2] {
      # field2 contains field1
  }

  if [some_field] in ["one", "two", "three"] {
      # some_field is either "one", "two", or "three"
  }
  ```

Boolean: `and, or`:

- Example:

  ```
  if [type] == "access" or [type] == "error" {
    ...
  }

  if [age] >= 13 and [age] < 20 {
      # Teenager
  }
  ```

Unary: `!`

- Negates an expression

  ```
  if !([type] == "access") {
      # Might as well use !=
  }
  ```

Using parentheses:

- Example
  ```
  if ([a] == [b]) and ([b] == [c] or [c] == [d]) {
    ...
  }
  ```
