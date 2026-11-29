# Lab 4: Бізнес-процес UC-02 «Checkout Order» (Activity-діаграма)

```mermaid
flowchart TD
    Start((" "))

    subgraph GAMER["Gamer"]
        G1["Оформити замовлення:<br/>submitOrder(cartId)"]
        G_rej["Отримати<br/>checkoutRejectedError(appId, reason)"]
        G_ok["Отримати<br/>orderCompletedConfirmation(orderId)"]
        G_dec["Отримати<br/>paymentDeclinedError(orderId)"]
        G_to["Отримати<br/>paymentTimeoutError(orderId)"]
    end

    subgraph ORDER["OrderService (разом з CatalogService і LibraryService)"]
        O1["Взяти наступну позицію кошика (appId)"]
        A1["CatalogService:<br/>getAppDetails(appId)"]
        A2{"app_type = DLC?"}
        A3["LibraryService:<br/>validateOwnership(userId, parentGameId)"]
        A4{"Базова гра є?"}
        R_base["reason = BASE_GAME_NOT_OWNED"]
        B1["LibraryService:<br/>validateOwnership(userId, appId)"]
        B2{"Товар уже куплений?"}
        R_own["reason = ALREADY_OWNED"]
        D2{"Є ще позиції в кошику?"}
        C1["Створити ORDER зі статусом Pending<br/>і ORDER_ITEM (price_at_purchase);<br/>спроба = 1"]
        S1["Надіслати PaymentGateway:<br/>processPayment(orderId, amount)"]
        W1["Очікувати відповідь<br/>(таймер 30 с)"]
        D3{"Що настало?"}
        Fork1@{ shape: fork, label: " " }
        OK1["ORDER → Completed"]
        OK2["addToLibrary(userId, appId)<br/>для кожної позиції"]
        Join1@{ shape: fork, label: " " }
        OK3["Commit локальної транзакції"]
        F1["ORDER → Cancelled"]
        R1{"Спроба < 2?"}
        R2["спроба = спроба + 1"]
        T1["ORDER → Cancelled"]
    end

    subgraph PG["PaymentGateway"]
        P1["Обробити платіж"]
    end

    End_rej(("Кінець:<br/>відхилено"))
    End_ok(("Кінець:<br/>успіх"))
    End_dec(("Кінець:<br/>банк відмовив"))
    End_to(("Кінець:<br/>таймаут"))

    Start --> G1 --> O1 --> A1 --> A2
    A2 -- "так" --> A3 --> A4
    A2 -- "ні" --> B1
    A4 -- "ні" --> R_base --> G_rej
    A4 -- "так" --> B1
    B1 --> B2
    B2 -- "так" --> R_own --> G_rej
    B2 -- "ні" --> D2
    G_rej --> End_rej
    D2 -- "так" --> O1
    D2 -- "ні" --> C1 --> S1 --> W1 --> D3

    S1 -. "processPayment" .-> P1
    P1 -. "paymentSuccess / paymentFailed" .-> W1

    D3 -- "paymentSuccess" --> Fork1
    Fork1 --> OK1 --> Join1
    Fork1 --> OK2 --> Join1
    Join1 --> OK3 --> G_ok --> End_ok
    D3 -- "paymentFailed" --> F1 --> G_dec --> End_dec
    D3 -- "таймаут" --> R1
    R1 -- "так" --> R2 --> S1
    R1 -- "ні" --> T1 --> G_to --> End_to
```

## Шляхи діаграми

| Шлях | Закінчується в | Сценарій |
|---|---|---|
| Початок → перевірки пройдено для всіх позицій → `Pending` → `paymentSuccess` → fork/join | Кінець: успіх | Сценарій 1 (успішна покупка) |
| Початок → `Базова гра є? = ні` або `Товар уже куплений? = так` | Кінець: відхилено | Сценарій 2 (дублікат або DLC без базової гри) |
| Початок → … → `paymentFailed` | Кінець: банк відмовив | Сценарій 3 (банк відхилив платіж) |
| Початок → … → `таймаут` (двічі поспіль) | Кінець: таймаут | Сценарій 4 (розширення Лаби 4, у Лабі 3 його немає) |
