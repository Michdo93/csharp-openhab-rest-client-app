# csharp-openhab-rest-client test app

A single web page that calls every method of
[csharp-openhab-rest-client](https://github.com/Michdo93/csharp-openhab-rest-client) 2.0.1 –
153 REST methods and 25 event streams – through the
[backend](https://github.com/Michdo93/csharp-openhab-rest-client-backend).

- the method list (classes, parameters, defaults) comes from the backend (`GET /api/methods`),
  one input per parameter, `*` marks required ones
- results exactly as the C# library returns them: JSON, `{"message":"OK"}`, `{"error":"..."}`
- "Alle Abfragen" runs every reading method of a class without required parameters
- event streams (`Events.GetEvents`, `ItemEvents.*`, `ThingEvents.*`, …) with their filters

Open `index.html` in the browser (or via GitHub Pages), wake up the backend, enter the address
of openHAB and an API token (or myopenHAB e-mail and password) and connect. The page sends the
credentials only to the backend; for a backend of your own change `BACKEND` at the top of the
script.

## License

MIT – see [LICENSE](LICENSE).
