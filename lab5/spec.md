## 1. Намір і межі
Описати архітектурну декомпозицію UC-02 `Checkout Order` платформи Steam. Межа системи охоплює клієнтський UI, API/Backend, прикладні сервіси, Data Access та локальну БД. `Gamer` і `Payment Gateway` розташовані поза межею. Модель стосується оформлення замовлення, а не всієї платформи Steam.

## 2. Компоненти
- **Steam Client UI** — відповдає за збір через виклик `submitOrder(cartId)` та показує результат процесу оформлення для Gamer.
- **Checkout API** — вхідна точка для роботи з  Backend`om; приймає checkout-запит і повертає результат.
- **OrderService** — координує UC-02: виконує потрбіні перевірки, створення `ORDER`/`ORDER_ITEM`, ініціює процес оплати, таколж або завершую або скасовує операцію.
- **CatalogService** — надає дані `APP`, зокрема `app_type` і `parent_game_id`.
- **LibraryService** — робить перевірку наявності базової гри або длс для неї і додає придбані позиції до  `USER_LIBRARY`.
- **Data Access** — репозиторії `AppRepository`, `OrderRepository`, `OrderItemRepository`, `UserLibraryRepository`; ізолюють SQL/ORM доступ.
- **Steam Checkout Database** — зберігає оснровні сутності `APP`, `ORDER`, `ORDER_ITEM`, `USER_LIBRARY`.
- **Payment Gateway Adapter** —  Цей компонент виступає як посередник, що адаптує зовнішній контракт платіжної системи. Виходить , що це не сам платіжний провайдер, а лише його інтерфейс.
- **Payment Gateway** — зовнішня система, поза межею Steam і відповідає за обробку платежів.

## 3. Provided / required interfaces
| Інтерфейс | Provided by | Required by | Контракт / призначення |
|---|---|---|---|
| `ICheckoutAPI` | Checkout API | Steam Client UI | `submitOrder(cartId)`; повертає успіх або одну з помилок checkout/payment. |
| `IOrderUseCases` | OrderService | Checkout API | `checkout(cartId)`; координує повний UC-02. |
| `ICatalogQuery` | CatalogService | OrderService | `getAppDetails(appId)`; повертає `app_type`, `parent_game_id`. |
| `ILibraryOwnership` | LibraryService | OrderService | `validateOwnership(userId, appId)` та перевірка `parentGameId`. |
| `ILibraryGrant` | LibraryService | OrderService | `addToLibrary(userId, appId)` після підтвердження оплати. |
| `IAppRepository` | AppRepository | CatalogService | Читання `APP` за `appId`. |
| `IOrderRepository` | OrderRepository | OrderService | Створення `ORDER` зі статусом `Pending`, оновлення `Completed`/`Cancelled`. |
| `IOrderItemRepository` | OrderItemRepository | OrderService | Створення позицій із `price_at_purchase`. |
| `IUserLibraryRepository` | UserLibraryRepository | LibraryService | Перевірка та додавання записів `USER_LIBRARY`. |
| `ICheckoutDataStore` | Database | усі репозиторії | Локальні операції читання/запису та транзакція ACID. |
| `IPaymentProvider` | Payment Gateway (зовнішній) | Payment Gateway Adapter | `processPayment(orderId, amount)`; результат `paymentSuccess` або `paymentFailed`; відсутність відповіді обробляється правилом `REQ-EV-07`. |
| `IPaymentPort` | Payment Gateway Adapter | OrderService | Внутрішній стабільний контракт оплати, ізольований від протоколу провайдера. |

## 4. Узгодження з попередніми моделями
- `APP.app_type`, `APP.parent_game_id` → CatalogService / `IAppRepository`.
- `USER_LIBRARY` → LibraryService / `IUserLibraryRepository`.
- `ORDER.status`, `ORDER.user_id`, `ORDER.total_amount` → OrderService / `IOrderRepository`.
- `ORDER_ITEM.order_id`, `app_id`, `price_at_purchase` → OrderService / `IOrderItemRepository`.
- `submitOrder`, `getAppDetails`, `validateOwnership`, `processPayment`, `paymentSuccess`, `paymentFailed`, `paymentTimeoutError` → контракти й компоненти, що відображають повідомлення Лаби3.
- Чотири результати UC-02 з Лаби2 та Лаб4 реалізуються в OrderService: успіх, відхилення до створення замовлення, відмова платіжного шлюзу, два таймаути.

## 5. Зовнішні інтеграції та виключення
- **Payment Gateway** — У моделях UC-02 єдина зовнішня система, з якою відбувається взаємодія,ьобто це платіжний шлюз
- **SMS/Email** — немає адже, у попередніх моделях Gamer отримує результати як відповіді ччекаути з візуальним виходои; тому не створено окремого каналу для смс і маілу (виключення).
- **OAuth/External Identity** — не додається: `NFR-SEC-01` вимагає захищеного зберігання `password_hash` , але в лабах попередні моделі не визначають зовнішнього OAuth/Identity провайдера.
- `CART` не є сутністю лабюки1; `cartId` трактується як вхідний ідентифікатор кошика, наданий UI, а не як нова таблиця цієї моделі.

## 6. Критерії прийняття
- AC-1: чітко розмежовано Steam Checkout і зовнішній Payment Gateway.
- AC-2: показані UI, API, сервіси, Data Access і БД.
- AC-3: кожен компонент має чіткр віизначену функціональну роль, provided/required,інші інтерфейси мають конкретні назви та призначення.
- AC-4: Payment Gateway виконує взаємодію через окремий адаптер; локальна база ізольована від інших платіжних операцій ззовні.
- AC-5: компоненти й залежності трасуються до `lab1/model.md`, `lab2/spec.md`, `model_declined.md`, `model_main.md`,`model_timeout.md`, `model_alt.md`, `lab4/model.md`.
- AC-6: фактично виключені інтеграції SMS/Email/OAuth,бо вони  не підтверджені попередніми моделями,тому позначено як явно поза межами цієї моделі.
