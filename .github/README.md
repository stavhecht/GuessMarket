# Guess Market

A multi-user prediction market in Java. Users buy and sell shares in the outcome of an event ("Will it rain on Friday?"), prices move with demand, and each winning share pays out when the event closes.

One engine runs everything: a console app, a JavaFX desktop app, a Tomcat server with a JSON API, and two clients for that server (JavaFX and React).

**Stack:** Java 25 · Tomcat 10.1 (Jakarta Servlets) · JavaFX · Gson · OkHttp · JAXB · React 19 · TypeScript · Vite

## What it does

- **Two ways to trade.** An event uses either an LMSR automated market maker or an order book with bids, asks and optional share minting.
- **Many users at once.** Each client logs in under a unique name with its own balance, holdings and account.
- **Market makers.** Whoever creates an event funds it, runs it, and earns its commission, charged per purchase or on close.
- **Events from a form or a file.** XML files are checked before anything is added. If one event is invalid, the whole file is rejected and the market stays as it was.
- **Live updates and chat.** Clients poll for one snapshot of the market, and every event has its own chat.
- **Save and restore.** The standalone desktop app can save a full session to disk and load it back.

## How it fits together

```mermaid
flowchart LR
    Console[Console app] --> Engine
    Desktop[JavaFX desktop app] --> Engine
    FX[JavaFX client] -->|HTTP / JSON| Server
    Web[React web client] -->|HTTP / JSON via local proxy| Server
    Server[Tomcat servlets + read-write lock] --> Engine[Engine: rules, pricing, accounts]
```

| Module | Role |
|---|---|
| [`Engine`](../Engine/src/engine) | Market rules, pricing, accounts and XML loading. Knows nothing about screens or HTTP. |
| [`Api`](../Api/src/api) | Request types and endpoint paths shared by the server and the JavaFX client. |
| [`Server`](../Server/src/server) | Servlets over a single engine instance. |
| [`UI`](../UI/src/ui) | Console app and JavaFX screens. |
| [`Client`](../Client/src/client) | The same JavaFX screens, talking to the server instead of a local engine. |
| [`WebClient`](../WebClient) | React + TypeScript client, plus a small Java server that can package it as one jar. |

## Design decisions

- **One interface, local or remote.** The screens depend on the [`Market`](../Engine/src/engine/service/Market.java) interface. `MarketEngine` implements it in memory and [`RemoteMarket`](../Client/src/client/RemoteMarket.java) implements it over HTTP, so the desktop screens work with either.
- **Atomic commands.** The engine has no locking of its own. [Every servlet](../Server/src/server/ApiServlet.java) takes a shared lock to read and an exclusive lock to change anything, so no client sees a half-finished trade.
- **LMSR that doesn't overflow.** The textbook cost formula reaches infinity once shares / b passes about 709. [`LmsrCalculator`](../Engine/src/engine/service/LmsrCalculator.java) factors out the larger share count first, which gives the same value without overflowing.
- **Solvent by construction.** Each LMSR event is seeded with `b · ln 2`, the most its market maker can lose.
- **Errors map to HTTP.** Engine exceptions become 400, 403, 404 or 409, with a readable message in the JSON body.

## Run it

You need **JDK 25** and **Tomcat 10.1**, plus **Node.js 18+** for the web client. All other Java libraries are in `lib/`. The bundled JavaFX jars support Windows and Apple Silicon Macs; on other systems, use the web client.

The commands below are for macOS and Linux and run from the project root. Set `CATALINA_HOME` to your Tomcat folder first.

**1. Compile**

```bash
mkdir -p out/classes
javac -cp "lib/*:$CATALINA_HOME/lib/servlet-api.jar" -d out/classes \
  $(find Engine/src Api/src Server/src UI/src Client/src -name '*.java')
cp UI/src/ui/desktop/*.fxml UI/src/ui/desktop/*.css out/classes/ui/desktop/
cp Client/src/client/*.fxml out/classes/client/
```

**2. Package and start the server**

```bash
mkdir -p out/war/WEB-INF/classes out/war/WEB-INF/lib
cp -r Server/web/. out/war/
cp -r out/classes/engine out/classes/api out/classes/server out/war/WEB-INF/classes/
cp lib/gson-*.jar lib/jaxb-*.jar lib/jakarta.*.jar lib/angus-*.jar lib/istack-*.jar out/war/WEB-INF/lib/
jar --create --file out/GuessMarket.war -C out/war .
cp out/GuessMarket.war "$CATALINA_HOME/webapps/"
"$CATALINA_HOME/bin/startup.sh"
```

The server is now at `http://localhost:8080/GuessMarket`.

**3. Open a client**

```bash
./WebClient/run.sh                                   # web client, http://localhost:3000
java -cp "out/classes:lib/*" client.ClientMain       # JavaFX client
java -cp "out/classes:lib/*" ui.Main                 # standalone desktop app, no server needed
```

New users start with a balance of 0, so add funds before trading.

## API

All paths are under `/GuessMarket/api`. Every call except login needs the session cookie that login returns.

| Method | Path | Purpose |
|---|---|---|
| POST | `/login`, `/logout` | Start or end a session |
| GET | `/me`, `/users` | The current user, or all users |
| POST | `/me/funds` | Add money to the current user's account |
| GET | `/market` | Full market snapshot |
| GET, POST | `/events` | List events, or create one |
| POST | `/events/upload` | Add events from an XML file |
| GET | `/events/status`, `/events/book`, `/events/history` | LMSR status, order book, price history |
| GET | `/events/quote` | Price a purchase before making it |
| POST | `/events/participate` | Buy shares in an LMSR event |
| POST | `/events/order`, `/events/order/cancel` | Place an order, or cancel your last waiting one |
| POST | `/events/close` | Close an event and pay the winners |
| GET, POST | `/events/chat` | Read or post chat messages |

```bash
API=http://localhost:8080/GuessMarket/api
curl -c jar -H 'Content-Type: application/json' -d '{"name":"dana"}' $API/login
curl -b jar -H 'Content-Type: application/json' -d '{"amount":1000}' $API/me/funds
curl -b jar -F file=@events.xml $API/events/upload
curl -b jar "$API/events/quote?id=1&option=0&shares=10"
```

<details>
<summary>Example <code>events.xml</code></summary>

The spellings `comision` and `inital` come from the original file format. The correct spellings also work.

```xml
<Guess-Market>
  <GM-events>
    <GM-event name="Rain in Tel Aviv">
      <description>Will it rain in Tel Aviv on Friday?</description>
      <comision type="on-purchase">5</comision>
      <GM-options>
        <GM-option>Yes</GM-option>
        <GM-option>No</GM-option>
      </GM-options>
      <GM-method>
        <GM-LMSR><b>100</b></GM-LMSR>
      </GM-method>
    </GM-event>
    <GM-event name="Bug-free release">
      <description>Will the next release ship with no bugs?</description>
      <comision type="on-close">10</comision>
      <GM-options>
        <GM-option>Yes</GM-option>
        <GM-option>No</GM-option>
      </GM-options>
      <GM-method>
        <GM-order-book allow-mint="true" inital="100" d="1"/>
      </GM-method>
    </GM-event>
  </GM-events>
</Guess-Market>
```

</details>

## Background

Built as a university Java project in four stages: console app, desktop app, client-server, then web client.
