# Writing voice

v2 target: **bullet prose + one worked example + no overloaded terms.**

Read this before writing chapters. The failure mode is a dense paragraph that teaches two ideas at once. The target is a punchline lede, bullets, then the same input(s) run through two paths.

Illustration: a request **cache**. In this chapter, **cache** means the lookup in front of the worker. It does not mean HTTP `Cache-Control` headers.

Inputs (keep these two, in this order):

- `GET /user/1`
- `GET /user/1` again

## Before (do not write like this)

A **cache** is the lookup that runs before the expensive worker, but cache also means HTTP `Cache-Control` — `max-age`, `no-store`, CDNs, and browser heuristics — so when the cache is on, the first `GET /user/1` is a miss and the second is a hit, unless you are thinking of the other kind of cache, in which case both requests might still go to origin depending on `Vary` and cookies, and a write-through cache is not the same as a look-aside cache, which is also not the same as the HTTP header.

That paragraph mixes two meanings of “cache,” stacks two systems, and never walks one example to the end.

## After (write like this)

Lede: *Every request asks the cache first. A hit skips the worker. A miss pays once, then the next identical request is cheap.*

- **Cache off** (the default): every request goes straight to the worker.
- **Cache on**: every request hits the lookup first.
- **Hit**: the key is present and still valid. Return the stored payload. The worker never runs.
- **Miss**: the key is absent or expired. Run the worker, store the result, return it.
- A miss is the same path you had with the cache off. The flag can only save work.

**Walk the example.** Two identical requests in a row: `GET /user/1`.

**Cache off**

- Both requests call the worker.
- The second one pays the same tax for no new information.

**Cache on**

- First request → miss → worker → store.
- Second request → hit → stored payload. The worker stays dark.
- You did not get a second system. You got a lookup in front of the usual one.

Then stop. Do not start explaining HTTP `Cache-Control` in this chapter.

## Checklist

- Punchline is in the lede. The rest only shows that punchline.
- One idea per bullet. No paragraph that names two systems.
- One worked example. Same input(s), two paths. Prefer a two-column diagram or a small comparison table.
- One meaning of the chapter’s key word. Other meanings wait for another chapter or the glossary.
