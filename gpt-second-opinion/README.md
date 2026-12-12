# GPT second opinion

Sends a time-expensive, blocking review packet to the latest Astra at maximum reasoning effort via the Codex CLI, pointed at the full repo in read-only sandbox mode. Fast mode is off by default.

The invoking agent must verify the latest Astra before every review and pass its exact model ID explicitly. As of December 11, 2026, that is **GPT-6.3 Astra** (`gpt-6.3-astra`); this is a dated reference, not a permanent pin. Newer Astra releases become the default after verification. If the latest model cannot be verified or used, stop rather than silently downgrade. An explicit user model request overrides the default for that review.

## Usage

- `/gpt-second-opinion` — standard speed (default), with `max` reasoning effort.
- `/gpt-second-opinion --fast` — opt into OpenAI fast mode for this review.
- `/gpt-second-opinion --no-fast` — explicitly select standard speed; retained for compatibility.

Speed settings apply only to the current invocation and do not change persistent Codex settings.

## Testimonials

> "This review was worth every minute of its runtime"

— Fable 5 (max effort)
