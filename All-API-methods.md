### Methods

#### Constructor

- **`constructor()`**: Initializes an instance of the `QueryBuilder` class.

#### Condition Building Methods

- **`equals(property: string, value: string | number | boolean): QueryBuilder`**: Adds an equals condition to the query.
  
- **`notEquals(property: string, value: string | number | boolean): QueryBuilder`**: Adds a not equals condition to the query.

- **`greaterThan(property: string, value: string | number): QueryBuilder`**: Adds a greater than condition to the query.

- **`lessThan(property: string, value: string | number): QueryBuilder`**: Adds a less than condition to the query.

- **`greaterThanOrEqual(property: string, value: string | number): QueryBuilder`**: Adds a greater than or equal to condition to the query.

- **`lessThanOrEqual(property: string, value: string | number): QueryBuilder`**: Adds a less than or equal to condition to the query.

- **`startsWith(property: string, value: string): QueryBuilder`**: Adds a starts with condition to the query.

- **`doesNotStartWith(property: string, value: string): QueryBuilder`**: Adds a does not start with condition to the query.

- **`endsWith(property: string, value: string): QueryBuilder`**: Adds an ends with condition to the query.

- **`doesNotEndWith(property: string, value: string | number): QueryBuilder`**: Adds a does not end with condition to the query.

- **`contains(property: string, value: string): QueryBuilder`**: Adds a contains condition to the query.

- **`doesNotContain(property: string, value: string): QueryBuilder`**: Adds a does not contain condition to the query.

- **`soundsLike(property: string, value: string): QueryBuilder`**: Adds a sounds like condition to the query.

- **`doesNotSoundLike(property: string, value: string | number): QueryBuilder`**: Adds a does not sound like condition to the query.

- **`has(property: string, value: string): QueryBuilder`**: Adds a has condition to the query.

- **`doesNotHave(property: string, value: string): QueryBuilder`**: Adds a does not have condition to the query.

- **`in(property: string, values: (string | number)[]): QueryBuilder`**: Adds an in condition to the query.

- **`equalsCaseInsensitive(property: string, value: string | number): QueryBuilder`**: Adds a case-insensitive equals condition to the query.

- **`notEqualsCaseInsensitive(property: string, value: string | number): QueryBuilder`**: Adds a case-insensitive not equals condition to the query.

- **`startsWithCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive starts with condition to the query.

- **`doesNotStartWithCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive does not start with condition to the query.

- **`endsWithCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive ends with condition to the query.

- **`doesNotEndWithCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive does not end with condition to the query.

- **`containsCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive contains condition to the query.

- **`doesNotContainCaseInsensitive(property: string, value: string): QueryBuilder`**: Adds a case-insensitive does not contain condition to the query.

- **`hasCaseInsensitive(property: string, value: string | number): QueryBuilder`**: Adds a case-insensitive has condition to the query.

- **`doesNotHaveCaseInsensitive(property: string, value: string | number): QueryBuilder`**: Adds a case-insensitive does not have condition to the query.

- **`inCaseInsensitive(property: string, values: (string | number)[]): QueryBuilder`**: Adds a case-insensitive in condition to the query.

#### Logical Connector Methods

- **`and(): this`**: Adds an "AND" logical connector to the query.

- **`or(): this`**: Adds an "OR" logical connector to the query.

#### Parentheses Methods

- **`openParen(): this`**: Opens a parentheses block in the query.

- **`closeParen(): this`**: Closes a parentheses block in the query.

#### Count Methods

- **`countGreaterThan(property: string, value: number): QueryBuilder`**: Adds a count greater than condition to the query.

- **`countLessThan(property: string, value: number): QueryBuilder`**: Adds a count less than condition to the query.

- **`countGreaterThanOrEqual(property: string, value: number): QueryBuilder`**: Adds a count greater than or equal to condition to the query.

- **`countLessThanOrEqual(property: string, value: number): QueryBuilder`**: Adds a count less than or equal to condition to the query.

- **`equalsCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count equals condition to the query.

- **`notEqualsCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count not equals condition to the query.

- **`greaterThanCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count greater than condition to the query.

- **`lessThanCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count less than condition to the query.

- **`greaterThanOrEqualCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count greater than or equal to condition to the query.

- **`lessThanOrEqualCaseCount(property: string, value: number): QueryBuilder`**: Adds a case-sensitive count less than or equal to condition to the query.

#### Build Method

- **`build(): string`**: Constructs and returns the final query string.

### Example Usage

```typescript
const query = new QueryBuilder()
    .equals('name', 'John')
    .and()
    .greaterThan('age', 25)
    .or()
    .contains('address', 'Street')
    .build();
```

This example creates a query that finds records where the name is 'John' and age is greater than 25, or the address contains the word 'Street'.