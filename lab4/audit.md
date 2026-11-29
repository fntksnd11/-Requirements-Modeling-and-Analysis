# Аудит моделі процесу UC-02 (Лаба 4)

## 1. Перевірка переходів, досяжності станів та умов
- З початку: `Gamer` → `OrderService` → `getAppDetails` → «DLC?». Так → `validateOwnership(parentGameId)` → «Базова гра є?» (ні → `BASE_GAME_NOT_OWNED` → відхилено). Далі `validateOwnership(appId)` → «Товар уже куплений?» (так → `ALREADY_OWNED` → відхилено). Порядок збігається з `model_alt.md`.
- «Є ще позиції?»: так — назад до наступної позиції, ні — створення `Pending`.
- Після `processPayment` стрілка керування одна — до «Очікувати відповідь». Пунктир до `PaymentGateway` — це повідомлення, а не друга гілка керування, тому висячих гілок немає.
- `paymentSuccess` → fork (`ORDER → Completed` ‖ `addToLibrary`) → join → commit → підтвердження. Обидві гілки мають вихід у join.
- Після очікування одне розгалуження: `paymentSuccess`, `paymentFailed`, таймаут. Таймаут → «Спроба < 2?»: так → повтор, ні → скасування.
- Усі чотири завершальні стани досяжні, тупиків немає.

## 2. Повідомлення
- **Відправник:** `OrderService`. **Отримувач:** `PaymentGateway`. Повідомлення: `processPayment(orderId, amount)`.
- **Відповіді шлюзу:** `paymentSuccess(transactionId)`, `paymentFailed(errorCode)`.
- **Мовчання шлюзу:** спливає таймер 30 с у дії «Очікувати відповідь» → повтор (одна додаткова спроба) або `Cancelled` + `paymentTimeoutError(orderId)`.

### Повідомлення процесу ↔ діаграми послідовності
| Процес | Лаба 3 | Збіг |
|---|---|---|
| `submitOrder(cartId)` | усі три моделі | так |
| `getAppDetails(appId)` | усі три | так |
| `validateOwnership(userId, parentGameId)` | усі три, всередині `opt DLC` | так |
| `validateOwnership(userId, appId)` | усі три | так |
| `checkoutRejectedError(appId, reason)` | `model_alt.md` | так |
| `processPayment(orderId, amount)` | `model_main.md`, `model_declined.md` | так |
| `paymentSuccess` / `paymentFailed` | `model_main.md` / `model_declined.md` | так |
| `addToLibrary`, `orderCompletedConfirmation` | `model_main.md` | так |
| `paymentDeclinedError` | `model_declined.md` | так |
| `paymentTimeoutError`, повтор `processPayment` | немає | нове, `REQ-EV-07` |

## 3. Сценарій → шлях
| Сценарій | Шлях | Кінець |
|---|---|---|
| 1. Успішна покупка | перевірки пройдено → `Pending` → `paymentSuccess` → fork/join → commit | успіх |
| 2. Дублікат / DLC без бази | «Базова гра є?» = ні або «Товар уже куплений?» = так | відхилено |
| 3. Банк відхилив | `paymentFailed` | банк відмовив |
| 4. Шлюз мовчить (розширення) | таймаут → повтор → таймаут | таймаут |

## 4. Розбіжності та виправлення
1. **Паралельні гілки не мали точки синхронізації (AC-3).** У першій версії гілки сходилися просто в ромб без join. Зараз fork/join стоїть після `paymentSuccess` (`Completed` ‖ `addToLibrary`), а перевірки відновлено послідовними, як у Лабі 3. Спершу змінено spec — коміт `30b872b` (критерій AC-3), потім модель — коміт `6a4d891` (join перед умовою).
2. **У моделі не було реакції на мовчання (AC-4).** Спершу змінено spec — коміт `95cec23` (кроки та AC-4), потім модель — коміт `5546897` (таймер і гілка очікування). У тих версіях таймер був «висячою» гілкою без fork, а повтор і таймаут не мали межі; це виправлено в поточних правках (одне розгалуження після очікування, 2 спроби, `REQ-EV-07`).
3. **Процес був без домену й не збігався з Лабою 3.** Кроки були загальні, а модель не відповідала діаграмам послідовності: резервування замість `Pending`, відсутність сценарію 2, паралельні перевірки замість послідовних.spec — `8db78c8` , потім модель — `6e301c1`.

