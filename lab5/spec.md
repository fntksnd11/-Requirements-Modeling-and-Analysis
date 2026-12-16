## 1. Намір і межі
Описати архітектурну декомпозицію UC-02 `Checkout Order` платформи Steam. Межа системи охоплює Steam Client UI, Checkout API, прикладні сервіси, адаптер оплати, Data Access та локальну БД. `Gamer` і `Payment Gateway` розташовані поза межею.

## 2. Компоненти
* **Steam Client UI** — отримує `cartId`, надсилає запит до checkout API та відображає результат гравцю; не передає `userId` як довірене поле.
* **Checkout API** — головний вхідний пункт бекенду; приймає запит на оформлення замовлення, визначає особу користувача з автентифікованих даних серверного запиту та передає управління `OrderService`.
* **OrderService** — координує бізнес-логіку UC-02: перевірки, створення записів `ORDER`/`ORDER_ITEM`, ініціювання оплати, а також керування транзакцією (підтвердження та скасування).
* **CatalogService** — надає дані про ігри та товари, зокрема `app_type` і `parent_game_id`.
* **LibraryService** — перевіряє наявність права власності на базову гру або товар та додає придбані позиції до `USER_LIBRARY`.
* **Payment Gateway Adapter** — посередник для взаємодії із зовнішніми платіжними системами; не є самою платіжною системою.
* **Data Access** — `AppRepository`, `OrderRepository`, `OrderItemRepository`, `UserLibraryRepository`; абстрагують прямий SQL/ORM доступ через спільний `CheckoutDataStore`.
* **CheckoutUnitOfWork** — реалізує `IUnitOfWork` (`begin`, `commit`, `rollback`) у межах тієї самої request-scoped сесії збереження даних, з якою працюють репозиторії.
* **Steam Checkout Database** — зберігає `APP`, `ORDER`, `ORDER_ITEM`, `USER_LIBRARY` та інші сутності моделі даних, деталі яких не розкриваються в межах цього опису.


## 3. Provided / required interfaces
Точні напрямки та UML-позначення наведені в `model.md`: компонент, що надає інтерфейс, має леденец (provided); компонент, який споживає інтерфейс, має розетку (required).

| Інтерфейс | Provided by | Required by | Контракт / призначення |
|---|---|---|---|
| `ICheckoutAPI` | Checkout API | Steam Client UI | `submitOrder(cartId)`; контекст користувача визначається сервером. |
| `IOrderUseCases` | OrderService | Checkout API | `checkout(userId, cartId)`. |
| `ICatalogQuery` | CatalogService | OrderService | `getAppDetails(appId)`; `app_type`, `parent_game_id`. |
| `ILibraryOwnership` | LibraryService | OrderService | `validateOwnership(userId, appId/parentGameId)`. |
| `ILibraryGrant` | LibraryService | OrderService | `addToLibrary(userId, appId)`. |
| `IAppRepository` | AppRepository | CatalogService | Читання `APP`. |
| `IOrderRepository` | OrderRepository | OrderService | Створення/оновлення `ORDER`. |
| `IOrderItemRepository` | OrderItemRepository | OrderService | Створення позицій `ORDER_ITEM`. |
| `IUserLibraryRepository` | UserLibraryRepository | LibraryService | Читання/запис `USER_LIBRARY`. |
| `ICheckoutDataStore` | CheckoutDataStore | Усі репозиторії та CheckoutUnitOfWork | Спільна сесія доступу до локального сховища. |
| `IUnitOfWork` | CheckoutUnitOfWork | OrderService | `begin/commit/rollback` локальної транзакції. |
| `IDatabaseConnection` | Steam Checkout Database | CheckoutDataStore | З’єднання з БД. |
| `IPaymentPort` | Payment Gateway Adapter | OrderService | Нормалізований платіжний контракт. |
| `IPaymentProvider` | Payment Gateway (зовнішній) | Payment Gateway Adapter | `processPayment(orderId, amount)`. |

## 4. Межа та життєвий цикл транзакції
`OrderService` керує локальною ACID-транзакцією через required-інтерфейс `IUnitOfWork`, який надає `CheckoutUnitOfWork`. Після `paymentSuccess`:
1. `OrderService` викликає `IUnitOfWork.begin()`.
2. Оновлює `ORDER` до `Completed` через `OrderRepository`.
3. Викликає `LibraryService.addToLibrary(userId, appId)`; `UserLibraryRepository` записує `USER_LIBRARY` через той самий request-scoped `CheckoutDataStore`/контекст транзакції.
4. Якщо обидві зміни успішні — `commit()`; інакше — `rollback()`.

## 5. Узгодження з попередніми моделями
- `APP.app_type`, `APP.parent_game_id` → CatalogService / `IAppRepository`.
- `USER_LIBRARY` → LibraryService / `IUserLibraryRepository`.
- `ORDER.status`, `ORDER.user_id`, `ORDER.total_amount` → OrderService / `IOrderRepository`.
- `ORDER_ITEM.order_id`, `app_id`, `price_at_purchase` → OrderService / `IOrderItemRepository`.
- `submitOrder`, `getAppDetails`, `validateOwnership`, `processPayment`, `paymentSuccess`, `paymentFailed`, `paymentTimeoutError` → контракти й компоненти, що відображають повідомлення ЛР3.
- ACID-вимога для локального завершення `ORDER` + `USER_LIBRARY` реалізована через `IUnitOfWork`, потрібний OrderService.

## 6. Результати UC-02
UC-02 має **чотири сценарії результату**: (1) успішна покупка; (2) відхилення до створення замовлення через дублікат або відсутню базову гру для DLC; (3) платіж відхилено шлюзом; (4) шлюз не відповідає. У четвертому сценарії є **два послідовні очікування відповіді**: початковий таймаут 30 секунд і один повторний запит з тим самим `orderId`, після якого відбувається другий таймаут. Після другого таймауту — `Cancelled` і `paymentTimeoutError`.

## 8. Зовнішні інтеграції та виключення
- **Payment Gateway** — єдина зовнішня інтеграція, явно присутня в моделях UC-02.
- **SMS/Email** — не додаються: у попередніх моделях окремого каналу не визначено.
- **OAuth/External Identity** — не додається: `NFR-SEC-01` щодо `password_hash` і TLS не підтверджує зовнішнього Identity Provider. Джерело `userId` описане як припущення про вже автентифікований серверний principal.
- `CART` не є сутністю ЛР1; `cartId` трактується як вхідний ідентифікатор кошика, а не як нова таблиця цієї моделі.

## 9. Критерії прийняття
- AC-1: межа Steam Checkout і зовнішній Payment Gateway чіткі.
- AC-2: UI, API, сервіси, Data Access і БД показані.
- AC-3: provided/required інтерфейси мають імена, контракти й відповідні UML-символи.
- AC-4: OrderService явно керує локальною транзакцією через IUnitOfWork; Payment Gateway не включений до неї.
- AC-5: походження `userId` зафіксоване як серверне припущення та відкрите питання.
- AC-6: чотири сценарії UC-02 описані без плутанини між кількістю сценаріїв і кількістю таймаутів у сценарії 4.
- AC-7: компоненти й залежності трасуються до `lab1/model.md`, `lab2/spec.md`, `lab3/model_*.md`, `lab4/model.md`.
