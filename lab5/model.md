# Lab 5: UML Component Diagram — Steam Checkout Order


```plantuml
@startuml
' Steam Digital Store — UC-02 Checkout Order
' Source of truth: this PlantUML block. Render this block to SVG/PNG.
title Steam Digital Store — UML Component Diagram (UC-02 Checkout Order)
left to right direction
skinparam componentStyle uml2
skinparam packageStyle rectangle
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam linetype ortho
skinparam ArrowColor #475569
skinparam ComponentBorderColor #334155
skinparam ComponentBackgroundColor #F8FAFC
skinparam InterfaceBorderColor #0F766E
skinparam InterfaceBackgroundColor #ECFDF5
skinparam DatabaseBorderColor #334155

actor "Gamer" as Gamer

package "Steam Digital Store — SYSTEM BOUNDARY" as Steam {
  component "Steam Client UI" as UI
  component "Checkout API" as API
  component "OrderService" as OrderSvc
  component "CatalogService" as CatalogSvc
  component "LibraryService" as LibrarySvc
  component "Payment Gateway Adapter" as PaymentAdapter

  package "Data Access Layer" as DAL {
    component "AppRepository" as AppRepo
    component "OrderRepository" as OrderRepo
    component "OrderItemRepository" as ItemRepo
    component "UserLibraryRepository" as LibraryRepo
    component "CheckoutDataStore" as DataStore
    component "CheckoutUnitOfWork" as UoW
  }
  database "Steam Checkout Database" as DB

  ' Required interfaces use socket notation (-l-(); provided interfaces use lollipop notation (-()).
  UI -l-( "ICheckoutAPI"
  API -() "ICheckoutAPI"
  API -l-( "IOrderUseCases"
  OrderSvc -() "IOrderUseCases"

  OrderSvc -l-( "ICatalogQuery"
  CatalogSvc -() "ICatalogQuery"
  OrderSvc -l-( "ILibraryOwnership"
  OrderSvc -l-( "ILibraryGrant"
  LibrarySvc -() "ILibraryOwnership"
  LibrarySvc -() "ILibraryGrant"

  CatalogSvc -l-( "IAppRepository"
  AppRepo -() "IAppRepository"
  OrderSvc -l-( "IOrderRepository"
  OrderRepo -() "IOrderRepository"
  OrderSvc -l-( "IOrderItemRepository"
  ItemRepo -() "IOrderItemRepository"
  LibrarySvc -l-( "IUserLibraryRepository"
  LibraryRepo -() "IUserLibraryRepository"

  ' Shared persistence abstraction for all repositories and UoW
  AppRepo -l-( "ICheckoutDataStore"
  OrderRepo -l-( "ICheckoutDataStore"
  ItemRepo -l-( "ICheckoutDataStore"
  LibraryRepo -l-( "ICheckoutDataStore"
  UoW -l-( "ICheckoutDataStore"
  DataStore -() "ICheckoutDataStore"
  DataStore -l-( "IDatabaseConnection"
  DB -() "IDatabaseConnection"

  ' Transaction lifecycle is explicitly owned by OrderService
  OrderSvc -l-( "IUnitOfWork"
  UoW -() "IUnitOfWork"

  OrderSvc -l-( "IPaymentPort"
  PaymentAdapter -() "IPaymentPort"
}

cloud "Payment Gateway\n(external system)" as PG
PaymentAdapter -l-( "IPaymentProvider"
PG -() "IPaymentProvider"

Gamer --> UI : checkout interaction

note bottom of OrderSvc
  OrderService owns the local transaction lifecycle through IUnitOfWork.
  After paymentSuccess, fork the ORDER update and USER_LIBRARY grant; join
  only after both logical branches complete, then commit (or rollback).
  Both repositories use one request-scoped transaction context. The persistence
  adapter may serialize DB commands when its ORM/session is not concurrency-safe.
  External payment is completed before this local ACID transaction.
end note

note bottom of API
  userId is resolved from the authenticated server-side
  request principal; it is not accepted from the UI payload.
end note

legend right
  |= UML interface notation |= Meaning |
  | circle / lollipop | Provided interface |
  | socket / half-circle | Required interface |
endlegend
@enduml
```

## Контракти інтерфейсів

| Інтерфейс | Provided by | Required by | Основна операція / призначення |
|---|---|---|---|
| `ICheckoutAPI` | Checkout API | Steam Client UI | `submitOrder(cartId)`; `userId` отримується з автентифікованого серверного principal. |
| `IOrderUseCases` | OrderService | Checkout API | `checkout(userId, cartId)` — координація UC-02. |
| `ICatalogQuery` | CatalogService | OrderService | `getAppDetails(appId)`; повертає `app_type`, `parent_game_id`. |
| `ILibraryOwnership` | LibraryService | OrderService | `validateOwnership(userId, appId/parentGameId)`. |
| `ILibraryGrant` | LibraryService | OrderService | `addToLibrary(userId, appId)` після успішної оплати. |
| `IAppRepository` | AppRepository | CatalogService | Читання `APP` за `appId`. |
| `IOrderRepository` | OrderRepository | OrderService | Створення та оновлення `ORDER`. |
| `IOrderItemRepository` | OrderItemRepository | OrderService | Створення `ORDER_ITEM` з `price_at_purchase`. |
| `IUserLibraryRepository` | UserLibraryRepository | LibraryService | Перевірка та додавання `USER_LIBRARY`. |
| `ICheckoutDataStore` | CheckoutDataStore | Усі репозиторії та CheckoutUnitOfWork | Спільна request-scoped persistence session; локальні операції з БД. |
| `IUnitOfWork` | CheckoutUnitOfWork | OrderService | `begin()`, `commit()`, `rollback()`; керує локальною ACID-транзакцією. |
| `IDatabaseConnection` | Steam Checkout Database | CheckoutDataStore | Низькорівневе з’єднання з локальною БД. |
| `IPaymentPort` | Payment Gateway Adapter | OrderService | Внутрішній контракт оплати, незалежний від провайдера. |
| `IPaymentProvider` | Payment Gateway (зовнішній) | Payment Gateway Adapter | Зовнішній `processPayment(orderId, amount)`. |

## Власник транзакційної межі

`OrderService` є **єдиним власником життєвого циклу** локальної транзакції. Після отримання `paymentSuccess` він викликає `IUnitOfWork.begin()`, змінює `ORDER.status` на `Completed`, викликає `LibraryService.addToLibrary(...)` (який записує `USER_LIBRARY` через свій репозиторій у ту саму request-scoped persistence session), а потім викликає `commit()`. Якщо будь-який локальний крок завершується помилкою — `rollback()`. `CheckoutUnitOfWork` реалізує механізм транзакції, але не вирішує бізнес-логіку й не є її оркестратором.
Зовнішній платіжний виклик не входить до локальної ACID-транзакції: платіж виконується раніше, а локальна транзакція охоплює тільки узгоджене завершення `ORDER` та видачу `USER_LIBRARY`. Це усуває хибне враження, що БД-транзакція може атомарно охопити зовнішній платіжний шлюз.

- **Перша версія:** www.plantuml.com/plantuml/png/JStFIiD040Rm-px5HqujMBnxa58Y8ISBfIVnCDqTu-9kjinEg4LyToSb1M_pvpVVRAkIw9IJI_oXq0A9mwSYH66liOoEl1P1Hvd5dSb_qS1e3igKqSOXAYKSJ7237mUy7VjtKCMndvkTUHx3RRBKDWwaTA9gCUrIDJDeTmvsXytc-OxnX3gTSjHN2ImhJw9zM3lSzxErEsF251ul4fNTh_EfJ07DoxUoZ9ImfslcKT6HyeMkjs_xplqBiTP2pb8yrxhmLPcVzk41bCiqwjfjJKyv_G40
- **Друга версія:** //www.plantuml.com/plantuml/png/XPRTRXkt4iVlzoa6FXUnSQ0aJUAaTT4YicGB0fnObQ860GeK57TM8aoHMtBMpg8kqAi-GD4dp9EKv78LXbYdDoljp6_-vCmEFrvROeQQlImUmOgGxM4gjeAOT6_Q87pwynzOJqPFdy5aX_n6DmJNfaJZSTqOZg0h8DFGxWne9omi95EqVdC56wdvpMDOed9uvmic80shdsTF5czdZmiI9F71WRtCHEzhhL2HyxEjSTpnq7nE2eaLUMqZjZk2KXZa9BGgx8rGDVE1l9TQKIiHNDBF4c_D-0tROkVpmKnj9IQ0tR5ItmcrXOf9ctfAh5WZwHr-fB4KMxNtq-NkWIQXf518ROsW3UrquXWRe-ycMce3_tlnwlJqvNU9yv3_kVPvHkpvynVVd9uEOYwDhT6DAYDw-Utb-7AIe7C_hufn_4BnwUMhboyl1h5SyM9oERrC1vyoOXjcSMYA1UFaNezcR8_c29Y5yAyeOhtXwA6ll_gmUdVn1iwlrs-du-M74DknlnVm-MFs0XCf_Djwxa7tyoLpw9Rn8W3kDoD26wtGt0gEWUWCjpmJOiIatgPWRyhHAx4npBGfsfjoTC7Qq3GpHdZ7MXYNhAPOh-YBfi857ahd2mzZpj4wQTR6WEduAfJeYn76TRt4Mbj1shG1YvOS36bdQ6yRXkU4-ooWD-NysgA9DSWYeZKDoh-TppQqHmWul3s4hvMWw-gzDZTTH-ZtWInZi_Pzq-Dz5qVrSmV_uOlz21P6tueIIn3zah1d8BMKejOrA4tCRpHmF3e-EId0jHwCvEWOZkQzTEWvxt9_m56PApfYK2YfgzE4MRHTMD-98JOdYXI86h4ZVshGj9r4j4IH71cGYD_Z-awXiJjHUva7gPbXYZeYMk90GqA3KAfJPFFjXieQs8yLJLuZ1uPIoZexoIXHoQ51dRpfevQtPL8PboKV1OTNHLhEH7KOxZfrjMC6IwZHM6495KTW6qk6yT2XbJR0f0JJnmcqm5JfrqPQpjX4-RBB2_PrpYV-TInFyEkad-H_48TNNwf1B8LwiNxTJxHI60eLrSwzp20Go_tEC6LZRQMeaBTS8WWB-B6MWWkIBMZNzoLiMaZFbu6cIdUhc6qSFl4ChVLuF2oqeH2PdHTU9ACAjwzngPiIydFd5tMC7rsGOX9iQmdt9zqHD2iorMpmReSqVWABMHmoznL5EFbXDFhHxv5dmEFd2VjgxD6YK9eGDff8xq5NwIcSLj3NrGBj4AJcJ08DVOep5xJ1hL3mwQ-_eQbBHWZNo-d54luFGbaq1ElLnVBNg_dvqbqn0iRrVY_eYT5IRfYxmJgDPRfUh5zZOMJhqW63lpLeQMIvhhEbPz5QePLNkEYhMiU22nkEB8dakmCh7JI5ZUcC9_DfafFJG5M2BqrUe7YHQIoQUUbb3LejRvrgPHpWvyaQzrGaEFE3EV0MpSYA4Wlefm-r4OgBcidlGVZP-R60SOurfLBhkSz0QbQcCvAuzI_Xvkqqxty8D_V3QNau8htd3JBbxz3t7WGkZ5yoJpuVf_S3nss4hUOtI0xUCLcDOkWzB5qAmWpm9RCxPownHbMYugsplTNaQrNwhcPWcuqbGGsXtniJWLeRiax61NR95Q_TezdBVm40
