PPL-Reservation stellt dem Kunden die Möglichkeit, freie Items zu reservieren sowie seine eigenen Reservierungen einzusehen. Bei einer Reservierung muss der State des Items im ppl-stock entsprechend gesetzt werden.
```graphql
type Reservation {
  id: Int!
  cid: Int!
  itemId: Int!
  date_from: String!
  date_to: String
}

type Query {
  reservations(user: User!, cid: Int): [Reservation]
}

type Mutation {
  reserve(user: User!, cid: Int, itemId: Int): Boolean
}
```