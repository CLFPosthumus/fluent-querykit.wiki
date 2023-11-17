# Fluent QueryKit Documentation

## Overview

The **Fluent QueryKit** library provides a powerful `QueryBuilder` class for constructing dynamic queries in a readable and expressive manner. The class comes equipped with various methods for building queries, including conditions for equality, comparison, string manipulation, and more.

## QueryBuilder Class

### `QueryBuilder create`

#### `new QueryBuilder(encodeUri: boolean = true, addFilterStatement = true)`

- **Description:** Creates a new instance of the `QueryBuilder` with default or custom values.
- **Parameters:**
  - `encodeUri` (optional): A boolean flag indicating whether to encode the final query URI (default is true).
  - `addFilterStatement` (optional): A boolean flag indicating whether to include a "Filters=" statement in the initial query (default is true).
- **Examples:**
  ```javascript
  const instance = new QueryBuilder();
  const customInstance = new QueryBuilder(false, false);
  ```

### Query Building Methods

#### `countGreaterThan(property: string, value: number)`

- **Description:** Generates a query for counting items greater than a specified value.
- **Example:**
  ```javascript
  const query = queryBuilder.countGreaterThan("Property", 5).build();
  // Result: Property #> 5
  ```

#### `startsWith(property: string, value: string)`

- **Description:** Generates a query for matching the start of a string property with a specified value.
- **Example:**
  ```javascript
  const query = queryBuilder.startsWith("City", "New").build();
  // Result: City _= "New"
  ```

#### ... (Other query building methods)

## Query Combinations

### Complex Queries

#### Example: "City starts with 'New' && (Population > 1000000 || Country == 'USA')"

```javascript
const query = queryBuilder
  .startsWith("City", "New")
  .and()
  .openParen()
  .greaterThan("Population", 1000000)
  .or()
  .equals("Country", "USA")
  .closeParen()
  .build();
// Result: 'City _= "New" && (Population > 1000000 || Country == "USA" )'
```

#### ... (Other complex query examples)

## Advanced Features

### String Manipulation

#### Example: `startsWithCaseInsensitive(property: string, value: string)`

```javascript
const result = queryBuilder.startsWithCaseInsensitive("name", "John").build();
// Result: 'name _=* "John"'
```

#### ... (Other string manipulation examples)

## Query Execution

### `build()`

#### `instance.build()`

- **Description:** Builds the final query string based on the constructed conditions.
- **Example:**
  ```javascript
  const query = queryBuilder.equals("FirstName", "Jane").and().lessThan("Age", 10).build();
  // Result: 'FirstName == "Jane" && Age < 10'
  ```

### Encoding and Trimming

#### Example: `build()` with encoding and trimming

```javascript
const instance = new QueryBuilder(true);
instance['query'] = '   example query   ';
const result = instance.build();
// Result: 'example%20query'
```

#### ... (Other encoding and trimming examples)

## Additional Notes

- The `QueryBuilder` class supports various comparison operators and logical operators.
- Make sure to review the examples provided for each method to understand their usage.

Feel free to explore and leverage the capabilities of the Fluent QueryKit library for constructing dynamic and expressive queries in your applications.