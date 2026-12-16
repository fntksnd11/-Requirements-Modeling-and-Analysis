## 1. Намір і межі
Треба описати архітектурну декомпозицію UC-02 `Checkout Order` платформи Steam. Межа системи охоплює Steam Client UI, Checkout API, прикладні сервіси, адаптерний сервіс оплати, Data Access та локальну базу даних. `Gamer` і `Payment Gateway` розташовані поза межею роботи головного сервісуSteam (уяви) .

## 2. Компоненти
- **Steam Client UI** — такий компонент який збирає `cartId`, викликає checkout API та показує результат Gamer.Важливе уточненя,не передає `userId` як повністю довірене поле.
- **Checkout API** — вхідна точка Backend; приймає checkout-запит, визначає особу користувача  з автентифікованого серверного запиту(request principal) і викликає OrderService.
- **OrderService** — відповідає за бізнес-логіку оформлення замовлення (UC-02): перевірки, створення `ORDER`/`ORDER_ITEM`, запит оплати, керування транзакцією завершення та скасування. Є власником так координатором транзакційного сценарію.
- **CatalogService** — надає дані `APP`, зокрема `app_type` і `parent_game_id`.
- **LibraryService** — перевіряє володіння базовою грою/товаром та додає придбані позиції до `USER_LIBRARY`.
- **Payment Gateway Adapter** — такий ось компонент який забезпечує взаємодію з зовнішньою платіжною системою ,посередник але не сам шлюз.
- **Data Access** — `AppRepository`, `OrderRepository`, `OrderItemRepository`, `UserLibraryRepository`; ізолюють SQL/ORM доступ через спільний `CheckoutDataStore`.
- **CheckoutUnitOfWork** — реалізує фаткичну одиницю роботи `IUnitOfWork` (`begin`, `commit`, `rollback`) над тією самою request-scoped persistence session, яка прив'язана до конкретного запиту і її юзають репозиторії.
- **Steam Checkout Database** — зберігає `APP`, `ORDER`, `ORDER_ITEM`, `USER_LIBRARY` та інші сутності ER-моделі, які не деталізуються цим UC.

## 3. Provided / required interfaces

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
Для забезпечення цілоності всіх наших даних при обробці змолень ,`OrderService` керує локальною ACID-транзакцією через required-інтерфейс `IUnitOfWork`, який надає `CheckoutUnitOfWork`. Після `paymentSuccess`:
1. `OrderService` викликає і розпочинає транзацкію  `IUnitOfWork.begin()`.
2. Запускає дві незалежні логічні гілки fork/join, як у `lab3/model_main.md` та `lab4/model.md`: оновлення `ORDER` до `Completed` через `OrderRepository` і додавання придбаних позицій до `USER_LIBRARY` через `LibraryService`/`UserLibraryRepository`.
3. Очікує завершення обох гілок (join). Лише після успішного завершення обох викликає `commit()`; у разі будь-якої помилки в одній з гілок, вся транзакція буде відкинута `(rollback())`.

## 5. Узгодження з попередніми моделями
- `APP.app_type`, `APP.parent_game_id` → CatalogService / `IAppRepository`.
- `USER_LIBRARY` → LibraryService / `IUserLibraryRepository`.
- `ORDER.status`, `ORDER.user_id`, `ORDER.total_amount` → OrderService / `IOrderRepository`.
- `ORDER_ITEM.order_id`, `app_id`, `price_at_purchase` → OrderService / `IOrderItemRepository`.
- `submitOrder`, `getAppDetails`, `validateOwnership`, `processPayment`, `paymentSuccess`, `paymentFailed`, `paymentTimeoutError` → контракти й компоненти, що відображають повідомлення лабочки3.
- ACID-вимога для локального завершення операції `ORDER` + `USER_LIBRARY` реалізована через `IUnitOfWork`, потрібний OrderService.

## 6. Результати UC-02
UC-02 охоплює чотири основні сценарії розвитку подій: успішне завершення покупки, відхилення на етапі формування замовлення (через наявність дубліката або відсутність необхідної базової гри для DLC), відхилення платежу з боку платіжного шлюзу, або ж повна відсутність реакції від шлюзу. У випадку, коли шлюз не відповідає, передбачено два послідовні періоди очікування відповіді: перший триває 30 секунд, а після нього робиться повторний запит з тим самим orderId, який також має свій часовий ліміт. Важливо зазначити, що це один сценарій, який включає два послідовні таймаути, а не окремий п'ятий результат. Після другого невдалого очікування відповіді, статус замовлення буде змінено на Cancelled, і буде зареєстровано помилку paymentTimeoutError.

## 7. Зовнішні інтеграції та виключення
- **Payment Gateway** — єдина зовнішня ізольована інтеграція, яка була додана в моделях UC-02.
- **SMS/Email** — не додаються: бо вони не створені в попередніх моделях.
- **OAuth/External Identity** — не додається: `NFR-SEC-01` щодо `password_hash` і TLS не потребує явного підтвердженя зовнішнього Identity Provider. Джерело `userId` описане як таке припущення про вже автентифікований серверний principal.
- `CART` не є сутністю лаби1; `cartId` має роль хідного ідентифікатор кошика, а не як нова таблиця цієї моделі.

## 8. Критерії прийняття
- AC-1: чітко розмежовано Steam Checkout і зовнішній Payment Gateway.
- AC-2: показані UI, API, сервіси, Data Access і БД.
- AC-3: кожен компонент має чіткр віизначену функціональну роль, provided/required,інші інтерфейси мають конкретні назви та призначення.
- AC-4: Payment Gateway виконує взаємодію через окремий адаптер; локальна база ізольована від інших платіжних операцій ззовні.
- AC-5: компоненти й залежності трасуються до `lab1/model.md`, `lab2/spec.md`, `model_declined.md`, `model_main.md`,`model_timeout.md`, `model_alt.md`, `lab4/model.md`.
- AC-6: фактично виключені інтеграції SMS/Email/OAuth,бо вони  не підтверджені попередніми моделями,тому позначено як явно поза межами цієї моделі.
- AC-7: чотири сценарії UC-02 описані без плутанини між кількістю сценаріїв і кількістю таймаутів у сценарії 4.
