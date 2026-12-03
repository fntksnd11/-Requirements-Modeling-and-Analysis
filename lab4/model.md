# Lab 4: Бізнес-процес UC-02 «Checkout Order» (Activity-діаграма)

```mermaid
flowchart TD
    Start((Початок))

    subgraph GAMER["Gamer"]
        G1>"Надіслати запит на оформлення кошика<br/>submitOrder(cartId)"]
    end

    subgraph ORDER["OrderService (координація CatalogService і LibraryService)"]
        O1["Перевірити наступну позицію кошика"]
        A1["Отримати тип товару та дані базової гри"]
        A2{"Це DLC?"}
        A3["Перевірити наявність базової гри"]
        A4{"Базова гра є?"}
        R_base["Визначити причину: BASE_GAME_NOT_OWNED"]
        B1["Перевірити наявність товару в бібліотеці"]
        B2{"Товар уже належить гравцю?"}
        R_own["Визначити причину: ALREADY_OWNED"]
        D2{"Залишилися позиції кошика?"}
        C1["Створити замовлення Pending і зафіксувати позиції та ціни"]
        S1>"Надіслати запит на оплату<br/>processPayment(orderId, amount)"]
        W1@{ shape: event, label: "Очікувати відповідь платіжного шлюзу" }
        D3{"Яка подія надійшла?"}
        E_success@{ shape: event, label: "Отримано paymentSuccess" }
        E_failed@{ shape: event, label: "Отримано paymentFailed" }
        E_timeout@{ shape: event, label: "Сплив таймер 30 секунд" }
        Fork1@{ shape: fork, label: " " }
        OK1["Позначити замовлення як Completed"]
        OK2["Додати придбані позиції до бібліотеки"]
        Join1@{ shape: fork, label: " " }
        OK3["Зафіксувати локальну транзакцію"]
        F1["Скасувати замовлення після відмови"]
        R1{"Це перший таймаут?"}
        T1["Скасувати замовлення після другого таймауту"]
        G_rej>"Надіслати Gamer checkoutRejectedError(appId, reason)"]
        G_ok>"Надіслати Gamer orderCompletedConfirmation(orderId)"]
        G_dec>"Надіслати Gamer paymentDeclinedError(orderId)"]
        G_to>"Надіслати Gamer paymentTimeoutError(orderId)"]
    end

    subgraph PG["PaymentGateway"]
        P1["Обробити запит на оплату"]
        PG_D{"Платіж підтверджено?"}
        P_success>"Надіслати paymentSuccess(transactionId)"]
        P_failed>"Надіслати paymentFailed(errorCode)"]
    end

    subgraph RESULTS["Повідомлення Gamer"]
        G_rej>"Надіслати checkoutRejectedError(appId, reason)"]
        G_ok>"Надіслати orderCompletedConfirmation(orderId)"]
        G_dec>"Надіслати paymentDeclinedError(orderId)"]
        G_to>"Надіслати paymentTimeoutError(orderId)"]
    end

    End_rej((Відхилено))
    End_ok((Успіх))
    End_dec((Банк відмовив))
    End_to((Таймаут))

    Start --> G1 --> O1 --> A1 --> A2
    A2 -- Так --> A3 --> A4
    A2 -- Ні --> B1
    A4 -- Ні --> R_base --> G_rej --> End_rej
    A4 -- Так --> B1
    B1 --> B2
    B2 -- Так --> R_own --> G_rej
    B2 -- Ні --> D2
    D2 -- Так --> O1
    D2 -- Ні --> C1 --> S1 --> W1 --> D3

    S1 -. "processPayment" .-> P1
    P1 --> PG_D
    PG_D -- "Так" --> P_success
    PG_D -- "Ні" --> P_failed
    P_success -. "paymentSuccess" .-> E_success
    P_failed -. "paymentFailed" .-> E_failed
    W1 -. "подія часу" .-> E_timeout
    E_success --> D3
    E_failed --> D3
    E_timeout --> D3

    D3 -- "paymentSuccess" --> Fork1
    Fork1 --> OK1 --> Join1
    Fork1 --> OK2 --> Join1
    Join1 --> OK3 --> G_ok --> End_ok
    D3 -- "paymentFailed" --> F1 --> G_dec --> End_dec
    D3 -- "таймаут" --> R1
    R1 -- "Так" --> S1
    R1 -- "Ні" --> T1 --> G_to --> End_to
```
