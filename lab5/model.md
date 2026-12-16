# Lab 5: UML Component Diagram — Steam Checkout Order

```plantuml
@startuml
left to right direction
actor Gamer
package "Steam Digital Store" {
  [UI] as UI
  [Backend] as Backend
  database "Database" as DB
  UI --> Backend : submitOrder(cartId)
  Backend --> DB : read/write
}
cloud "External Payment Gateway" as PG
Backend --> PG : processPayment(orderId, amount)
@enduml
```

//www.plantuml.com/plantuml/png/JStFIiD040Rm-px5HqujMBnxa58Y8ISBfIVnCDqTu-9kjinEg4LyToSb1M_pvpVVRAkIw9IJI_oXq0A9mwSYH66liOoEl1P1Hvd5dSb_qS1e3igKqSOXAYKSJ7237mUy7VjtKCMndvkTUHx3RRBKDWwaTA9gCUrIDJDeTmvsXytc-OxnX3gTSjHN2ImhJw9zM3lSzxErEsF251ul4fNTh_EfJ07DoxUoZ9ImfslcKT6HyeMkjs_xplqBiTP2pb8yrxhmLPcVzk41bCiqwjfjJKyv_G40
