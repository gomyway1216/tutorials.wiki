## query returns boolean value
https://stackoverflow.com/questions/56879288/how-to-approach-a-graphql-query-that-returns-a-boolean-value

## When creating GraphQL endpoint
Error for input type
https://stackoverflow.com/questions/45806368/graphql-error-field-type-must-be-input-type-but-got
```graphQL
input CompositeDrink {
  drinkID: ID!
  included: Boolean!
}

input UpdateAvailableDrinkListInput {
  compositeDrinkList: [CompositeDrink!]!
  eventID: ID!
}
```

## GrapqQL cheatsheet
https://wehavefaces.net/graphql-shorthand-notation-cheatsheet-17cd715861b6
This is the correct way. If we do
```graphQL
type CompositeDrink {
  drinkID: ID!
  included: Boolean!
}
```
This is error. Even though it seems indirect, we always have to use input instead of type for input type.