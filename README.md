# Rust Browser Helper

An AI helper that does tasks on websites in a real browser, and asks you before it sends, buys or deletes anything. One small Rust program with a web dashboard and sign-in.

![A finished task of the browser helper: the answer, a table of prices, the steps and a picture of the page](/docs/browse.jpg)

# Browser helper

An AI helper that does tasks on websites for you, in a real browser. You say what you want in plain words. It opens the pages, reads them, clicks and fills in, and gives you the answer. Before it sends, buys, books or deletes something it asks you, and waits.

Inspired by [Browser Use](https://github.com/browser-use/browser-use), written fresh in Rust.

## What it does

- Reads websites that need clicks, searches and menus, and gives you a short answer and a table for Excel.
- Fills in forms with words, dates and choices.
- Shows every step with a picture, while it works and afterwards.
- Asks you when it needs a fact, or before something important. You answer on its page with one click, or in words. The usual alerts tell you that it waits.
- Keeps the files it downloads.
- Repeats a task every hour, day or week.
- Stays signed in for a task, if you want. You sign in yourself in a normal window, so the AI never sees the password.
- Shows what each task cost.

## Start

You need Chrome, Edge or Chromium on the same computer, and a key for the AI:

```
ant auth login   # or set ANTHROPIC_API_KEY, ant CLI: https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart
cargo run
```

Then open the program, choose **Browser helper** and **New task**. Give it a website and describe the work like to a new colleague:

> Go to the Travel section and list every book with its price.

Press **Do it now** and watch.

## What it can never do

These limits are in the program, not only in the instructions for the AI:

- It opens only the websites that you allow for the task.
- It never types passwords, codes or card numbers.
- A form is held back until you say yes. A task can be set to only read, or to send forms by itself. Buttons like "Buy", "Pay" and "Delete" always ask.
- It reaches only public addresses, not the devices in your own network.
- It stops after the number of steps you set, and when it reaches the highest cost in the settings.

It doesn't pretend to be a human and doesn't solve puzzles that check for one. Use it only where the website allows automatic visits.

## Settings

In `client.toml`:

```toml
[ai]
model = "claude-opus-5-6"
effort = "medium"              # low is cheaper, high thinks longer
base_url = ""                  # a server of your own that understands the same requests

[browse]
browser = ""                   # the file of Chrome or Edge, if it isn't found
allow_private_addresses = false
keep_days = 30
most_cost = 2.0                # US dollars for one task
```

The cost is worked out from the prices in `[ai]`. Change them when you change the model.

If Claude's safety check declines a request, Anthropic answers it with another Claude model instead. That is on by itself.

## For programs

| Request | What it does |
|---|---|
| `GET /api/browse` | All tasks |
| `POST /api/browse` | New task: `name`, `url`, `what`, and if you like `sites`, `sending` (`ask`, `never`, `free`), `most_steps`, `every_hours`, `keeps_sign_in` |
| `PUT /api/browse/1`, `DELETE /api/browse/1` | Change or delete it |
| `POST /api/browse/1/run` | Do it now |
| `GET /api/browse-runs/1` | How far it is, with steps, answer and table |
| `POST /api/browse-runs/1/answer` | `{"answer": "yes"}` |
| `POST /api/browse-runs/1/stop` | Stop it |

## Know the limits

- An AI makes mistakes. Check answers that matter, and leave the setting on "Ask me first".
- Some websites send things without a normal form. There the program goes by the words on the button and by what the AI says about its click. For a website where a wrong click would hurt, use "Never send anything" and an account that can't do much.
- The text of the pages, and sometimes a picture, goes to the AI company. Anthropic keeps it for 30 days with the model set here. Don't use it for pages that must not leave your company.
- Every step costs money. Long pages and many steps cost more.
- Parts of a page that come from another website, like many payment boxes, can't be read.
- Signing in works only when the program runs on your own computer.
- Two tasks work at the same time. More wait for their turn.
- It has been tried on real websites with a real browser, but with a pretend AI that follows a list. The picture above comes from such a run. How well Claude itself does your task is something to try before you promise it.
- The tests use a pretend AI too. They skip the browser part, and say so, on a computer without Chrome or Edge.

## Run it on Windows

You need [Rust](https://rustup.rs) and nothing else. The first build downloads the right toolchain and takes a few minutes.

```powershell
cargo run --release
```

Open <http://127.0.0.1:8080> and create the admin account.

## Run it on Linux

The Linux build has not been tested yet. It needs a C compiler, `pkg-config` and the OpenSSL headers.

```sh
RUSTUP_TOOLCHAIN=stable cargo run --release
```

## Set it up for a client

1. Copy this repository.
2. Edit `client.toml`: name, colours, time zone, and which apps are on.
3. Replace `branding/logo.svg`.
4. Start it and create the admin account **before** the site is reachable from the internet. Until then, the first visitor could create it.
5. Put it behind a web server that provides HTTPS, pass on the original `Host` header, and set `secure_cookies = true`.

Back up the `data` folder while the program is stopped. It holds everything.

## Test it

```powershell
cargo test
```

The tests start the real server on a free port and use it like a browser would.

## More apps

This project is made from [rust-client-starter](https://github.com/txrunx/rust-client-starter), which has all apps together in one dashboard.
