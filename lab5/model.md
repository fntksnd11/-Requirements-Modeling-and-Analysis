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

