# Senvor with Deno

Export SENVOR_API_KEY in the server environment. Use a fresh test key (sv_test_…) from your project. Never commit a real key.

Copy send.ts into your existing Deno project. Use a local development environment.

Run `deno run --allow-env=SENVOR_API_KEY --allow-net=app.usesenvor.com send.ts`.

Check Deliveries for the test message. No email should arrive in the recipient inbox. For HTTP samples, reuse an idempotency key only for identical retries.

Before production, authenticate callers, validate input, choose a verified sender, and derive the recipient from trusted account data.

https://www.usesenvor.com/docs/send-with-deno/
