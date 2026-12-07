# 订单取消与退款流程

> 虚构示例。路径和方法名用于展示文档写法。

## 现有总体流程

客户申请取消 → 系统校验订单归属和状态 → 未发货订单标为已取消。已发货订单返回错误。已付款订单取消后由客服手动退款。

## 1. 取消订单

**触发入口**

- HTTP `POST /orders/{id}/cancel`
- `OrderController::cancel()` → `OrderService::cancel()`

**流程作用**  
取消未发货订单。对已付款订单增加自动退款入口。

**代码位置与改造**  
`src/orders/OrderService.php` · `cancel()` · 建议片段

```php
// 在同一事务中取消订单并记录退款任务，由后台处理提交。
$order->cancel();
if ($order->isPaid()) {
    $outbox->recordRefundRequest($order->id);
}
```

## 2. 提交退款与接收结果

**触发入口**

- 后台任务消费退款请求 → `RefundJob::run()`
- 支付平台回调 → `RefundWebhookController::handle()`

**流程作用**  
后台任务提交退款，支付回调更新退款结果。

**代码位置与改造**  
`src/refunds/RefundJob.php` · `run()` · 建议片段

```php
// 使用稳定的退款请求 ID，重试时沿用同一幂等键。
$gateway->requestRefund($refund->paymentId, $refund->requestId);
```

`src/refunds/RefundWebhookController.php` · `handle()` · 建议片段

```php
// 验签后按退款请求 ID 幂等更新退款状态。
$event = $gateway->verifyWebhook($request);
$refunds->applyProviderResult($event);
```

## 待确认

- 退款失败是否自动重试，由支付团队确认。
