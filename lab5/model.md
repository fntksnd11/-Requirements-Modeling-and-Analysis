# Lab 5 — UML Component Diagram: Steam Checkout Order


```plantuml
@startuml
' Steam Digital Store — UC-02 Checkout Order
' Source of truth: this PlantUML block. Render this block to SVG/PNG.
title Steam Digital Store — UML Component Diagram (UC-02 Checkout Order)
top to bottom direction
skinparam componentStyle uml2
skinparam packageStyle rectangle
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam ranksep 40
skinparam nodesep 30
skinparam ArrowColor #475569
skinparam ComponentBorderColor #334155
skinparam ComponentBackgroundColor #F8FAFC
skinparam InterfaceBorderColor #0F766E
skinparam InterfaceBackgroundColor #ECFDF5
skinparam DatabaseBorderColor #334155

actor "Gamer" as Gamer

package "Steam Digital Store — SYSTEM BOUNDARY" as Steam {

  component "Steam Client UI" as UI {
    portin "user input" as UI_in
  }
  component "Checkout API" as API
  component "OrderService" as OrderSvc
  component "CatalogService" as CatalogSvc
  component "LibraryService" as LibrarySvc
  component "Payment Gateway Adapter" as PaymentAdapter {
    portout "HTTPS to gateway" as PAY_out
  }

  package "Data Access Layer" as DAL {
    component "AppRepository" as AppRepo
    component "OrderRepository" as OrderRepo
    component "OrderItemRepository" as ItemRepo
    component "UserLibraryRepository" as LibraryRepo
    component "CheckoutUnitOfWork" as UoW
    component "CheckoutDataStore" as DataStore
  }

  database "Steam Checkout Database" as DB

  ' Lollipop (provided interface) only where the provider is meant to be replaceable
  interface "ICheckoutAPI" as ICheckoutAPI
  interface "IPaymentPort" as IPaymentPort
}

interface "IPaymentProvider" as IPaymentProvider
cloud "Payment Gateway\n(external system)" as PG

' --- boundary ports ---
Gamer --> UI_in : checkout
PAY_out -( IPaymentProvider
' --- end boundary ports ---

' UI -> API (replaceable provider: interface)
UI -( ICheckoutAPI
ICheckoutAPI -- API

' API -> OrderService
API ..> OrderSvc : IOrderUseCases

' OrderService -> other services and repositories (dashed dependencies, contract name on the arrow)
OrderSvc ..> CatalogSvc : ICatalogQuery
OrderSvc ..> LibrarySvc : ILibraryOwnership,\nILibraryGrant
OrderSvc ..> OrderRepo : IOrderRepository
OrderSvc ..> ItemRepo : IOrderItemRepository
OrderSvc ..> UoW : IUnitOfWork

' OrderService -> payment adapter -> external gateway (replaceable providers: interfaces)
OrderSvc -( IPaymentPort
IPaymentPort -- PaymentAdapter
IPaymentProvider -- PG

' Services -> repositories
CatalogSvc ..> AppRepo : IAppRepository
LibrarySvc ..> LibraryRepo : IUserLibraryRepository

' Repositories and UoW -> data store -> database
AppRepo ..> DataStore : ICheckoutDataStore
OrderRepo ..> DataStore : ICheckoutDataStore
ItemRepo ..> DataStore : ICheckoutDataStore
LibraryRepo ..> DataStore : ICheckoutDataStore
UoW ..> DataStore : ICheckoutDataStore
DataStore ..> DB : IDatabaseConnection

note right of OrderSvc
  OrderService owns the local transaction through IUnitOfWork.
  After paymentSuccess: fork (update ORDER || grant to USER_LIBRARY),
  join, then commit (or rollback on any error).
  External payment is completed before this local transaction.
end note

note right of API
  userId comes from the authenticated server-side
  principal; the UI does not send it.
end note

legend right
  |= Notation |= Meaning |
  | interface -- component | Provided interface (replaceable provider) |
  | component -( interface | Required interface (socket) |
  | component ..> component : IName | Dependency on the IName contract |
endlegend
@enduml
```

## Контракти, які варто прочитати разом із діаграмою

| Контракт | Надавач | Споживач | Призначення |
|---|---|---|---|
| `ICheckoutAPI` | Checkout API | Steam Client UI | `submitOrder(cartId)` |
| `IPaymentPort` | Payment Gateway Adapter | OrderService | Внутрішній контракт ініціювання платежу |
| `IPaymentProvider` | External Payment Gateway | Payment Gateway Adapter | Контракт зовнішнього платіжного провайдера |

Решта внутрішніх викликів на цій діаграмі показана звичайними пунктирними залежностями, а не окремими UML lollipop/socket-інтерфейсами. Їхні операції та відповідальність визначені в `spec.md`.

## Пояснення архітектурних рішень
- `OrderService` координує UC-02 та керує локальною транзакцією через `CheckoutUnitOfWork`.
- `Payment Gateway Adapter` ізолює внутрішню логіку від зовнішнього API провайдера.
- Репозиторії відокремлюють сервіси від деталей зберігання.
- База даних є всередині межі системи, але поза пакетом Data Access Layer.
- `userId` отримується API із серверного автентифікованого контексту; UI не передає довірений ідентифікатор.
