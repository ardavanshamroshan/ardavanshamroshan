# What happens when a checkout request arrives twice?

A customer buys the last item. The server commits the order, but the connection drops before the customer sees the confirmation. They tap **Buy** again. Should the store say “sold out”?

For a retry of that completed order, the customer should get their original confirmation. In [iSib Store](https://github.com/ardavanshamroshan/isib-store), a sample Laravel storefront, the order lookup runs before the stock check. That ordering matters.

## Trace a retry

The [feature test](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/tests/Feature/Checkout/IdempotencyTest.php#L7-L24) starts with five units so you can see an accidental second decrement. Each row below uses the same customer, product and `Idempotency-Key`.

| Request | HTTP response | Orders stored | Stock remaining |
| --- | --- | ---: | ---: |
| First purchase | 201 Created | 1 | 4 |
| Client retries | 200 OK, same order ID | 1 | 4 |

The response codes differ. The business outcome stays the same. An assertion on the status alone would miss a second stock decrement, so the test checks the order ID, order count and remaining stock.

If the same customer reuses the key for a **different product**, the [second test](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/tests/Feature/Checkout/IdempotencyTest.php#L26-L43) expects a 409 conflict and checks both products’ stock.

## Two ways requests can overlap

**Same purchase, same key.** A lookup handles a completed retry quickly, but two requests can both see an empty result before either commits. The [orders table](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/Modules/Order/database/migrations/2026_08_15_173059_create_orders_table.php#L27) has a unique index on the key. If the insert hits a unique constraint, the [checkout service](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/Modules/Order/app/Services/CheckoutService.php#L32-L58) looks for a matching order after rollback. It rethrows the exception if it cannot find one.

**Different purchases, last unit.** Two customers can each have a valid, distinct key. The service [locks the product row](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/Modules/Order/app/Services/CheckoutService.php#L88-L104) before checking stock and keeps that lock through order creation and the stock decrement. Buyers of the same popular item may wait for one another.

## What the tests leave open

The [last-unit test](https://github.com/ardavanshamroshan/isib-store/blob/047f9f438c871bdb1776086476a9b2b68c535823/tests/Feature/Checkout/OversellPreventionTest.php) runs eight buyers sequentially on SQLite. It checks the stock rule. To exercise lock contention, I’d use two independent connections against a disposable MySQL database.

I’d run two cases with one unit left. First, give two buyers distinct keys and check that only one order exists. Then send two copies of the same purchase with the same key and check what **both clients** receive. Counting rows alone cannot tell us whether the second client received the correct confirmation.

## Run the checks

After [setting up iSib locally](https://github.com/ardavanshamroshan/isib-store#installation), use the isolated test database configured by the project.

```bash
./vendor/bin/pest tests/Feature/Checkout/IdempotencyTest.php
./vendor/bin/pest tests/Feature/Checkout/OversellPreventionTest.php
```

[More of my backend work](https://github.com/ardavanshamroshan)
