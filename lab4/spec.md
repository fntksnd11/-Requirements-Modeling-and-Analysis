## 1. Намір
Описати процес `UC-02: Checkout Order` (магазин Steam) у вигляді однієї діаграми діяльності (Mermaid `flowchart TD`, файл `model.md`). Діаграма деталізує прецедент із Лаби 2 і сценарії з Лаби 3: кожен сценарій UC-02 є окремим шляхом від початку до свого завершального стану.

- **Обрана форма опису:** Activity-діаграма (Mermaid `flowchart TD`).
- **Чому обрано саме цю форму:**
  - Процес містить послідовні кроки, паралельну обробку (`fork` -> дві гілки -> `join`), умовні розгалуження та обмін повідомленнями з реакцією на підтвердження, відмову та відсутність відповіді за таймаутом.
  - Activity-діаграма показує потік керування та синхронізацію гілок, на відміну від Sequence-діаграми чи машини станів .
  - Текстовий опис на Mermaid зручно рев'ювати у Git diff і тримати узгодженим із документацією та рендером.

## 2. Ролі
1. **Gamer** — покупець. Надсилає `submitOrder(cartId)` і отримує результат: `orderCompletedConfirmation`, `checkoutRejectedError`, `paymentDeclinedError` або `paymentTimeoutError`.
2. **OrderService** — магазин, що веде процес. Для перевірок звертається до `CatalogService` (`getAppDetails`) і `LibraryService` (`validateOwnership`, `addToLibrary`). Створює `ORDER` та `ORDER_ITEM`, надсилає запит на оплату, чекає відповідь, оновлює статус замовлення.
3. **PaymentGateway** (`<<System>>`) — зовнішній платіжний шлюз. Отримує `processPayment(orderId, amount)` і відповідає `paymentSuccess(transactionId)` або `paymentFailed(errorCode)`. Може й не відповісти.

## 3. Кроки процесу
1. `Gamer` оформлює замовлення: `submitOrder(cartId)`.
2. `OrderService` бере першу (потім кожну наступну) позицію кошика.
3. `CatalogService.getAppDetails(appId)`; розгалуження «`app_type = DLC`?».
4. Якщо DLC: `LibraryService.validateOwnership(userId, parentGameId)`; «Базова гра є?» — ні → `reason = BASE_GAME_NOT_OWNED`, `Gamer` отримує `checkoutRejectedError(appId, reason)`, кінець «відхилено» (`ORDER` не створюється, у банк запит не йде).
5. `LibraryService.validateOwnership(userId, appId)`; «Товар уже куплений?» — так → `reason = ALREADY_OWNED`, `checkoutRejectedError`, кінець «відхилено». Якщо ні — розгалуження «Є ще позиції?»; якщо є, повернення до кроку 2.
6. Після останньої позиції `OrderService` створює `ORDER` зі статусом `Pending` і `ORDER_ITEM` із `price_at_purchase`, ставить лічильник спроб = 1.
7. `OrderService` надсилає `PaymentGateway.processPayment(orderId, amount)` і переходить до дії «Очікувати відповідь» із таймером 30 с.
8. Після очікування одне розгалуження з трьома виходами:
   - `paymentSuccess` → **fork** у межах однієї локальної транзакції: гілка 1 — `ORDER` → `Completed`, гілка 2 — `addToLibrary(userId, appId)` для кожної позиції; **join**, коли виконано обидві, потім commit; `Gamer` отримує `orderCompletedConfirmation(orderId)`; кінець «успіх»;
   - `paymentFailed` → `ORDER` → `Cancelled` (це знімає блокування повторної покупки за `REQ-ST-04`); `Gamer` отримує `paymentDeclinedError(orderId)`; `USER_LIBRARY` не змінюється; кінець «банк відмовив»;
   - таймаут → розгалуження «Спроба < 2?». Якщо так — спроба збільшується і `processPayment` надсилається знову з тим самим `orderId`. Якщо ні — `ORDER` → `Cancelled`, `Gamer` отримує `paymentTimeoutError(orderId)`, кінець «таймаут».

## 4. Сценарії UC-02 і шляхи діаграми

| Сценарій (з `lab3/spec.md`) | Шлях у `model.md` | Кінець |
|---|---|---|
| 1. Успішна покупка та видача ліцензії | перевірки пройдено → немає позицій → `Pending` → `paymentSuccess` → fork/join (`Completed` ‖ `addToLibrary`) → commit | успіх |
| 2. Відхилення через дублювання або DLC без базової гри | «Базова гра є?» = ні або «Товар уже куплений?» = так → `checkoutRejectedError` | відхилено |
| 3. Банк відхилив платіж | … → `paymentFailed` → `Cancelled` → `paymentDeclinedError` | банк відмовив |
| 4. Платіжний шлюз не відповів  | … → таймаут → ще одна спроба → таймаут → `Cancelled` → `paymentTimeoutError` | таймаут |

## 5. Функціональна вимога:

Вимога додається до `REQ-EV-02…06` з Лаб 2–3 (REQ-CD-06 про перевірку `parent_game_id` покрита: `UC-02`, сценарій 2).
- **[REQ-EV-07]**: **IF** `Payment Gateway` не повертає відповідь протягом 30 секунд, **THEN** система **SHALL** повторити запит на оплату не більше одного разу. Якщо друга спроба також завершується таймаутом, система **SHALL** перевести `ORDER` у статус `Cancelled` та повідомити `Gamer` через `paymentTimeoutError(orderId)`.
- спроб усього 2, а нове замовлення при повторі не створюється;
- шлюз не списує гроші двічі за один `orderId`;
- пізня відповідь після скасування в процесі не розглядається.

## 6. Відповідність повідомлень діаграмі послідовності

| Повідомлення в процесі | Повідомлення в Лабі 3 |
|---|---|
| `submitOrder(cartId)` | `submitOrder(cartId)`  |
| `getAppDetails(appId)` | `CatalogService.getAppDetails(appId)` |
| `validateOwnership(userId, parentGameId)` / `(userId, appId)` | `LibraryService.validateOwnership(userId, parentGameId)` у `opt DLC` та `validateOwnership(userId, appId)` — у `model_main.md`, `model_declined.md`, `model_alt.md` |
| `checkoutRejectedError(appId, reason)` | `model_alt.md` (`BASE_GAME_NOT_OWNED`, `ALREADY_OWNED`) |
| `processPayment(orderId, amount)` | `model_main.md`, `model_declined.md` |
| `paymentSuccess` / `paymentFailed` | `model_main.md` / `model_declined.md` |
| `addToLibrary(userId, appId)`, `orderCompletedConfirmation(orderId)` | `model_main.md` |
| `paymentDeclinedError(orderId)` | `model_declined.md` |
| `paymentTimeoutError(orderId)` |нове з Лаби 4 (`REQ-EV-07`) |

## 7. Критерії прийняття

- **AC-1.** Одна форма — діаграма діяльності, є початок і завершальні стани, без змішування методів.
- **AC-2.** Усі вузли досяжні з початку, з кожного є вихід; висячих гілок немає.
- **AC-3.** Є розгалуження і fork/join: обидві гілки після `paymentSuccess` сходяться в join перед commit; fork і join намальовані смугами.
- **AC-4.** Є надсилання `processPayment` зовнішньому учаснику; після одного очікування одне розгалуження: `paymentSuccess`, `paymentFailed`, таймаут.
- **AC-5.** Ролі збігаються з акторами Лаби 2 і учасниками Лаби 3; кожен сценарій UC-02 — окремий шлях; повідомлення зіставлен.
- **AC-6.** Таймаут і межа повторів спершу описані в spec і сценаріях `REQ-EV-07`.
