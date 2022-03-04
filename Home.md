# Development

## Naming Conventions

- When using abbreviations in CamelCase, keep the first letter capitalized and lowercase the remaining letters. For example
    - A "Keycloak OAuth Id" variable name must be written as `oAuthId`

## Branch Naming

Create a new branch using the following naming convention:

```
issue-number-feature-name
```

For example:

```
238-fix-login-page-styling
```

# Testing

## Unit Tests

### Naming Conventions

We follow the following naming convention for our test cases:
```
methodName_conditionUnderTest_expectedBehavior
```

Example:
```
isNumberEven_five_shouldReturnFalse
```

## Spotless
We use Spotless to maintain the Java/Kotlin coding style in the codebase. Run the following command to check the codebase:

```
./gradlew spotlessCheck
```

and run the following command to apply fixes to the violations:

```
./gradlew spotlessApply
```
# Code Reviews

PRs can only be merged if all of the following requirements are met:
* Require approval from at-least one reviewer 
* Require all checks in the PR templates to be completed
* Require status checks to pass before merging
* Require branches to be up to date before merging 
