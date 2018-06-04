Erstellt Rechnungen als PDF und verschickt diese der Mail, speichert diese und bietet API zur Abfrage an. Hier wird keine Berechnung duchgeführt, diese geschieht in ppl-pricecalculator.

TODO:

```graphql
type Invoice {

}

type Query {
  invoices(user: User, cid: Int): [Invoice]
}

type Mutation {
  createInvoice(user: User!, invoice: Invoice!): Boolean
}

```