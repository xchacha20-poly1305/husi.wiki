# DNS mode

## Raw

Classic sing-box DNS handle flow.

## Precise query with leak

When matching unknown domains, use direct DNS to resolve it.

## Precise query with low speed

When matching unknown domains, use remote DNS with DNS client subnet to resolve it.

## FakeDNS

Use fake IP for Tun DNS request.