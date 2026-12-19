# Aurora Canyon Run

An original, offline browser flight game. Thread twelve aurora gates over a river canyon, manage throttle and airspeed, avoid terrain, then land on the far north strip.

## Play

Open `game/index.html` in a desktop browser, or serve this folder with Node:

```sh
node serve.ts
```

Then visit `http://localhost:8080`.

## Controls

- Mouse drag or Left/Right: bank
- Up/Down: climb and dive
- W/S: throttle
- P: pause
- R: restart

The game uses only static files under `game/`, makes no network requests, and synthesizes its engine and gate sounds with WebAudio. `main.ts` copies the game and screenshots to the output directory and builds the judging dossier with the vendored make.fun library.

## License

MIT. See `LICENSE`.
