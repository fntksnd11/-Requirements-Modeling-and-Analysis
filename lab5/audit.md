# Аудит компонентної моделі(Лаба 5)

## 1. Перевірка межі системи

| Елемент | Розташування | Обґрунтування |
|---|---|---|
| Steam Client UI, Checkout API, OrderService, CatalogService, LibraryService | Усередині Steam Digital Store | Реалізують UC-02 та його внутрішні контракти. |
| Payment Gateway Adapter | Усередині Steam | Перетворює внутрішній `IPaymentPort` на контракт провайдера. |
| Репозиторії, CheckoutDataStore, CheckoutUnitOfWork, Steam Checkout Database | Усередині Steam | Забезпечують локальне збереження та транзакційність сутностей UC-02. |
| Gamer | Зовнішній актор | Ініціює checkout і отримує результат. |
| Payment Gateway | Зовнішня система | Присутній у платіжному потоці попередніх моделей. |
| SMS/Email, OAuth/Identity Provider | Поза моделлю | Не підтверджені як зовнішні інтеграції UC-02. |

## 2. Трасування компонентів до попередніх моделей

| Компонент / залежність | Підстава в попередніх роботах | Реалізація в ЛР5 |
|---|---|---|
| UI → Checkout API | `lab3/model_main.md`: `submitOrder(cartId)`; актор Gamer у лабі2 | Вхід запиту та показ результату. |
| Checkout API → OrderService | Усі sequence-варіанти лаба3 | Передає userId з серверного principal та cartId до use case. |
| OrderService → CatalogService | `getAppDetails(appId)` у лаба3; тип товару в лабу4 | Читання `APP.app_type`, `parent_game_id`. |
| CatalogService → AppRepository → DataStore → DB | `lab1/model.md`: `APP` | Data Access для каталогу. |
| OrderService → LibraryService | `validateOwnership`, `addToLibrary` у лабці3; перевірки DLC/дублікатів у лпабу4 | Перевірка володіння та видача контенту. |
| LibraryService → UserLibraryRepository → DataStore → DB | `lab1/model.md`: `USER_LIBRARY`; вимоги лаба2 | Читання/запис бібліотеки. |
| OrderService → OrderRepository / OrderItemRepository → DataStore → DB | `lab1/model.md`: `ORDER`, `ORDER_ITEM`; лаби 2 і 3 | Створення Pending, позицій і фінального статусу. |
| OrderService → IUnitOfWork → CheckoutUnitOfWork | ACID-вимога `NFR-REL-03` та локальна транзакція лаба4 | Явний begin/commit/rollback; OrderService — власник бізнес-життєвого циклу транзакції. |
| OrderService → Adapter → Payment Gateway | `REQ-EV-03`, `REQ-EV-07`; sequence- та activity-платіжний потік | Запит оплати, нормалізація результату, повтор після таймауту. |

## 3. Трасування інтерфейсів

| Інтерфейс | Provided / required | Підстава |
|---|---|---|
| `ICheckoutAPI` | Checkout API / Steam Client UI | `submitOrder(cartId)` у лабі3. |
| `IOrderUseCases` | OrderService / Checkout API | UC-02, `REQ-EV-02`, `REQ-EV-03`, `REQ-ST-04`. |
| `ICatalogQuery` | CatalogService / OrderService | `getAppDetails(appId)`, `REQ-CD-06`. |
| `ILibraryOwnership` | LibraryService / OrderService | `validateOwnership`; сценарій 2. |
| `ILibraryGrant` | LibraryService / OrderService | `addToLibrary`; успішна покупка. |
| `IAppRepository` | AppRepository / CatalogService | ER-сутність `APP`. |
| `IOrderRepository` | OrderRepository / OrderService | ER-сутність `ORDER`, статуси Pending/Completed/Cancelled. |
| `IOrderItemRepository` | OrderItemRepository / OrderService | ER-сутність `ORDER_ITEM`, `price_at_purchase`. |
| `IUserLibraryRepository` | UserLibraryRepository / LibraryService | ER-сутність `USER_LIBRARY`. |
| `ICheckoutDataStore` | CheckoutDataStore / репозиторії та UoW | Спільна persistence session для атомарності локальних записів. |
| `IUnitOfWork` | CheckoutUnitOfWork / OrderService | `NFR-REL-03`; begin/commit/rollback. |
| `IDatabaseConnection` | Database / CheckoutDataStore | Інфраструктурне з’єднання з локальною БД. |
| `IPaymentPort` / `IPaymentProvider` | Adapter / OrderService та Payment Gateway / Adapter | `REQ-EV-03`, `REQ-EV-07`, платіжні повідомлення лаб3. |

## 4. Перевірка чотирьох сценаріїв UC-02

| № | Сценарій | Очікуваний результат |
|---|---|---|
| 1 | Успішна покупка | Після `paymentSuccess` OrderService відкриває локальну транзакцію, оновлює `ORDER` до Completed і додає `USER_LIBRARY`; commit; повертає підтвердження. |
| 2 | Дублікат або DLC без базової гри | Перевірка через CatalogService/LibraryService; відмова до створення замовлення та до оплати. |
| 3 | Банк/шлюз відхилив платіж | `paymentFailed`; `ORDER` переходить у Cancelled; `paymentDeclinedError`; бібліотека не змінюється. |
| 4 | Payment Gateway не відповів | Перше очікування 30 с; один повтор з тим самим `orderId`; друге очікування 30 с; після другого таймауту — Cancelled і `paymentTimeoutError`. Це **один сценарій**, що містить **два таймаути**. |

## 5. Топ-3 розбіжності та виправлення

| № | Розбіжність / ризик | Виправлення | Статус |
|---|---|---|---|
| 1 | Рендер не відповідав PlantUML-коду; інтерфейси були створені  показані як підписані стрілки, а не як UML provided/required ports. | `model.md` є єдиним джерелом діаграми; у коді були використані дефіс і дужки  `-()` для provided та таку комбінацію `-l-(` для required. Рендерний повинен створюватись з PlantUML-блоку, а не перемалювуватись ізовльвоно. |Офіційний рендер — експорт з PlantUML Server за `plantuml-render-url.txt` (файли `render.svg`/`render.png`). |
| 2 | Не було видно, хто відкриває/закриває ACID-транзакцію для `ORDER` і `USER_LIBRARY`. | Додано `IUnitOfWork`, який вимагає OrderService і надає CheckoutUnitOfWork. OrderService вирішує begin/commit/rollback; репозиторії працюють через спільну request-scoped persistence session. | Виправлено після роботи з штучним інтелектом. |
| 3 | `userId` використовувався сервісами, але не мав визначеного точки початку на межі UI/API. | Checkout API отримує userId із серверного authenticated request principal; UI не передає userId як довірене значення. Механізм principal — відкрите питання поза UC-02. | Реалізація потребує додткових розмірковувань і вирішення найбільш правильного варіанту. |

## 6. Узгодження fork/join з транзакцією
У `lab3/model_main.md` та `lab4/model.md` дві локальні дії після `paymentSuccess` показані як незалежні гілки fork/join: оновлення `ORDER` і додавання записів `USER_LIBRARY`. У ЛР5 `OrderService` відкриває одну транзакцію через `IUnitOfWork`, запускає/координує обидві гілки, очікує join і тільки тоді виконує commit. Обидві гілки використовують один transaction context. Якщо ORM не дозволяє конкурентні операції на одному контексті, адаптер доступу до даних серіалізує SQL-команди; логічний fork/join та атомарність при цьому зберігаються.

