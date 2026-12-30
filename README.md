# EnigmaHack · Motiv subscriber support assistant

**English** · [Русский](README.ru.md) · [WebView demo, 43 s](docs/media/webview-simulator.mp4) · [Architecture (RU)](docs/architecture.md) · [Test evidence (RU)](docs/evidence/README.md)

[Code&Brew](https://github.com/Code-Brew-Git-Hub) built this prototype for EnigmaHack. The assistant answers questions about balances and charges, investigates connectivity problems and can hand a conversation over to a human agent. The chat is designed for an in-app WebView.

## One question, different answers

Send **«Не работает интернет»** (“My internet isn’t working”) in two demo sessions. With a ₽350 subscription and a ₽300 balance, the case rules give a **₽50.01** top-up. With ₽310 on the account, the amount drops to **₽40.01**. When the billing status is missing, the assistant explains the gap without suggesting a payment.

The model identifies the intent and extracts request parameters. The FastAPI backend checks the session and uses billing data to calculate the answer. The React client displays a result card or asks for clarification. For example, “How much do I have left?” could mean either money or mobile data.

## Evaluation

The [team’s evaluation](docs/defense.md) at revision `57ce373` reported **99.31% macro-F1** for single-intent classification. Routing matched the expected path in 78 of 85 single-intent cases and 3 of 6 mixed-intent cases. Classification and routing were measured separately.

## Code&Brew contributors

[Dmitry Maksim](https://github.com/trydov1k) · [Dmitry Aksenov](https://github.com/MATFIX-coder) · [Alexander Zolotukhin](https://github.com/Alexandr2807) · [Alexey Eremin](https://github.com/Alexey-Eremin-lalala)

## Run the demo

From a clean checkout with Docker Compose installed, run

```sh
docker compose up --build
```

By default the app uses a billing simulator and a mock model. No live credentials are needed. Open each session in a fresh tab and send the Russian message above.

| Demo session | Expected result |
| --- | --- |
| [Initial balance](http://127.0.0.1:8000/#token=demo-diag-status-3) | ₽50.01 |
| [Changed balance](http://127.0.0.1:8000/#token=demo-diag-balance-310) | ₽40.01 |
| [Missing status](http://127.0.0.1:8000/#token=demo-diag-status-null) | No amount or payment button |

Use `docker compose logs app` to inspect events by `turn_id`. Stop with `docker compose down`. If port 8000 is occupied, set `ENIGMA_PORT` and update the links accordingly.

## Local checks

With Python 3.11 or later in a virtual environment, run from the project root.

```sh
python -m pip install -e "./backend[test]"
python -m pytest backend/tests eval
```

For the WebView, run `npm test` from [web](web/). See [package.json](web/package.json) for build scripts.

## Technical guides in Russian

[Demo and acceptance criteria](docs/demo.md) · [GigaChat](docs/gigachat.md) · [Mobile testing](docs/mobile-entry-candidate.md) · [Presentation](docs/defense.md) · [Full setup guide](README.ru.md)
