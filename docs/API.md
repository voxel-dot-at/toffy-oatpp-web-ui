# HTTP API between this UI and `toffy-oatpp`

Every network call this front end makes, and what the server side actually does
with it. Server references are `file:line` in the `toffy-oatpp` repository
(branch `main`, commit `53e32a5`), so the contract can be re-checked instead of
trusted.

Read the **Gaps** section before writing new client code: several assumptions
the current UI makes are not true, and one whole feature (socket.io push) has no
server at all.

---

## 1. Topology

```
dev:    browser → vite :5173 ──/api proxy──> toffy_oatpp :8000
prod:   browser → toffy_oatpp :8000  (serves the built UI itself)
```

| Fact | Value | Where |
|---|---|---|
| Listen address | `0.0.0.0:8000`, IPv4 | `toffy-oatpp/src/webapi/webApi.cpp:127` |
| Dev proxy | `/api` → `http://localhost:8000` | `vite.config.ts:16-18` |
| Static root | `webRoot + pathTail`, default `"./web/"` (relative to the **server's** CWD) | `toffy-oatpp/include/toffy_oatpp/globals.hpp:48`, `src/webapi/controller/staticContentsController.hpp:74,96` |
| Static route | catch-all `GET *`, `index.html` for empty path and for trailing `/` | `staticContentsController.hpp:66,77-83` |
| Swagger UI | `/swagger/ui`, needs **both** `-DTOFFYOATPP_WITH_SWAGGER=1` at build and `enableSwaggerUi` at runtime (default `true`) | `webApi.cpp:94-100`, `globals.hpp:50`, `src/globals.cpp:73` |
| CORS | **none** — no `Access-Control-*` header is set anywhere in `toffy-oatpp` | grep over `src/`, `include/` |
| Auth | none | — |

Because there is no CORS and the server binds `0.0.0.0`, the UI must be
same-origin with the API: in development that is the vite proxy, in production
it is the static catch-all. To deploy a build, copy `dist/*` into `<cwd>/web/`
of the process running `toffy_oatpp`.

The web API is started by the `boxes` app / `test_oatpp` when `WEBAPI` is not
`0` (`toffy-oatpp/app/test_oatpp.cpp:71`); `WEBAPI=0` disables it.

---

## 2. `GET /api/frame/{path}` — the live images

`frameInfoController.hpp:440`. This is the endpoint that carries the camera
picture; the UI calls it in a loop (`src/views/HomeView.vue:38` depth, `:59`
amplitude), it is not a push channel.

* `path` is **not** a file. Only two values mean anything: `depth` and `ampl`
  (`:601-603` arms the compressor, `:615-618` picks `api.depthJpeg` /
  `api.amplJpeg`).
* Response is `image/jpeg`, chunked straight out of the shared buffer
  (`:632-645`).
* Rate is capped by the wait strategy: if the frame counter has not changed the
  read callback re-arms after 20 ms, i.e. ≈50 fps ceiling (`:607-609`, comment
  in source says a frame-arrival estimate would be better).
* **Unknown `path` → HTTP 200, `Content-Type: image/jpeg`, zero bytes.** The
  server logs `Invalid jpeg path: {}` (`:621`) and returns nothing; there is no
  404. A typo in the URL looks like a broken/empty camera, not a bad request.
* No image ready yet → same shape, log `NO DATA for {}` (`:627`).
* 404 comes only from the controller-level guard, when no frame source is
  attached at all (`:447`).

```sh
curl -o /tmp/depth.jpg http://localhost:8000/api/frame/depth
file /tmp/depth.jpg                       # JPEG, or empty if the camera is off
curl -si http://localhost:8000/api/frame/deptch | head -1   # 200 + empty body (see above)
```

## 3. Frame metadata (streamed JSON, currently unused by this UI)

`GET /api/frame/info` (`:76`) and `GET /api/frame/meta` (`:105`). Both use
`ReadCallback` bodies that block until the frame counter advances, so each
request returns exactly one JSON object per camera frame at ≤50 fps. They are
the natural feed for a live display, and no client code calls them — the socket
handlers were written for that role (see Gaps).

`GET /api/frame/info` → `FrameDto` (`include/toffy_oatpp/webapi/dto/frameDto.hpp:38-46`):

```json
{ "fc": 12345, "mainTemp": 41, "ledTemp": 38 }
```

`GET /api/frame/meta` → `FrameMetaDto` (`frameDto.hpp:49-57`):

```json
{ "slots": [ { "name": "b1", "dt": 12, "desc": "..." } ],
  "mats":  [ { "name": "b1", "dt": 12, "desc": "..." } ],
  "fields": [ "..." ] }
```

`SlotInfoDto` fields are `name: String`, `dt: Int32`, `desc: String`
(`frameDto.hpp:29-31`); `mats` is filled from the same loop that builds `slots`
(`frameInfoController.hpp:552-559`).

Both endpoints declare `addResponse<Int32>` in their `ENDPOINT_INFO`
(`:74`, `:103`) which is wrong metadata — the body is the object above. Do not
generate a client from the swagger document for these two.

## 4. BTA camera settings

Controller: `btaAdapterController.hpp`. All values come from the live sensor
(`BtaWrapper`), so without a camera they are meaningless or fail.

| Method + path | Line | Returns |
|---|---|---|
| `GET /api/bta` | `:69` | `BtaSettingsDTO` object (below) |
| `GET` / `POST /api/bta/integrationTime[/{time}]` | `:106`, `:133` | integer, µs |
| `GET` / `POST /api/bta/frameRate[/{rate}]` | `:178`, `:206` | fps |
| `GET` / `POST /api/bta/modulationFrequency[/{freq}]` | `:251`, `:279` | MHz |
| `GET` / `POST /api/bta/globalOffset[/{offset}]` | `:324`, `:352` | float |

`GET /api/bta` → `BtaSettingsDTO` (`include/toffy_oatpp/webapi/dto/btaDto.hpp:29-61`):

```json
{ "connected": true,
  "integrationTime": 100,
  "modulationFrequency": 20,
  "frameRate": 15.0,
  "globalOffset": 0.0 }
```

Field types: `connected: Boolean`, `integrationTime: UInt32`,
`modulationFrequency: UInt32`, `frameRate: Float32`, `globalOffset: Float32`.

The single-value `GET`s and the setters answer with the value they now hold, as
a plain JSON number.

## 5. BTA register access

| Method + path | Line | Notes |
|---|---|---|
| `GET /api/bta/reg/{addr}` | `:398` | → `Int32` (JSON number) |
| `POST /api/bta/reg/{addr}/{value}` | `:445` | → written value |

`{addr}` and `{value}` are parsed with `strtol(..., 0)`
(`:415`, `:463`), so `0x1f`, `0b101`, `017` and decimal all work; a value that
does not parse yields `400 Invalid register address` (`:419`, POST `:467`). A failure inside
the register transaction yields `400 Error processing register address` (`:432`).
This is the only part of the API that validates its path parameters properly.

This UI sends a decimal number because it converts first
(`src/views/BtaView.vue:42-45`: `parseInt(x, 16)` when the input starts with
`0x`), which is equivalent — hex would have been accepted too.

## 6. Image windowing (min/max used for display scaling)

| Method + path | Line | Payload |
|---|---|---|
| `GET /api/frame/depthMinMaxVal` | `:135` | `MinMaxDto` → `{ "minVal": <float>, "maxVal": <float> }` |
| `GET /api/frame/amplMinMaxVal` | `:166` | same |
| `GET /api/frame/depthMinVal` | `:197` | JSON **string**, e.g. `"1234.500000"` |
| `GET /api/frame/amplMinVal` | `:224` | JSON **string** |
| `GET /api/frame/depthMaxVal` | `:319` | JSON **string** |
| `GET /api/frame/amplMaxVal` | `:346` | JSON **string** |
| `POST /api/frame/depthMinVal/{minVal}` | `:253` | JSON **string** of the stored value |
| `POST /api/frame/amplMinVal/{minVal}` | `:287` | idem |
| `POST /api/frame/depthMaxVal/{maxVal}` | `:375` | idem |
| `POST /api/frame/amplMaxVal/{maxVal}` | `:408` | idem |

`MinMaxDto` is `minVal: Float32`, `maxVal: Float32` (`frameDto.hpp:60-65`).
Prefer the `*MinMaxVal` pair: it is typed, and the single-value endpoints return
`oatpp::String(std::to_string(value))` (GETs at `:210`, `:237`, `:332`, `:359`;
POSTs at `:271`, `:305`, `:392`, `:425`) — a quoted string carrying a
decimal, while `ENDPOINT_INFO` announces `Int32`. `Object.assign(...)` plus
`.toFixed(3)` in the UI hides this (`HomeView.vue:95-100`), but a strictly
typed client will not want to write `as number` over it.

**GET and POST do not touch the same field.** `GET /api/frame/depthMinVal` reads
`api->depthSettings.minVal` (`:207`); `POST /api/frame/depthMinVal/{v}` writes
`api->depthSettings.ui_minVal` (`:266`). Reading back after a write returns a
different variable than the one that was set. Verify against
`toffy::DisplaySettings` before building a control loop on this pair.

---

## 7. Gaps and defects (measured, not assumed)

1. **There is no socket.io server.** The client opens
   `io("ws://localhost:8000/cam", {transports:["websocket"]})`
   (`src/main.ts:28`) and registers `connect`, `disconnect`, `error`, `message`,
   `cam`, `fi` (`src/views/HomeView.vue:328-360`), but neither `toffy-oatpp` nor
   `toffy` implements socket.io or any WebSocket route — grep for
   `websocket` / `/cam` in `src/`, `include/`, `app/` returns nothing. Those six
   handlers can never fire. Live images work only because the views poll
   `/api/frame/depth` and `/api/frame/ampl`; `cam` and `fi` were presumably meant
   to carry frames and `frame/info`. Treat this UI as HTTP-polling, and either
   delete the socket code or build the server side (oatpp has WebSockets, and
   `/api/frame/info` already produces per-frame JSON).
2. **Unknown `/api/frame/{path}` returns 200 with an empty JPEG** instead of
   404 (`frameInfoController.hpp:623`).
3. **`GET`/`POST` min/max asymmetry**: `minVal` vs `ui_minVal` (§6).
4. **Unvalidated numeric POSTs**: `std::stod(minValStr->c_str())` with no
   `try`/`catch` (`:265`, `:299`, `:386`, `:419`). `POST /api/frame/depthMinVal/abc`
   throws inside an async handler instead of producing `400`, unlike the register
   endpoints. Client-side input validation is currently the only guard.
5. **Null check after use in all 11 BTA handlers.** The pattern is
   `BtaWrapper* s = self->bta->getSensor();` on the line before
   `if (!self->bta)` (e.g. `:77-78`, `:114-115`, `:142-144`, `:186-187`; 11
   occurrences of each). The guard cannot help; if `bta` is null the
   dereference has already happened.
6. **Swagger metadata lies for 6 endpoints**: `frame/info`, `frame/meta` and the
   four single min/max `GET`s declare `Int32` but return objects or quoted
   decimals.
7. **Static catch-all has an admitted path-traversal TODO**
   (`staticContentsController.hpp:86`: `// TODO: check jail escape sequences.`)
   and `webRoot` is a relative path. Combined with the `0.0.0.0` bind and no
   auth, this is a lab service, not something to expose.
8. **`memcpy(buffer, ss.c_str(), len + 1)` in the two metadata callbacks**
   (`:515`, `:568`) copies `len+1` bytes without checking `count`. It works with
   oatpp's buffer sizes; it is an overrun waiting for a smaller one.

## 8. What this UI actually calls

For completeness — the seven server groups the current code exercises
(`grep -rn "api/" src`):

| Client site | Endpoint |
|---|---|
| `BtaView.vue:25`, `HomeView.vue:80` | `GET /api/bta` |
| `BtaView.vue:48` | `GET /api/bta/reg/{addr}` |
| `BtaView.vue:80` | `POST /api/bta/reg/{addr}/{value}` |
| `BtaView.vue:99` | `POST /api/bta/{setting}/{value}` |
| `HomeView.vue:38,59` | `GET /api/frame/depth`, `/api/frame/ampl` |
| `HomeView.vue:95,113` | `GET /api/frame/{depth,ampl}MinMaxVal` |
| `HomeView.vue:133-142` | `GET /api/bta/{integrationTime,frameRate,modulationFrequency,globalOffset}` |
| `HomeView.vue:167-198` | `GET /api/frame/{depth,ampl}{Min,Max}Val` |
| `HomeView.vue:223-232` | `POST /api/bta/{setting}/{value}` |
| `HomeView.vue:260-294` | `POST /api/frame/{depth,ampl}{Min,Max}Val/{value}` |

Never called: `GET /api/frame/info`, `GET /api/frame/meta`.

The `as number` / `as string` annotations at those call sites are compile-time
only and mostly wrong (`/api/bta` is an object, the register value is a number),
but harmless: the code feeds the results into `Object.assign` or a display
field, so nothing breaks at runtime. Do not copy them into new code — the shapes
above are the truth.
