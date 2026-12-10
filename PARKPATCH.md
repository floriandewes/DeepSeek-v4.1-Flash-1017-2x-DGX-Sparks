# DeepSeek-v4.1-Flash rank park

This file is the park and startup behavior on `main` of this checkout. It follows `zig/patches/0069-rank-park.patch`, `scripts/park-peers.sh`, `scripts/config.sh`, and `start.sh`.

Ranks are spark-sgta (rank 0) and spark-s0 (rank 1). `TF_PARK_RANK_NODES` defaults to `0=spark-sgta,1=spark-s0`. `TF_PARK_NODES` defaults to `spark-sgta,spark-s0`. The listen port default in `scripts/config.sh` is `8890`.

## Commits on main

| Commit | Subject |
| --- | --- |
| `52b3608` | Rank park: shed weights on both ranks and keep the link up. |
| `a89b824` | models boot parked and load on request. |
| `bccdfcf` | park a resident idle recipe before this one loads weights. |
| `b22619e` | let the smoke test wait out the first parked weight load. |

There are no later commits on this fork that edit the rank-park patch for KV planning, snapshots, or window timing. Those edits exist on the GLM checkout (`b022cf3`, `021c386`, `bdcc313`) and are not in this history.

## Where the code lives

- `zig/patches/0069-rank-park.patch` adds the server park API and the engine shed / boot / restore path. The engine's empty-holder fallback string in that patch is `deepseek`.
- `scripts/config.sh` exports the `TF_PARK_*` defaults. `PORT` defaults to `8890`. `MIN_AVAIL_GIB` defaults to `112`. `MIN_AVAIL_WAIT_S` defaults to `120`.
- `scripts/park-peers.sh` is the start-time handshake. The same file is in the GLM and Inkling checkouts.
- `start.sh` sources that script and calls `park_peers` after a previous container is stopped and the port is checked, and before the memory check (`await_memory`, then `MIN_AVAIL_GIB`).

## Boot parked

`TF_PARK_BOOT` defaults to `1`. `TF_PARK_WEIGHT_GIB` defaults to `99`. The config comment says that is the room kept for the weights, 98.9 GiB a rank. `TF_PARK_AUTO` defaults to `1`. `TF_PARK_HOLDER` defaults to `deepseek`. `TF_PARK_TOKEN` defaults to empty in `scripts/config.sh`. `TF_PARK_PEERS` defaults to empty there.

`boot` returns false unless `TF_PARK_BOOT` is exactly `1`. When it is, the rank comes up with weights on disk and logs that it booted parked. A completion is what loads them (`restore`). `shed` frees the weights and leaves the process up.

`SMOKE_TIMEOUT` is set in `start.sh`, default `2700` seconds. The comment there says that is the first parked weight load. The smoke `curl` uses that timeout.

Memory is counted as MemAvailable plus the pages parked on the per-CPU lists (`scripts/memavail.sh`). If either Spark is under `MIN_AVAIL_GIB` after `MIN_AVAIL_WAIT_S`, start refuses. `MIN_AVAIL_GIB=0` skips that check. The start comment says a rank that takes all of a Spark's memory freezes the machine.

## Admin API

The patch registers the same routes as the GLM and Inkling rank-park patches:

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/admin/resident` | JSON `resident_mask`, `generating`, `lock` |
| POST | `/admin/park` | Shed the named nodes (`reload` false). |
| POST | `/admin/unpark` | Same body, `reload` true. |
| POST | `/admin/lock` | Take the holder lock. |
| POST | `/admin/unlock` | Release that holder's lock. |

If `TF_PARK_TOKEN` is empty, these paths answer `404` (`unknown path`). A missing or wrong bearer token answers `401` (`park token required`).

`GET /admin/resident` returns `{"resident_mask":N,"generating":N,"lock":true|false}`.

`POST /admin/park` requires a JSON body whose first string array is the node list, mapped through `TF_PARK_RANK_NODES`. Missing nodes array: `400`. Unknown node: `400`. Bad rank map: `500`.

`postPark` does not look at `generating`. A park POST is refused with `retry` only when `admits` is already not 0, or when `lockAcquire` fails because another holder still holds the lock. `retry` sends `503` and `{"error":{"message":"the sparks are busy; retry","type":"server_error"}}`. It does not set `Retry-After`. The same holder may nest. A lock older than four hours is treated as stale. The wait while a peer is generating is in `scripts/park-peers.sh`, which reads `/admin/resident` and does not POST `/admin/park` until `generating` is 0.

Success is `{"ok":true,"mask":N,"resident_mask":N,"mem_available":N}` with `mem_available` in bytes from `MemAvailable`. A failed shed is `500` and the process stays up.

## How start parks a resident idle peer

`park_peers` probes `127.0.0.1` for this fixed list, and skips a peer whose name equals `TF_PARK_HOLDER` or whose port equals `PORT`. DeepSeek therefore skips 8890.

| Name | Port |
| --- | --- |
| glm | 8888 |
| inkling | 8889 |
| deepseek | 8890 |
| qwen | 8891 |

`DRY_RUN=1` or `DRY=1` only logs the peers it would park. A peer whose `/health` is not HTTP 200 within 3 seconds is skipped. Qwen is only this port check; this recipe does not start it.

If `/health` is 200 and `TF_PARK_TOKEN` is empty, start fails. The token is never printed. Then:

1. `GET /admin/resident` with the bearer token (15 second cap). `404` means the process has no park API and start fails. `401` means the token was rejected. Any other non-200 sleeps 5 seconds and retries until `TF_PARK_WAIT_S` (default `3600`).
2. `resident_mask` 0 and `generating` 0: already parked.
3. `generating` not 0: log that the peer is serving a request, sleep 5 seconds, and read resident again. The park POST is not sent while a request is in flight.
4. Otherwise `POST /admin/park` with `{"nodes":["spark-sgta","spark-s0"],"holder":"<TF_PARK_HOLDER>"}` (600 second cap). Both ranks are in that one body.
5. HTTP `503`: sleep `Retry-After` seconds, or 5 if the header is absent. This engine's `503` does not send that header, so the handshake sleeps 5 seconds and retries.
6. HTTP `200`: `resident_mask` must be `0` or start fails. The log says both ranks were parked.
7. Any other status: sleep 5 seconds and retry.
8. Past the deadline, start fails. The peer was still busy after `TF_PARK_WAIT_S` seconds.

The memory check runs only after that handshake.

## How a completion waits, and the 503 it returns

`rank_park.prepare` runs before `openai.post` on a chat POST. Any error from it calls the same `retry`: HTTP `503` and `{"error":{"message":"the sparks are busy; retry","type":"server_error"}}`, with no `Retry-After` header. GLM and Inkling send a longer sentence and `Retry-After: 5` on that path. This patch does not.

When the token or `TF_PARK_NODES` is empty, park is not "enabled". If `TF_PARK_AUTO` is not `"0"` and `TF_PARK_BOOT` is `"1"`, missing ranks are loaded with `runPark(missing, true)` only when `generating` is 0. If `generating` is not 0, prepare returns `error.Busy` and the client gets the chat `503`. This branch does not call peers.

When park is enabled, `generating != 0` is the same chat `503`. Otherwise the process locks under `TF_PARK_HOLDER`. Missing ranks with auto-load on cause a `POST /admin/park` to each base URL in `TF_PARK_PEERS`, then a reload of the missing ranks. Auto-load off with ranks missing returns `error.Parked` and the same chat `503`. A peer that is not up is logged and left alone. A peer `409` or `503` is retried up to 100 times with a 3 second sleep. That in-process client does not read `Retry-After`. It calls `client.fetch` and treats a fetch error as the peer not being up. It does not set the 1800 second fetch timeout used by the GLM and Inkling patches. The shell handshake does parse `Retry-After`. Another peer status fails the completion.

## llmodem on gold

llmodem is not in this repo. On gold, `/home/fd/llmodem` commit `91eb844d52062667ed163832d2924a877721fc4e` treats a base URL containing `:8888`, `:8889`, `:8890`, or `:8891` as a Spark park endpoint (`_spark_park_endpoint`). `_PARK_WAIT_S` is `600.0` seconds.

HTTP `503` from one of those four ports becomes `_UpstreamBusy`. llmodem reads `Retry-After`, and uses 5 when the header is missing or not a number. This recipe's `503` has no header, so the wait starts at 5 seconds. It retries the same model. The sleep is `min(15, max(1, Retry-After))`, shortened so it does not run past 600 seconds. The log line is `park wait: <endpoint> still busy for <model>`. After 600 seconds, or if response content was already sent, it stops (`_park_still_busy`) and does not change model. Other upstreams still fail over on `503`.

`_gated_spark` holds a second Spark chat until the one already on a Spark returns. The waiter is not forwarded and is not given a different model. If no park-wait time is left, it takes the still-busy path.
