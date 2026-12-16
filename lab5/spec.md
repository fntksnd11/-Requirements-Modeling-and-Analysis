## Намір
Побудувати компонентну модель Steam Checkout. Система має UI, Backend, сервіси та базу даних. Оплата виконується через зовнішній Payment Gateway.

## Початковий склад
- UI — взаємодія з Gamer.
- Backend — приймає запит і виконує оформлення замовлення.
- Database — зберігає замовлення та бібліотеку.
- Payment Gateway — зовнішня система оплати.

## Попередні інтерфейси
- UI → Backend: `submitOrder(cartId)`.
- Backend → Payment Gateway: `processPayment(orderId, amount)`.
- Backend → Database: читання та запис даних.

## Критерії
- Є межа системи Steam та зовнішній Payment Gateway.
- На діаграмі є компоненти й залежності.
- Модель має відповідати UC-02 Checkout Order.
