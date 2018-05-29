PPL-Stock verwaltet das Inventar wie Ski, Skistöcke, ... Es speichert unten aufgeführte Attribute sowie den aktuellen Status (frei, verliehen, reserviert). Über die API sollen neuen Items angelegt oder bestehende verändert oder gelöscht werden können.

// TODO: Query und Mutations

```graphql
type Ski {
  id: Int!
  usage: [Usage]
  category: [Category]
  usertype: [Usertype]
  sex: [Sex]
  manufacturer: String!
  modell: String!
  length: Int
  bodyheight: Int
  bodyweight: Int
  color: String
  price_new: Float
  usage_state: State
  condition: Condition
  availability: Availability
}

type Stick {
  id: Int!
  usage: [Usage]
  usertype: [Usertype]
  sex: [Sex]
  manufactorer: String!
  modell: String!
  length: Int
  bodyheight: Int
  grip_kind: String
  color: String
  condition: Condition
  price_new: Float
  availability: Availability
}

enum Usage {
  RACE
  PISTE
  ALL_MOUNTAIN
  FREERIDE
  TOUR
  LANGLAUF
}

enum Category {
  TOP
  SPORT
  ALLROUND
  EINSTEIGER
  PARK_PIPE
  CLASSIC
  SKATE
}

enum Usertype {
  CHILD
  TEEN
  ADULT
}

enum Sex {
  UNI
  MALE
  FEMALE
  GIRL
  BOY
}

enum Condition {
  NEW
  USED
  DEFECT
}

enum Availability {
  AVAILABLE
  RESERVED
  LEASED
  SOLD
  DISPOSED
}

type Query { // DRAFT-VERSION
  ski(user: User!, id: Int!): Ski
  stick(user: User!, id: Int!): Stick
}

type Mutation { // DRAFT-VERSION
  createSki(user: User!, <All fields>): Boolean
  updateSki(user: User!, id: Int!, <All fields>): Boolean
  deleteSki(user: User!, id: Int!): Boolean
  createStick(user: User!, <All fields>): Boolean
  updateStick(user: User!, id: Int!, <All fields>): Boolean
  deleteStick(user: User!, id: Int!): Boolean
}

```
