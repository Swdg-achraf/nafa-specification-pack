# Architecture

## Target

Modular Monolith.

## Logical architecture

Mobile → Reverse Proxy/Gateway → NAFA Backend → PostgreSQL / Redis / Object Storage → external providers.

## Why Modular Monolith

- lower operational complexity;
- suitable for a small initial team;
- clear domain boundaries;
- easier deployment;
- future extraction of selected modules remains possible.

## Future extraction candidates

Payment, Messaging or Trust may become independent services if measured operational/business needs justify it.

Do not extract them prematurely.
