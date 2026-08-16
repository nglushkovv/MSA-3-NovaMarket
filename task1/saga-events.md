# Реестр событий оформления заказа

| Этап | Тип события | Название |
|---|---|---|
| Заказ создан | domain | `OrderCreated` |
| Товары зарезервированы | domain | `StockReserved` |
| Товаров недостаточно | failure | `StockReservationFailed` |
| Оплата прошла | domain | `PaymentSucceeded` |
| Оплата отклонена | failure | `PaymentFailed` |
| Резерв снят | compensation | `StockReleased` |
| Заявка на доставку создана | domain | `DeliveryCreated` |
| Заявку на доставку создать не удалось | failure | `DeliveryCreationFailed` |
| Деньги возвращены покупателю | compensation | `RefundSucceeded` |
| Возврат денег не выполнен | failure | `RefundFailed` |
| Заказ подтверждён | domain | `OrderConfirmed` |
| Заказ отменён | domain | `OrderCancelled` |
| Статус доставки изменён | domain | `DeliveryStatusChanged` |

События именуются в прошедшем времени и содержат `eventId`, `orderId`, время создания и версию схемы. Обработчики должны быть идемпотентными, потому что Kafka может доставить событие повторно.
