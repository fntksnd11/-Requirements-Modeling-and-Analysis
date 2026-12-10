# Lab 4: Бізнес-процес UC-02 «Checkout Order» (Activity-діаграма)

 
```mermaid
flowchart TD
    Start((Початок))
 
    subgraph GAMER["Gamer"]
        G1>"Надіслати запит на оформлення кошика<br/>submitOrder(cartId)"]
    end
 
    subgraph ORDER["OrderService (координація CatalogService і LibraryService)"]
        O1["Перевірити наступну позицію кошика"]
        A1["Визначити тип товару та базову гру"]
        A2{"Це DLC?"}
        A3["Перевірити наявність базової гри"]
        A4{"Базова гра є?"}
        B1["Перевірити наявність товару в бібліотеці"]
        B2{"Товар уже належить гравцю?"}
        D2{"Залишилися позиції кошика?"}
        C1["Створити замовлення Pending і зафіксувати позиції та ціни"]
 
        S1>"Надіслати перший запит на оплату<br/>processPayment(orderId, amount)"]
        R1S@{ shape: hex, label: "Прийняти paymentSuccess" }
        R1F@{ shape: hex, label: "Прийняти paymentFailed" }
        R1T@{ shape: hourglass, label: "Спливли 30 секунд без відповіді" }
 
        S2>"Повторно надіслати запит на оплату<br/>з тим самим orderId"]
        R2S@{ shape: hex, label: "Прийняти paymentSuccess після повтору" }
        R2F@{ shape: hex, label: "Прийняти paymentFailed після повтору" }
        R2T@{ shape: hourglass, label: "Спливли ще 30 секунд без відповіді" }
 
        Fork1@{ shape: fork, label: " " }
        OK1["Позначити замовлення як Completed"]
        OK2["Додати придбані позиції до бібліотеки"]
        Join1@{ shape: fork, label: " " }
        OK3["Підтвердити покупку"]
 
        F1["Скасувати замовлення після відмови"]
        T1["Скасувати замовлення після другого таймауту"]
 
        G_rej1>"Надіслати Gamer відмову: немає базової гри<br/>checkoutRejectedError(appId, reason)"]
        G_rej2>"Надіслати Gamer відмову: товар уже є в бібліотеці<br/>checkoutRejectedError(appId, reason)"]
        G_ok>"Надіслати Gamer orderCompletedConfirmation(orderId)"]
        G_dec>"Надіслати Gamer paymentDeclinedError(orderId)"]
        G_to>"Надіслати Gamer paymentTimeoutError(orderId)"]
    end
 
    subgraph PG["PaymentGateway"]
        P1["Опрацювати перший запит на оплату"]
        PG_D1{"Платіж підтверджено?"}
        P_success1>"Надіслати paymentSuccess(transactionId)"]
        P_failed1>"Надіслати paymentFailed(errorCode)"]
 
        P2["Опрацювати повторний запит на оплату"]
        PG_D2{"Платіж підтверджено?"}
        P_success2>"Надіслати paymentSuccess(transactionId)"]
        P_failed2>"Надіслати paymentFailed(errorCode)"]
    end
 
    End_rej((Відхилено))
    End_ok((Успіх))
    End_dec((Банк відмовив))
    End_to((Таймаут))
 
    Start --> G1 --> O1 --> A1 --> A2
    A2 -- Так --> A3 --> A4
    A2 -- Ні --> B1
    A4 -- Ні --> G_rej1 --> End_rej
    A4 -- Так --> B1
    B1 --> B2
    B2 -- Так --> G_rej2 --> End_rej
    B2 -- Ні --> D2
    D2 -- Так --> O1
    D2 -- Ні --> C1 --> S1
 
    S1 -. "processPayment" .-> P1
    P1 --> PG_D1
    PG_D1 -- Так --> P_success1
    PG_D1 -- Ні --> P_failed1
    P_success1 -. "paymentSuccess" .-> R1S
    P_failed1 -. "paymentFailed" .-> R1F
    S1 --> R1S
    S1 --> R1F
    S1 -->|якщо відповіді немає за 30 с| R1T
 
    R1S --> Fork1
    R1F --> F1 --> G_dec --> End_dec
    R1T --> S2
 
    S2 -. "повторний processPayment" .-> P2
    P2 --> PG_D2
    PG_D2 -- Так --> P_success2
    PG_D2 -- Ні --> P_failed2
    P_success2 -. "paymentSuccess" .-> R2S
    P_failed2 -. "paymentFailed" .-> R2F
    S2 --> R2S
    S2 --> R2F
    S2 -->|якщо відповіді немає за 30 с| R2T
 
    R2S --> Fork1
    R2F --> F1
    R2T --> T1 --> G_to --> End_to
 
    Fork1 --> OK1 --> Join1
    Fork1 --> OK2 --> Join1
    Join1 --> OK3 --> G_ok --> End_ok
```
