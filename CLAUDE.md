# CLAUDE.md - Expression Parser

## Project Overview

This is an **Expression Parser** library for parsing and manipulating targeting expressions, specifically designed for day-of-week and hour-based scheduling constraints. The project uses ANTLR4 for grammar-based parsing and provides bidirectional conversion between string expressions and Java objects.

**Primary Use Case**: Parsing scheduling or targeting expressions for ad delivery or similar time-based filtering systems.

**Example Expression**:
```
[Day of Week] IN ("Mon", "Wed", "Fri", "Sun") AND [View Hour] IN ("4", "5", "6", "7", "8", "16", "17", "18", "19", "20")
```

## Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Language | Java | 8 (target) |
| Parser Framework | ANTLR4 | 4.5.2 |
| Build Tool | Maven | 3.x |
| Testing | JUnit | 4.10 |
| Assertions | Hamcrest | 1.1 |
| Utilities | Apache Commons Lang | 2.1 |

## Project Structure

```
expressionparser/
├── pom.xml                              # Maven build configuration
├── CLAUDE.md                            # This file
└── src/
    ├── main/
    │   ├── antlr4/
    │   │   └── Grammar.g4               # ANTLR4 grammar definition
    │   └── java/org/example/expression/
    │       ├── Main.java                # Entry point / demo
    │       ├── antlr/                   # ANTLR generated classes
    │       │   ├── GrammarLexer.java    # (generated)
    │       │   ├── GrammarParser.java   # (generated)
    │       │   ├── GrammarListener.java # (generated)
    │       │   ├── GrammarBaseListener.java
    │       │   └── ExceptionThrowingErrorHandler.java
    │       ├── model/                   # Data models
    │       │   ├── TargetingExpression.java
    │       │   ├── DayPart.java
    │       │   └── enums/
    │       │       ├── DayOfWeek.java
    │       │       ├── ExpressionOperator.java
    │       │       └── ExpressionToken.java
    │       ├── parser/                  # Parsing logic
    │       │   ├── ExpressionParser.java
    │       │   └── ExpressionListener.java
    │       └── writer/                  # Serialization
    │           └── ExpressionWriter.java
    └── test/
        └── java/org/example/expression/
            ├── antlr/
            │   └── GrammarLexerTest.java
            ├── parser/
            │   └── ExpressionParserTest.java
            └── writer/
                └── ExpressionWriterTest.java
```

## Build Commands

```bash
# Compile (generates ANTLR classes from Grammar.g4)
mvn clean compile

# Run tests
mvn test

# Package as JAR
mvn package

# Full build cycle
mvn clean install
```

## Key Components

### Grammar Definition (`src/main/antlr4/Grammar.g4`)

The ANTLR4 grammar defines the expression syntax:

- **Logical Operators**: `AND`, `OR`, `NOT`
- **Comparison Operators**: `=`, `!=`, `>`, `<`, `>=`, `<=`
- **List Operators**: `IN`, `NOT_IN`, `BETWEEN`, `NOT_BETWEEN`, `CONTAINS`, `NOT_CONTAINS`
- **Existence Operators**: `EXISTS`, `NOT_EXISTS`
- **Structure**: `KEY [OPERATOR] VALUE(s)` where KEY is `[bracketed text]` and VALUE is `"quoted text"`

### Parser (`ExpressionParser.java`)

Converts expression strings to `TargetingExpression` objects. Currently uses string splitting rather than full ANTLR tree traversal.

### Writer (`ExpressionWriter.java`)

Serializes `TargetingExpression` objects back to expression string format.

### Models

- **`TargetingExpression`**: Root model containing a `DayPart`
- **`DayPart`**: Holds arrays of `DayOfWeek[]` and `Integer[]` hours
- **`DayOfWeek`**: Enum with values `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun`

## Code Conventions

### Naming

- **Packages**: `org.example.expression.*` (module-based organization)
- **Classes**: PascalCase (e.g., `ExpressionParser`)
- **Methods**: camelCase (e.g., `parseExpression`)
- **Constants/Enums**: UPPERCASE_WITH_UNDERSCORES for tokens, PascalCase for enum values
- **Test Classes**: `[Class]Test` suffix

### Patterns Used

- **Listener Pattern**: `ExpressionListener` extends `GrammarBaseListener` for parse tree traversal
- **Builder Pattern**: Uses Apache Commons `EqualsBuilder`/`HashCodeBuilder` for model classes
- **Plain Java Objects**: Models use standard getters/setters with `equals`/`hashCode`/`toString`

### Style Guidelines

- Java 8 language features are available
- Use Apache Commons Lang for `equals()`/`hashCode()` in model classes
- Tests use JUnit 4 with Hamcrest matchers (`assertThat`, `is()`)
- Author comments: `/** Created by [author] on [date]. */`

## Testing

Tests are located in `src/test/java/org/example/expression/`:

- **`GrammarLexerTest`**: Parameterized tests for valid/invalid expression validation
- **`ExpressionParserTest`**: Tests parsing from string to `TargetingExpression`
- **`ExpressionWriterTest`**: Tests serialization from `TargetingExpression` to string

Run tests with:
```bash
mvn test
```

## Development Workflow

1. **Modify Grammar** (if needed): Edit `src/main/antlr4/Grammar.g4`
2. **Regenerate Parser**: Run `mvn compile` (ANTLR plugin auto-generates lexer/parser)
3. **Implement Logic**: Update parser/writer classes in their respective packages
4. **Add Tests**: Create corresponding test classes following existing patterns
5. **Verify**: Run `mvn test` to ensure all tests pass

## Important Notes for AI Assistants

1. **ANTLR Generated Files**: Files in `src/main/java/org/example/expression/antlr/` marked as "generated" are auto-generated by Maven. Edit `Grammar.g4` instead.

2. **Grammar Changes**: After modifying `Grammar.g4`, always run `mvn compile` to regenerate the parser classes.

3. **Model Equality**: Model classes use Apache Commons `EqualsBuilder` and `HashCodeBuilder` - maintain this pattern.

4. **Test Coverage**: When adding new functionality, add corresponding tests following existing patterns in the test directory.

5. **Expression Format**: The standard expression format is:
   ```
   [Key Name] OPERATOR ("value1", "value2", ...)
   ```
   Keys are bracket-enclosed, values are quote-enclosed.

6. **Current Limitations**: The `ExpressionParser` currently uses naive string splitting and only supports `DayOfWeek` and `ViewHour` targeting. The full ANTLR listener-based parsing is available but not fully utilized.

## Dependencies

From `pom.xml`:
- `org.antlr:antlr4-runtime:4.5.2` - ANTLR runtime
- `commons-lang:commons-lang:2.1` - Apache Commons utilities
- `junit:junit:4.10` (test) - Unit testing
- `org.hamcrest:hamcrest-core:1.1` (test) - Matcher assertions
