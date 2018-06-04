# Peak Power Leasing Prototyp

API und Systemdesign für einen Prototyp des Ski-Verleih-Systems "Peak Power Leasing".

Die GraphQL Schnittstelle ist unter `https://ppl-[team].herokuapp.com/graphql` zu finden.

## Komponenten

| Komponente | Heroku | Postgres-DB | Email-Versand
|---|:---:|:---:|:---:|
|[Client](https://github.com/ob-vss-ss18/ppl-core/wiki/Client)|-|-|-|
|[Auth](https://github.com/ob-vss-ss18/ppl-core/wiki/Auth)|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:|
|[Stock](https://github.com/ob-vss-ss18/ppl-core/wiki/Stock)|:ballot_box_with_check:|:ballot_box_with_check:|-|
|[Customer](https://github.com/ob-vss-ss18/ppl-core/wiki/Customer)|:ballot_box_with_check:|:ballot_box_with_check:|-|
|[PriceCalculator](https://github.com/ob-vss-ss18/ppl-core/wiki/PriceCalculator)|:ballot_box_with_check:|-|-|
|[Reservation](https://github.com/ob-vss-ss18/ppl-core/wiki/Reservation)|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:|
|[BillingMailing](https://github.com/ob-vss-ss18/ppl-core/wiki/BillingMailing)|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:|
|[Leasing](https://github.com/ob-vss-ss18/ppl-core/wiki/Leasing)|:ballot_box_with_check:|:ballot_box_with_check:|-|

## Authentifizierung

Die Authentifizierung im System erfolgt über User-Objekte. Diese enthalten die E-Mail des Users, einen Api-Token sowie die Rolle des Users. Diese User-Objekte können beim Auth-Service auf Gültigkeit überprüft werden (siehe Auth).