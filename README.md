# webhook-dispatcher

Delivers `order.*` events to customer endpoints. Signs, retries, and eventually
gives up loudly rather than quietly.

TypeScript · owned by **orders**

## Events

`order.accepted` · `order.in_production` · `order.shipped` · `order.cancelled`

Payloads embed a snapshot of the order at event time, so a customer replaying a
webhook sees what was true then, not now.

## Delivery

Exponential backoff over ~26 hours: 10s, 1m, 5m, 30m, 2h, 6h, 18h. After the
final attempt the endpoint is marked unhealthy and the account's CSM gets a
ticket. We do not silently stop.

## Signing

`X-Printf-Signature: t=<unix>,v1=<hmac-sha256>` over `t.body`. Verify the
timestamp is within five minutes before trusting the signature, or you have
built a replay endpoint.

> Payload shape is generated from `order-api`'s `openapi.yaml`. Adding a field to
> an order response adds it here too, which is why customers occasionally
> discover new fields before we announce them.
