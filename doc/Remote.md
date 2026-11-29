# Remote control

How to control `lock_in+pid_square` **v2.0.13** (branch `master`; v2.0.13: the params of the C controller go to `POST /lock_in+pid_square/data`, which does not leave connections open, see [`/data`](#data-the-scope-of-the-c-controller)) from a program, without the web page. The registers are
described in [FPGA.md](FPGA.md); the meaning of each instrument in [App.md](App.md).

The HTTP API, the C tools and the Python client are the ones of `lock_in+pid_harmonic` v2.3.18 with the names and
offsets of this App (square generator `gen_mod_sqp` / `gen_mod_phase_sq`, square lock-in `sqX_28` / `sqY_28` /
`sqF_28`, `lpf_sq` / `lpf_sqF`, `sg_amp_sq` / `sg_amp_sqF`) and square helpers in `control_finn.py`.
Version numbers "v2.3.x" in this page refer to the history of lock_in+pid_harmonic, from which this code comes
(this App starts at 2.0.0 with all of it).

- [Options](#options)
- [HTTP API](#http-api)
  - [`/lock`: lock module registers](#lock-lock-module-registers)
  - [`/osc`: oscilloscope registers and memory](#osc-oscilloscope-registers-and-memory)
  - [`/data`: the scope of the C controller](#data-the-scope-of-the-c-controller)
  - [Other endpoints](#other-endpoints)
  - [Known issue of the Ecosystem: `POST /data` leaves connections open](#known-issue-of-the-ecosystem-post-data-leaves-connections-open)
- [Python with `requests` only](#python-with-requests-only)
- [Python with `control_finn.py`](#python-with-control_finnpy)
  - [Connection and registers](#connection-and-registers)
  - [Oscilloscope acquisitions](#oscilloscope-acquisitions)
  - [Lock-in, PID, ramp and lock helpers](#lock-in-pid-ramp-and-lock-helpers)
  - [`POST /data` made by each function](#post-data-made-by-each-function)
- [Recipes](#recipes)
  - [Configure the lock-in](#configure-the-lock-in)
  - [Configure a PID and the ramp](#configure-a-pid-and-the-ramp)
  - [Close and check a lock](#close-and-check-a-lock)
  - [Read an oscilloscope acquisition](#read-an-oscilloscope-acquisition)
  - [Streaming](#streaming)
- [Running on the board: `c/` and `py/`](#running-on-the-board-c-and-py)
- [SSH version (deprecated)](#ssh-version-deprecated)
- [Coexistence with the web page](#coexistence-with-the-web-page)

## Options

| Way | Where it runs | Status |
|---|---|---|
| **HTTP API** (`/lock`, `/osc`) + Python (`requests`, `control_finn.py`) | any computer on the network | **recommended** |
| `c/lock`, `c/osc`, `py/*.py` | on the Red Pitaya (SSH) | for scripts on the board, e.g. `py/lock_from_registers.py` |
| SSH version (`resources/remote_control/shh_version`, `control_hugo.py`) | computer, through SSH | deprecated, kept for specific cases |

The web page does not need to be open: the App only has to be **loaded** (FPGA image of this App in the
PL). The App is loaded by opening its page once (or by `http://rp-XXXXXX.local/bazaar?start=lock_in+pid_square`).
Do not use the endpoints while another App is loaded: `c/lock` and `c/osc` access the FPGA addresses
directly.

The whole HTTP remote control (registers, scope acquisitions, PID, ramp, square lock-in, lock) works on
Ecosystem 2.0. With this App it was tested on RP2 (2.0.0-5 and 2.0.0-6, `reportes/lock-in_pid_sq.md` step 5):
`example_usage.py` cell by cell up to the streaming cell, **15/15 cells OK, 0 warnings** (frequencies 10 kHz,
31.25 MHz and 50 kHz, phase 90°, filters, `get_XY`, PID, ramp, lock by time / level / now and release), exact
writes above $2^{24}$ through `/lock`, and `py/lock_from_registers.py` on the board. The code common with
lock_in+pid_harmonic was also tested there in v2.3.15-2.3.18 (`reportes/lock-in_pid_h.md`).

## HTTP API

The endpoints are defined in `lock_in+pid_square/nginx.conf` (Lua blocks). Base URL:

```
http://rp-XXXXXX.local/lock_in+pid_square/
```

### `/lock`: lock module registers

`GET /lock_in+pid_square/lock?<query>` runs `/opt/redpitaya/www/apps/lock_in+pid_square/c/lock` with the
query as arguments and returns its output as plain text, one line `name:value` per register:

| Query | Command run | Effect |
|---|---|---|
| (none) | `c/lock` | read all the 91 registers |
| `?in1` or `?in1=` | `c/lock in1` | read `in1` |
| `?aux_A=5` | `c/lock aux_A 5` | write 5 to `aux_A` and read it back |
| `?oscA_sw=12&in1&in2` | `c/lock oscA_sw 12 in1 in2` | several reads and writes (order not guaranteed); 12 = `sq_ref` |

Rules (from `nginx.conf` and `c/lock.c`):

- Only names matching `[A-Za-z0-9_]+` and **integer** values (`-?[0-9]+`) are passed to the shell; other
  arguments are silently dropped (e.g. `?aux_A=0.5` does nothing). Since v2.3.10 a name without `=` reads.
- The arguments come from a Lua table, so **the order of several arguments in one request is not
  guaranteed**. When the order matters (e.g. the two writes of a lock request) use one request per write.
- Values are decimal. Signed registers accept negative values (two's complement is done by the FPGA).
  Unsigned 32-bit registers accept 0..4294967295 (e.g. `stream_ip`, `lock_trig_time`, `gen_mod_sqp`,
  `gen_mod_phase_sq`), written exactly (`gen_mod_sqp` = 16789561 read back unchanged on the board); a negative value is
  rejected for unsigned registers narrower than 32 bits.
- Errors (answer text, HTTP 200): `ERROR: parameter 'x' not found` (stops at the unknown name),
  `ERROR: <name> is read-only and cannot be written`,
  `ERROR: <name> is not a signed register and you tried to sed value -1`.
- `c/lock` prints signed registers as `int32` and unsigned ones as `uint32`.
- `GET` requests (`/lock`, `/osc`, `/calib`, ...) do not leave open connections on the board (unlike
  `POST /data`, [below](#known-issue-of-the-ecosystem-post-data-leaves-connections-open)).

Example:

```bash
curl "http://rp-XXXXXX.local/lock_in+pid_square/lock?lock_status&lock_control"
# lock_status:4362
# lock_control:1362
```

The register list (name, index, signed, read-only, min, max) is served at
`/lock_in+pid_square/c/lock.txt` (see [FPGA.md](FPGA.md#register-description-files-locktxt-osctxt)). The offsets
of this App differ from lock_in+pid_harmonic from `0x054` on: always address registers **by name**.

**Reading live signals.** Up to v2.3.16, about 2-3 % of the bus reads of a signal that changes on every clock
(`in1` while it crosses zero, `oscA` showing `in1`) returned 32 bits of garbage (e.g. `0x0118c9c1`), out of the
14-bit range. This App has the fix of v2.3.17 from the start: the reads are exact (0 bad reads in $8\cdot 10^{6}$ dense
reads on the board with lock_in+pid_harmonic v2.3.17, `reportes/lock-in_pid_h.md`; cause and fix in
[FPGA.md](FPGA.md#lock-module-0x40600000)). The value
read is the one of the clock before the read (one more clock of latency, bus reads only).

### `/osc`: oscilloscope registers and memory

`GET /lock_in+pid_square/osc?<query>` runs `c/osc` the same way, on the 21 registers of the scope listed
in `/lock_in+pid_square/c/osc.txt`: `conf`, `TrgSrc`, `ChAth`, `ChBth`, `TrgDelay`, `Dec`, `CurWpt`,
`TrgWpt`, `ChAHys`, `ChBHys`, `AvgEn`, `PreTrgCnt`, `ChAEqFil1..4`, `ChBEqFil1..4` and, since v2.3.15,
**`TrgUnlock`** (index 37, offset `0x94`, write 1; reads 0).

- `?Dec&conf=2`: read `Dec`, write 2 to `conf` (reset of the write state machine).
- `?TrgUnlock=1`: unlock the trigger of the 2.0 scope (see below).
- `?dump`: 16384 lines `:<chA>:<chB>` with the content of both sample buffers (14-bit signed, in buffer
  order, not rotated), followed by the 21 registers `name:value`. The trace starts after the write pointer:
  rotate with `CurWpt` and place t = 0 with `TrgWpt` (see `control_finn.py` `Osc.curv()` and the
  [recipe](#read-an-oscilloscope-acquisition)).

**Triggered acquisition on the 2.0 scope.** The scope of the 2.0 FPGA **locks its trigger after every
trigger** (`TrgSrc` bit 5 reads 1) and ignores new triggers until 1 is written to `TrgUnlock` (0x94,
`rp_scope_cfg.v` l. 227). Up to v2.3.14 `c/osc` could not write it, so an acquisition armed through `/osc`
never triggered again; since v2.3.15 the sequence is the same as the one of the C controller
(`src/fpga.c` `osc_fpga_set_trigger()`, `osc_fpga_triggered()`):

1. `conf=2` (reset), then `Dec`, `TrgDelay` (= 16384 − samples before the trigger), `ChAth`/`ChAHys`, `AvgEn`, ...
2. `conf=1` (arm) and wait for the pre-trigger samples (`samples_before · 8 ns · Dec`).
3. `TrgUnlock=1`, then `TrgSrc=<source>` (1 now, 2/3 ch A rising/falling, 4/5 ch B, 6/7 external = lock trigger).
4. End of the acquisition: `conf` bit 4 = 1 on the 2.0 scope (on the 0.9x scope: `TrgSrc` = 0 and `conf`
   bit 2 = 0). `TrgSrc == 0` alone is not a valid test on 2.0 (bit 5 stays at 1 after the trigger).
5. `?dump`.

Before acquiring, stop the scope of the C controller, otherwise its worker re-arms the same scope with the
`Dec`/`TrgDelay` written by you and the trace mixes both acquisitions (next section).

### `/data`: the scope of the C controller

After `bazaar?start` the C controller (`controllerhf.so`) keeps acquiring in **Auto with no web page
open**, on the same scope. It is stopped by setting its trigger mode to **Single** (`trig_mode` = 2: the
worker resets and configures the scope once and then does not arm it; `src/main.c` `rp_set_params()`,
`src/worker.c`), which is what a Single acquisition of the page does:

```bash
# v2.0.13: endpoint of the App (no connection left open on the board)
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"datasets":{"params":{"trig_mode":2}}}' http://rp-XXXXXX.local/lock_in+pid_square/data
# {"app":{"id":"lock_in+pid_square","version":"2.0.13-..."},"datasets":{"params":{..., "trig_mode":2, ...}},"status":"OK"}
# before v2.0.13 (or if the one above answers 404/405): the /data of the Ecosystem, same JSON (leaks 1 fd per POST)
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"datasets":{"params":{"trig_mode":2}}}' http://rp-XXXXXX.local/data
```

**v2.0.13: `POST /lock_in+pid_square/data`** (port of lock_in+pid_harmonic 2.3.34). A location of the `nginx.conf` of the App
(`lua/data.lua`, LuaJIT FFI) calls `rp_lua_data()` (`src/lua_data.c`) of the `controllerhf.so` loaded by the
Ecosystem: the same JSON in and out as `POST /data`, but the request is finalized by nginx (no connection left open,
see the [known issue](#known-issue-of-the-ecosystem-post-data-leaves-connections-open)), and the body is read whole (no
problem with headers and body in two TCP segments, no 600 B limit). Differences with `POST /data`:

- if this App is not the one the Ecosystem runs it answers `{"app":{"id":"<running App or ''>"},"status":"ERROR",
  "reason":"Application not loaded (lock_in+pid_square)[; loaded: <id>]"}` and applies nothing (`POST /data` applies the params to
  whatever App is loaded);
- a body that is not JSON / without `datasets.params`: `status` `ERROR` with `reason` (`POST /data` never answers);
- more than `PARAMS_NUM` params: `status` `ERROR`, `reason` `Too many parameters`, nothing applied;
- numbers sent as strings (`"2"`) are taken too.

It exists only after nginx has read the new `nginx.conf`: **restart nginx after installing the App**
(`systemctl restart redpitaya_nginx`). Before that, and on 2.0.12 and older, it answers 404 (or 405): the page and
`control_finn.py` then use `POST /data` as before. The `/data` of the Ecosystem still works for old clients.

`trig_mode` 0 gives the scope back in Auto, 1 in Normal; `{}` (empty params) only reads. Rules found on the
board (v2.3.16):

- Use **only POST** (`/lock_in+pid_square/data`, or `/data`). `GET /data` with another 2.0 App loaded crashes the nginx worker; check
  `app.id` in the answer of a POST before acting.
- The `/data` handler of the Ecosystem (nginx module of Red Pitaya) only reads the body that arrives **in the
  same TCP segment as the headers**. `curl` does so; Python `requests` / `http.client` send headers and body
  in two `send()` calls, and ~30 % of their requests got no answer. `control_finn.py` sends the whole request
  in one `send()` (`_post_json_one_send()`, own socket, `Connection: close`, 0.8 s per attempt and 2 retries:
  `DATA_TIMEOUT`, `DATA_RETRIES`).
- Every `POST /data` leaves one open connection on the board: see the next sections. `POST /lock_in+pid_square/data`
  (v2.0.13) does not, and reads the body whole (the one-send rule is not needed there; `control_finn.py` keeps it).

### Other endpoints

| Endpoint | Answer |
|---|---|
| `/lock_in+pid_square/calib` | output of `/opt/redpitaya/bin/calib -rv` (calibration constants, `NAME = value` lines; on OS 2.04 it prints the v1 names, e.g. `FE_CH1_FS_G_HI = 42949672`, `FE_CH1_DC_offs = 0`, v2.3.15 test) |
| `/lock_in+pid_square/get_ip` | IP of the client |
| `/lock_in+pid_square/streaming` | starts `c/streaming` (see [Streaming](#streaming)); answers `OK` |
| `/lock_in+pid_square/check_streaming` | `0` if `c/streaming` is running, `1` if not |
| `/lock_in+pid_square/restart_server` | restarts the nginx of the board (`systemctl restart redpitaya_nginx`) |

### Known issue of the Ecosystem: `POST /data` leaves connections open

On Ecosystem 2.0 (OS 2.04-35) **every `POST /data` leaves one connection in CLOSE-WAIT** in the nginx worker of
the board: the handler answers `Connection: close` but never closes the socket. It happens with `curl`, Python
and the web page itself; `GET` requests do not leak (measured on RP2, `devAgent.md` problem 55). The worker
has 1024 file descriptors (`worker_connections 1024`), so after about 1000 POST since nginx was (re)started
**the web server of the board stops answering** (also the page and the main menu) until nginx is restarted.
This is not a bug of the App and is not fixed (it should be reported to Red Pitaya, module `ngx_http_rp_module`).

**Since v2.0.13 the App avoids it** (port of lock_in+pid_harmonic 2.3.34): the page and `control_finn.py` post to
`/lock_in+pid_square/data` ([above](#data-the-scope-of-the-c-controller)) and fall back to `/data` only when that endpoint answers 404/405 (nginx not
restarted after the install). Old clients that post to `/data` still leak; the bug is still in the Ecosystem (also on OS 2.07).

- How many: count them on the board with `ss -tn state close-wait '( sport = :80 )' | tail -n +2 | wc -l`.
  The web page makes one POST per change and 5-9 per Config → load; in the tests 15 config loads raised the
  count by ~100.
- Release them by restarting nginx: `ssh root@rp-XXXXXX.local systemctl restart redpitaya_nginx` (or
  `GET /lock_in+pid_square/restart_server`, which is a GET and does not leak). This unloads the C controller:
  open the page again or call `bazaar?start=lock_in+pid_square`, which **reloads the FPGA image** (registers
  back to their reset values, an active lock is lost). Whether the FPGA (and a running lock) is affected by the
  nginx restart alone, before the `start`, has not been checked: **a confirmar**.
- `control_finn.py` keeps `POST /data` to the minimum ([table](#post-data-made-by-each-function)); `rp.osc.post_count`
  counts the ones made by a script.

## Python with `requests` only

A minimal client for the registers, enough for most scripts (for `POST /data` use `control_finn.py` or
`curl`, see above):

```python
import requests

URL = 'http://rp-XXXXXX.local/lock_in+pid_square'

def lock_get(*names):
    """Read lock registers; returns a dict name -> int."""
    r = requests.get(f'{URL}/lock', params={n: '' for n in names}, timeout=5)
    r.raise_for_status()
    if 'ERROR' in r.text:
        raise ValueError(r.text)
    return {k: int(v) for k, v in (l.split(':') for l in r.text.strip().split('\n'))}

def lock_set(name, value):
    """Write one lock register (integer) and return the value read back."""
    r = requests.get(f'{URL}/lock', params={name: int(value)}, timeout=5)
    r.raise_for_status()
    if 'ERROR' in r.text:
        raise ValueError(r.text)
    return int(r.text.strip().split(':')[1])

print(lock_get('in1', 'in2', 'lock_status'))
lock_set('aux_A', 820)          # 820 counts = 100 mV
```

`requests` resolves the host name in every request; on some PCs a `.local` (mDNS) lookup took up to 3.7 s
from time to time (`reportes/lock-in_pid_h.md`, v2.3.16-2.3.17). For long loops use the IP of the board, or
`control_finn.py`, which resolves the name once.

## Python with `control_finn.py`

`resources/remote_control/http_version/control_finn.py` (Python ≥ 3.8 with `requests`, `numpy` ≥ 1.24 and, for
plots, `matplotlib`; tested with Python 3.11, NumPy 1.26, Matplotlib 3.10) wraps the API. `example_usage.py` in
the same folder runs every feature cell by cell (`#%%` cells for Spyder / VS Code / IPython; the URL can be
given in the environment variable `RP_URL`). Every function has a docstring (`help(rp.acquire)`).

### Connection and registers

```python
from control_finn import RedPitayaApp, reg_labels, WebScopeNotStopped, AcquisitionTimeout

rp = RedPitayaApp('http://rp-XXXXXX.local/lock_in+pid_square/?type=run')   # URL copied from the browser
rp.ip                             # IP used for all the requests (host name resolved once)

rp.lock.aux_A                     # read one register
rp.lock.aux_A = 5                 # write one register (integers only)
rp.lock.oscA_sw = 'sq_ref'        # selectors accept the labels of the UI (reg_labels)
rp.lock.get()                     # dict with all the lock registers
rp.lock.get('in1 in2 error')      # several registers
rp.lock.set({'aux_A': 0, 'aux_B': 0})
rp.osc.get()                      # all the scope registers
```

**Name resolution (v2.3.17).** The host name of the URL (e.g. `rp-XXXXXX.local`) is resolved **once**, when
the object is created (`RedPitayaApp`, or a standalone `Lock(url)` / `Osc(url)`), and every request (the GETs
and the one-send `POST /data`) goes to that IP with the original name in the `Host:` header. On the test PC
the only lookup took 3.7 s, and the following 100 requests 10-21 ms each, with no lookup
(`reportes/lock-in_pid_h.md`, v2.3.17). `rp.ip` is the address in use (`None`: the name is used as is),
`rp.resolve()` resolves it again (e.g. if the board got another IP from DHCP; `rp.resolve_time` is the time it
took), and `RedPitayaApp(url, resolve=False)` keeps the old behaviour (resolved by every request). IPv4 is
preferred; IPv6 only if it is not link-local. If the name can not be resolved there is a warning and the name
is used as before. An object loaded from a `.npy` file does not resolve until `rp.resolve()`.

| Method / attribute | What it does |
|---|---|
| `rp.ip`, `rp.resolve()`, `rp.resolve_time` | IP used for the requests / resolve it again / time of the last resolution |
| `rp.lock.<reg>`, `.get()`, `.set()` | read / write lock registers (names from `c/lock.txt`; labels of `reg_labels`; the old ISR label `'6 us'` is accepted as `'65 us'`) |
| `rp.osc.<reg>`, `.get()`, `.set()` | the same for the scope registers |
| `rp.calib` | constants of `/calib` (used by `curv(raw=False)` and `get_XY()` for `in1`/`in2`; otherwise 8192 counts = 1 V) |
| `rp.save_params()`, `rp.save_last_meas()`, `RedPitayaApp('<file>.npy')`, `rp.load_params()` | save registers (and the last trace) to `.npy`, open it offline, write its read/write registers back |
| `rp.streaming_prepare()`, `.streaming_start()`, `.streaming_stop()` | streaming |
| `HTTP_TIMEOUT` (10 s), `DATA_TIMEOUT` (0.8 s), `DATA_RETRIES` (2) | module constants: timeout of each GET; timeout and retries of `POST /data` |

### Oscilloscope acquisitions

```python
rp.lock.oscA_sw = 'sq_ref'; rp.lock.oscB_sw = 'sq_quad'
tt, ch1, ch2 = rp.acquire('A_rising', dec=256, trig_pos=20)      # measure + wait + curv, volts
tt, ch1, ch2 = rp.acquire('manual', dec=64, trig_pos=0.5, raw=True)
rp.lock.trig_sw = 'Scan floor'      # or 'Square mod.': one trigger per period of the square generator
tt, ch1, ch2 = rp.acquire('ext_rising', dec=1024, trig_pos=0.1, timeout=20)   # lock module trigger
rp.plot_meas()
rp.scope_auto()                   # give the scope back to the web page (Auto)
```

![acquire('A_rising', dec=256, trig_pos=20) on the board (figure of lock_in+pid_harmonic v2.3.15: harmonic references cos_ref / sin_ref; with this App the same call shows the square sq_ref / sq_quad)](.Remote/acquire_A_rising_cos_ref.png)

Board test with this App: `acquire('manual', dec=8)` → 16384 samples; with OscA = `sq_ref` and OscB = `sq_quad` at
decimation 1 the period of 4 ticks and the 1-tick quadrature delay at 31.25 MHz are seen sample by sample.

| Method | What it does |
|---|---|
| `rp.acquire(trig, dec=1, trig_pos=0.5, threshold=0, hysteresis=63, average=None, timeout=10, raw=False, stop_web_scope=None, check_web_mode=False)` | `measure(wait=True)` + `curv()`: returns `t, ch1, ch2` (t = 0 at the trigger; volts, or counts with `raw=True`) |
| `rp.osc.measure(trig, dec, trig_pos, threshold, hysteresis, average, wait, timeout, stop_web_scope, check_web_mode)` | prepare and arm an acquisition with the [sequence above](#osc-oscilloscope-registers-and-memory). `trig`: `'manual'`, `'A_rising'`, `'A_falling'`, `'B_rising'`, `'B_falling'`, `'ext_rising'`, `'ext_falling'` or 1..7; `dec` 1..1048575 (the page uses up to 524288); `trig_pos` a fraction 0..1 or the number of samples (0..16383) before the trigger |
| `rp.osc.wait(timeout)`, `rp.wait_osc_finish()`, `rp.osc.acq_done()` | wait for / test the end of the acquisition (`conf` bit 4 on 2.0); `AcquisitionTimeout` (also a `ValueError`) on timeout |
| `rp.osc.unlock_trigger()`, `rp.osc.trigger_locked()`, `rp.osc.has_unlock` | write `TrgUnlock` / read `TrgSrc` bit 5 / `c/osc` of the board knows `TrgUnlock` (warns if the App on the board is older than v2.3.15) |
| `rp.osc.dump()`, `rp.osc.curv(data=None, raw=True)` | read the buffers; `curv` returns `t, ch1, ch2` ordered and with t = 0 at the trigger |
| `rp.scope_stop(force=False)`, `rp.scope_auto('auto' \| 'normal')`, `rp.scope_mode()` (also in `rp.osc`) | stop the scope of the C controller (Single) / give it back in Auto or Normal / read its `trig_mode` (0 Auto, 1 Normal, 2 Single, `None`: no answer or another App) |
| `rp.osc.auto_stop_web_scope` (default `True`) | `measure()` / `acquire()` stop the scope of the C controller first |
| `rp.osc.post_count`, `rp.osc.scope_stop_error`, `rp.osc.web_check_reason` | number of `POST /data` attempts / why the last `scope_stop()` failed / why the cached Single was dropped |
| `rp.osc.check_not_overwritten()` | warns if `Dec`/`TrgDelay` changed after `measure()` |
| `rp.plot_meas()` | quick plot of the last trace (or of a saved file) |

**Automatic stop of the web scope (v2.3.16).** `measure()` / `acquire()` call `scope_stop()` first
(`stop_web_scope=None` takes `rp.osc.auto_stop_web_scope`, `True` by default):

1. The first time it asks the controller with `POST /data {}`; if it was not in Single it posts
   `trig_mode` = 2 and waits until the worker has reset the scope (0.25 s, then `conf` bits 0, 2, 4 = 0 and
   `CurWpt` still; at most 3 s). The Single is then remembered.
2. The next calls check it **with `GET /osc` only** (`_web_still_stopped()`): two reads of `conf`, `TrgSrc`,
   `Dec`, `TrgDelay`, `CurWpt`, `TrgWpt` 50 ms apart (`rp.osc.quiet_gap`) must be equal, and equal to the
   values at the end of the last own acquisition. If something changed (the page went back to Auto, a Single
   of the page, ...) the cache is dropped (reason in `web_check_reason`) and it posts again.
3. `scope_stop(force=True)` always asks the controller (1-2 POST).
4. With `wait=True`, after the acquisition the same GET check is repeated and a warning is given if the scope
   changed meanwhile (the data may be mixed). `check_web_mode=True` also asks `trig_mode` with one more POST.

If Single can not be confirmed (no answer after the retries, another App loaded, `trig_mode` not accepted, the
scope keeps running) `measure()` / `acquire()` raise **`WebScopeNotStopped`** (a `RuntimeError`, message =
`rp.osc.scope_stop_error`) **without touching the scope**, instead of acquiring data that could be mixed;
`rp.scope_stop()` called by hand returns `False` with a warning. Then try again, press *Single* in the page,
or acquire anyway with `stop_web_scope=False`. With the page open, `acquire()` puts it in Single (the page
shows *Mode = Single*):

![The web page in Single after an acquire() from Python (lock_in+pid_harmonic v2.3.16)](.Remote/web_page_single_by_python.png)

With this App (2.0.0-6, page without focus): `acquire()` → the page in Single ~0.2 s later; `scope_auto()` → the
page back in Auto after 1.2–1.8 s (3/3). If a field of the page has the focus the change is applied when the edit
ends.

Tested on the board with lock_in+pid_harmonic (v2.3.16-30): the first `acquire()` made 2 POST (0.67 s), the next 60 made 0 POST
(0.35-0.40 s each); the page put back in Auto between two acquisitions was detected by the GET check (2 POST,
data not mixed); with an unreachable host `WebScopeNotStopped` came after 2.4 s (3 attempts). Without the stop
(`stop_web_scope=False`, controller in Auto) 3/3 traces were mixed and `check_not_overwritten()` did not warn.

![10th acquire('manual', dec=8) in a row, no manual POST: no jump at t = 0 (lock_in+pid_harmonic v2.3.16)](.Remote/acquire_manual_dec8.png)

Limits of the checks (docstrings of `check_not_overwritten()` and `_web_still_stopped()`): a worker re-arming
with the same `Dec` / `TrgDelay` as `measure()` is not detected by `check_not_overwritten()` (only the default
stop prevents it); a worker acquiring with a very large decimation may not move `CurWpt` within 50 ms; without
a reference (`measure(wait=False)` and no `wait()`) a re-arm that has already finished with the same
`Dec`/`TrgDelay` is not seen.

### Lock-in, PID, ramp and lock helpers

Each one writes only the arguments given and returns the resulting state. The lock-in helpers are the ones of
this App (`control_finn.py` l. 1205-1415):

| Method | What it does |
|---|---|
| `rp.set_signal(sw)` | lock-in input `signal_sw` (`'in1'`, `'in2'`, `'in1-in2'`, `'sq_ref'`, `'sq_quad'`, `'sq_phas'`, `'aux_A'`, `'Ramp A'`) |
| `rp.set_freq(val)` | writes `gen_mod_sqp` (0..$2^{32}-1$): f = 125 MHz / (2·(val + 1)); 0 → 62.5 MHz (no quadrature), 1 → 31.25 MHz, 1249 → 50 kHz. Returns f in Hz |
| `rp.set_freq_hz(freq, quadrature=True)` | nearest frequency (0.029 Hz .. 31.25 MHz); with `quadrature=True` only **odd** `gen_mod_sqp` values (sq_quad exactly 90°): 31.25 MHz → 1, 50 kHz → 1249, 1 MHz → 61 (1.008 MHz); `quadrature=False` allows 62.5 MHz (→ 0). Checked on the board |
| `rp.get_freq()`, `rp.get_period()` | frequency [Hz] / period [s] from `gen_mod_sqp` |
| `rp.set_phase(val, units='ticks')` | `gen_mod_phase_sq`: delay of `sq_phas` / sqF in ticks (0..P−1, else `ValueError`), or `units='deg'` / `'rad'` with the current period: at 50 kHz `set_phase(90, 'deg')` → 625, `set_phase(np.pi, 'rad')` → 1250 (board). Returns degrees. At 31.25 MHz: steps of 90° |
| `rp.set_modulation_amplitud(val, ch='out1')` | `mod_out1` (OUT1 ± val/2 with `sq_ref`) / `mod_out2` (OUT2 ± val/2 with `sq_quad`); −1 off .. 8191. Returns the peak amplitude in V (`val/16384`) |
| `rp.set_lpf(tau_exponent=10, order=2, line='xy')`, `rp.get_lpf(line=None)` | filters: τ = 8 ns·2^tau_exponent, **tau_exponent 3..30** (64 ns .. 8.6 s), order 0..2; `line` `'xy'` (also `'ref'`, `'x'`, `'y'`, 0: `lpf_sq`), `'f'` (1: `lpf_sqF`), `'all'` or a list. Register = `order << 5 | (tau_exponent − 3)` |
| `rp.set_gain(line, amp)` | `sg_amp_sq` (`line='xy'`) / `sg_amp_sqF` (`'f'`), exponent 0..15 or label `'x32'`; returns the factor |
| `rp.get_XY(units='V', F=False)` | sqX, sqY (and sqF with `F=True`) from the 28-bit registers, read at the same instant (`read_ctrl[0]`): `sq?_28 / 2^13` counts, / 8192 for volts (with the calibration of `/calib` for in1/in2). sqX from `sq_ref` (in phase), sqY from `sq_quad`. A square input of amplitude A in phase reads A; a sine (2/π)·A·cos φ |
| `rp.set_pid(pid='A', sw, sp, kp, ki, kd, PSR, ISR, DSR, SAT, ctrl)`, `rp.get_pid(pid)`, `rp.pid_reset(pid)` | PID A / B (labels accepted: `PSR='/1024'`, `ISR='537 ms'`); `get_pid` adds `in`, `out` and the effective `enabled` from `lock_status`; `pid_reset` pulses the integrator reset |
| `rp.set_ramp(step, low, high, enable, sawtooth, direction, B_factor, reset)`, `rp.get_ramp()` | ramp registers (`step` = `ramp_step`: a **smaller** step is a **faster** ramp) |
| `rp.set_manual(ramp, pidA, pidB)` | manual enables (`lock_control` bits 4:2, the *Scan enable* / *PID A* / *PID B* buttons); a change while LOCKED releases the lock |
| `rp.lock_config(trig='time', time=None, time_ticks=None, level=None, level_V=None, signal=None, rise=True, final=('pidA',), manual=None)` | lock configuration without request: `trig` `'time'`, `'level'`, `'level_time'` or `'off'`; `time` in s (0..34.36 s) or `time_ticks`; `level` in counts or `level_V`; `final` = enables while LOCKED. **Releases an active lock** (writes the request bits as 00) |
| `rp.lock_launch(timeout=None)`, `rp.lock_now()`, `rp.lock_release()` | Trigger Lock (0→1 edge of bit 1; with `timeout` it waits for LOCKED) / Lock Now / release |
| `rp.lock_status()`, `rp.wait_locked(timeout=10)`, `rp.get_lock_control()` | decoded `lock_status` (armed, locked, enables, count) / wait for LOCKED (`AcquisitionTimeout`) / decoded `lock_control` |

**Calibration (v2.0.12):** `control_finn.py` was not changed. `rp.calib` parses `calib -rv` with the field names of
the old format 1; `curv(raw=False)` converts in1 / in2 with `(raw + FE_CHX_DC_offs) · FE_CHX_FS_G_HI` (the LV full
scale with the HV offset, **added**, whatever the range) and `get_XY(units='V')` takes `FE_CHX_FS_G_HI` of the lock-in
input (as the page, but always the LV one). The App (since v2.0.12, as lock_in+pid 2.2.17) and the official
library **subtract** the offset and use the LV offset (`FE_CHX_DC_offs_HI` in `calib -rv`) in LV, the HV full scale in
HV, and show ctrl_A / ctrl_B / out1 / out2 with the DAC full scale; so with a nonzero offset (RP2: LV +210 / −20 counts)
or in HV the volts of `control_finn.py` differ from those of the page. On a board with the universal format 5 / 6
(every STEMlab 125-14 Gen2) `calib -rv` prints other names: `rp.calib` has no `FE_CHX_FS_G_HI` and every signal falls
back to 8192 counts = 1 V. The page reads the values that the App uses from the read-only parameters `calib_status`,
`calib_in1_lv` … `calib_out2_offs` of `GET /data`. The SSH version (`control_hugo.py` `get_adc_dac_calib()` /
`set_adc_dac_calib()`, `example_calibration.py`, if present) has the same limits, and writing the EEPROM (`calib -w`)
uses format 1 with the sign of the old App: do not do it on a board with format 5 / 6, nor without a backup
(`calib -rb > backup.bin`).

### `POST /data` made by each function

Only the scope functions use `POST /data` (one connection each, + 1 per retry when there is no answer); the
register access and all the helpers of the previous table are GET requests.

**v2.0.13:** these POSTs go to `<App URL>/data` (`rp.osc.data_endpoint` = `'app'`, no connection left open); only if its
first answer is 404/405 (or not JSON: an App without it, or nginx not restarted after the install) they go to `/data` of
the Ecosystem from then on (`data_endpoint` = `'root'`, 1 fd each as before). "Application not loaded" is not a fallback.
`rp.osc.post_count` counts the attempts on whichever endpoint is in use.

| Call | `POST /data` |
|---|---|
| `scope_mode()` | 1 |
| `scope_auto()` | 1 |
| `scope_stop()` | 0 while the confirmed Single holds (GET check); otherwise 1 if the controller was already in Single, 2 if it was running. `force=True`: always 1 or 2 |
| `measure()` / `acquire()` | as `scope_stop()` (normally 0 after the first one); + 1 with `check_web_mode=True` (and `wait=True`); 0 with `stop_web_scope=False` |
| everything else | 0 |

`example_usage.py` up to the streaming cell makes about 7 POST.

## Recipes

Values in counts: 8192 counts = 1 V. The examples use `rp` of `control_finn.py`; the register writes behind
each helper are shown where they matter, with the `lock_get` / `lock_set` helpers of the
[`requests`-only client](#python-with-requests-only).

### Configure the lock-in

The lock-in of the `lock_mode` test configuration (`test_files/lock_in+pid_square__lock_mode.json`, Apps folder):

```python
rp.set_signal('in1')                              # lock-in input (signal_sw = 0)
rp.set_freq_hz(50e3)                              # gen_mod_sqp = 1249: 50 kHz, sq_quad at 90 deg
# rp.set_freq(1)                                  # 31.25 MHz (P = 4 ticks), the maximum with quadrature
rp.set_phase(0)                                   # sq_phas / sqF delay (ticks); rp.set_phase(90, units='deg') -> 625
rp.set_modulation_amplitud(100, ch='out1')        # OUT1 +-50 counts (+-6.1 mV) with sq_ref (mod_out1 = 100)
rp.set_lpf(tau_exponent=15, order=2, line='xy')   # sqX, sqY: tau = 8 ns * 2**15 = 262 us (lpf_sq = 2<<5 | 12 = 76)
rp.set_gain('xy', 'x32')                          # sqXo, sqYo gain x32 (sg_amp_sq = 5)
rp.lock.error_sw = 'sqYo'                         # error = sqYo (error_sw = 2)
rp.lock.error_offset = 0
print(rp.get_XY(), rp.get_XY(units='int', F=True))
```

`get_XY()` freezes the copies with `read_ctrl[0]`; by hand:

```python
lock_set('read_ctrl', 1)                      # freeze the copies
r = lock_get('sqX_28', 'sqY_28', 'sqF_28')
lock_set('read_ctrl', 0)
X, Y = r['sqX_28'] / 2**13 / 8192, r['sqY_28'] / 2**13 / 8192    # volts (8192 counts = 1 V), before the gain
```

The same with registers only:

```python
lock_set('gen_mod_sqp', 1249)                 # f = 125e6 / (2*(1249+1)) = 50 kHz
lock_set('gen_mod_phase_sq', 625)             # 90 deg at 50 kHz (P = 2500 ticks)
lock_set('mod_out1', 100)
lock_set('lpf_sq', 2 << 5 | 12)               # order 2, tau = 8 ns * 2**(12+3) = 262 us
lock_set('sg_amp_sq', 5)
lock_set('error_sw', 2)                       # sqYo
```

### Configure a PID and the ramp

```python
rp.set_pid('A', sw='error', sp=0, kp=-250, PSR='/1024',   # kp = -0.244 (lock_mode config since 2026-10-12)
           ki=-20, ISR='537 ms',                          # tau_i = 537 ms / 20 = 26.8 ms
           kd=0, SAT=13, ctrl=0)                          # integral term limited to +-1 V
rp.lock.out1_sw = 'ctrl_A'                                # OUT1 = PID A + ramp A (out1_sw = 12)

# ramp of the lock_mode test config: triangle +-5000 counts, step 400 -> ~64 ms
rp.set_ramp(step=400, low=-5000, high=5000, sawtooth=False, enable=True)
rp.set_manual(ramp=True, pidA=False, pidB=False)          # "Scan enable": the ramp runs, PIDs off
print(rp.get_pid('A'), rp.get_ramp(), rp.lock_status())
```

The `lock_mode` test configurations use kp −250 since 2026-10-12 (−500 before; `example_usage.py` still restores
kp −500 when it closes a lock). The same PID values lock at 50 kHz and at 31.25 MHz
([Usage.md](Usage.md#5-working-at-3125-mhz)).

Ramp period: `T = N · (step + 1) · 8 ns`, N = 2·(high − low) (triangle) or (high − low) + 1 (sawtooth)
([FPGA.md](FPGA.md#ramp-scan); up to v2.0.9 this page had the sawtooth one step short). With
`step=100, ±4000` (the ramp of `example_usage.py` before v2.3.17) the period is 12.9 ms, shorter than a
16.58 ms time trigger, which then never fires.

`control_finn.py` has no helper to set the ramp by frequency (the *freq* tab of v2.0.10 is only in the web page). The
same computation, with the formulas of [App.md](App.md#ramp-generator-scan):

```python
def ramp_by_freq(rp, f_hz, amp, off=0, sawtooth=False, **kw):
    """Ramp of amplitude amp (counts, hig - low) around off (counts) at the nearest frequency to f_hz."""
    low = int(off) - int(amp) // 2           # as the freq tab: low = off - floor(amp/2), high = low + amp
    high = low + int(amp)
    assert -8192 <= low < high <= 8191
    n = (high - low + 1) if sawtooth else 2 * (high - low)   # steps per period
    step = max(0, round(125e6 / (n * f_hz) - 1))
    f_real = 125e6 / (n * (step + 1))
    rp.set_ramp(step=step, low=low, high=high, sawtooth=sawtooth, **kw)
    return step, f_real

print(ramp_by_freq(rp, 100, 8000, enable=True))   # (77, 100.16...) as the web page (board test v2.0.10)
```

`round()` takes the nearest step, not exactly the nearest frequency as the page does (`rampStepForFreq()` compares the
two neighbouring steps); the difference is at most one step. Written through `/lock` the register takes any 32-bit
step; the web page only uses float32 integers (see [App.md](App.md#ramp-generator-scan)). The docstring of
`set_ramp()` calls `direction` the "starting direction (triangle)"; in `gen_ramp.v` a triangle always rises after the
scan floor ([FPGA.md](FPGA.md#ramp-scan)).

### Close and check a lock

The lock control is commanded only with `lock_control` and observed in `lock_status`
([`lock_control.md`](../lock_in+pid_square/doc/lock_control.md) §5). With `control_finn.py`
(the Lock cell of `example_usage.py`, which first restores the lock-in and PID A of `lock_mode`; LOCKED by time,
level and Lock Now on the board with this App, 2.0.0-5):

```python
# time trigger: 16.58 ms after the scan floor (shorter than half the ramp period), PID A on while locked
rp.lock_config(trig='time', time=16.58e-3, final=('pidA',))
st = rp.lock_launch(timeout=10)       # Trigger Lock and wait for LOCKED
print(st)                             # {'armed': False, 'locked': True, 'pidB': False, 'pidA': True, 'ramp': False, 'count': ..., 'raw': ...}

r = rp.lock.get('error_mean error_std')
mean = r['error_mean'] / 2**18
std  = max(r['error_std'] / 32 - mean**2, 0) ** 0.5    # counts (8192 = 1 V)

rp.lock_release()                     # back to the manual enables (scan running)

# level trigger: error crossing 0.1 V upwards
rp.lock_config(trig='level', level_V=0.1, signal='error', rise=True, final=('pidA',))
rp.lock_launch(); rp.wait_locked(timeout=10); rp.lock_release()
```

The same sequence with plain register writes (as `py/lock_from_registers.py`):

```python
import time

def lock_control_value(now=0, launch=0, manual=('ramp',), final=('pidA',), trig_type=1, rise=1):
    bit = {'pidB': 0, 'pidA': 1, 'ramp': 2}
    v = (now & 1) | (launch & 1) << 1
    v |= sum(1 << (2 + bit[x]) for x in manual)     # enables while not locked
    v |= sum(1 << (5 + bit[x]) for x in final)      # enables while locked
    return v | (trig_type & 3) << 8 | (rise & 1) << 10

lock_set('lock_trig_time', round(16.58e-3 / 8e-9))      # 2072500 ticks of 8 ns (0 .. 2**32-1)
# (level trigger instead: lock_trig_sw = 0 (error), lock_trig_val = 4000, trig_type = 2)
base = lock_control_value(trig_type=1)                  # 0x550 = 1360
lock_set('lock_control', base)                          # configuration without request (releases a lock)
lock_set('lock_control', base | 2)                      # arm (Trigger Lock); base | 1 = Lock Now
t0 = time.time()
while not (lock_get('lock_status')['lock_status'] >> 1 & 1) and time.time() - t0 < 10:
    time.sleep(0.01)
lock_set('lock_control', base)                          # release
```

Notes:

- A lock request needs a **0→1 edge** of bit 0 or 1: write the value without the request first. Writing
  the same value again does nothing (so the C controller rewriting registers does not disturb a lock).
- The ramp runs only if `ramp_enable` (0x0A0) is also 1.
- Changing a manual enable (bits 4:2) while LOCKED releases the lock.
- `lock_trig_time` is 32 bits unsigned since v2.3.15 (up to 34.36 s; before, values ≥ $2^{31}$ aliased). Written
  through `/lock` the value is exact; written from the web page it is rounded to float32 above $2^{24}$ ticks
  ([FPGA.md](FPGA.md#lock-control-auto-lock), note on `lock_trig_time`).
- Since v2.0.3 (FPGA) the time trigger only counts from a scan floor of a ramp that kept running: a Trigger Lock
  armed right after a release or with the ramp stopped waits for the next floor and fires at floor + time (before,
  it could fire in the middle of the scan). The `time=16.58e-3` / `timeout=10` of the examples are for the 64 ms
  scan of the test configuration; with slow ramps use a timeout longer than the period.
- On the board, `python3 py/lock_from_registers.py --trig time --time 16.58ms --set pidA` does the same
  (with `--status`, `--release`, `--now`, `--force`, `--sw`); tested with this App: LOCKED in 0.006 s, `--time 40s`
  clamped to 4294967295 and shown by the page as "T = 34.360 s" (`reportes/lock-in_pid_sq.md` step 5).

### Read an oscilloscope acquisition

`rp.acquire()` does everything (stop of the web scope, unlock, arm, wait, rotation). By hand, after an
acquisition (yours, or one made by the page, e.g. a Single or a lock capture):

```python
import numpy as np

r = requests.get(f'{URL}/osc', params={'dump': ''}, timeout=10).text.strip().split('\n')
cha = np.array([int(l.split(':')[1]) for l in r if l.count(':') == 2])
chb = np.array([int(l.split(':')[2]) for l in r if l.count(':') == 2])
reg = {l.split(':')[0]: int(l.split(':')[1]) for l in r if l.count(':') == 1}

cur, trg = (reg['CurWpt'] + 1) % 16384, reg['TrgWpt']
cha, chb = np.roll(cha, -cur), np.roll(chb, -cur)       # oldest sample first
t = (np.arange(16384) - (trg - cur) % 16384) * 8e-9 * reg['Dec']   # t = 0 at the trigger
# cha, chb in counts of the signals chosen by oscA_sw / oscB_sw (8192 = 1 V)
```

### Streaming

```python
def ip_to_reg(ip):                         # 'a.b.c.d' -> a + b<<8 + c<<16 + d<<24
    return sum(int(v) << (8 * i) for i, v in enumerate(ip.split('.')))

rp.lock.oscA_sw = 'in1'; rp.lock.oscB_sw = 'error'      # channels to stream
rp.lock.stream_ip = ip_to_reg('192.168.1.10')
rp.lock.stream_port = 6000
rp.lock.stream_rate = 128                               # decimation 128: 0.98 MS/s
rp.streaming_prepare()                                  # start c/streaming on the board (GET /streaming)
rp.streaming_start()                                    # stream_cmd = 1 (a receiver must be listening)
# ...
rp.streaming_stop()                                     # stream_cmd = 0
```

The receiver (`resources/streaming/server`, or `nc -l <port> > file.bin`) and the format of the data are
described in `resources/README.md` (`resources/streaming/read_bin.py` reads the file). Streaming from the page was
tested with this App (976 kS/s at decimation 128, overrun 0); the streaming cell of `example_usage.py` was not run
(**a confirmar**).

## Running on the board: `c/` and `py/`

On the board (`ssh root@rp-XXXXXX.local`), in `/opt/redpitaya/www/apps/lock_in+pid_square/`:

```bash
c/lock                      # all lock registers
c/lock in1 in2 out1 out2    # read some
c/lock oscA_sw 12 in1       # write and read (12 = sq_ref)
c/osc                       # scope registers (21, with TrgUnlock)
c/osc dump                  # buffers + registers
python3 py/lock_from_registers.py --status
```

`py/hugo.py` is a Python module with the same register tables (mmap of `/dev/mem`) used by the other
scripts: `lock.py`/`osc.py` (read/write like `c/lock`/`c/osc`), `lock_reg_table.py` (print the table),
`osc_get_ch.py` (read the channels), `osc_trig.py` (triggered acquisition), `data_dump.py` and
`data_dump_file.py` (long acquisitions to a TCP server or to a file), and `lock_from_registers.py`.
`hugo.py` unlocks the 2.0 trigger before writing the source (`start_trigger()`, since v2.3.10), but
`osc_trig.py` waits for `TrgSrc == 0` to detect the end, which is not valid on the 2.0 scope (bit 5 stays at
1, [above](#osc-oscilloscope-registers-and-memory)): it probably ends with "memory read error" (**a confirmar**).
The scripts other than `lock_from_registers.py` have not been tested with this App (**a confirmar**);
`hugo.py` has the register table of this App (generated by `config_tool.py`).
Running them creates `py/__pycache__/` on the board (harmless).

## SSH version (deprecated)

`resources/remote_control/shh_version/` (`control_hugo.py`, `example.py`, `example_streaming.py`,
`config_RP.py`, …) controls the App by running the `py/` scripts on the board through SSH. It predates the
HTTP API and is kept only for specific cases (e.g. long acquisitions written on the board). v2.3.13 fixed
`launch_lock()`/`lock_now()` and added `release_lock()`/`lock_status()` in `control_hugo.py`. New scripts
should use the HTTP API. It was **not tested with this App** (a confirmar); in `control_hugo.py` the default
`AppName` of `red_pitaya_lock()` is `'lock-in_pid'` (l. 399: pass `AppName='lock_in+pid_square'`), and `loadApp()` /
`osc_trig_fire(wait=True)` call `py/load_app.py` and `py/wait_trig.py` (l. 476, 760), which are not in `py/`.

## Coexistence with the web page

- The web page and a script can be used at the same time: the page reads the registers on every request
  and shows changes made from outside (e.g. a lock closed from Python), without sending anything back.
- The C controller writes `lock_control` only when the user changes a lock button or checkbox, and
  `lock_trig_time`, `lock_trig_val`, `lock_trig_sw`, `gen_mod_sqp`, `gen_mod_phase_sq` only when the user changes
  them; values written to these six registers from a script are copied to the parameters of the page (shown and
  kept; above $2^{24}$ the page shows a rounded value but does not rewrite the register). **The other lock
  registers are rewritten with the controller's copy when the user changes any lock parameter in the
  page**, so a value written from a script can be overwritten by a later change in the page
  (`py/lock_from_registers.py` docstring).
- The scope is shared: `control_finn.py` stops the scope of the controller / page before acquiring
  ([automatic stop](#oscilloscope-acquisitions)) and leaves it in Single; give it back with `rp.scope_auto()`
  or with *Auto* in the page. If the page is put back in Auto during an acquisition, the warning "The scope
  changed after the acquisition" says that the data may be mixed. With the plain HTTP API, stop it yourself
  ([`/data`](#data-the-scope-of-the-c-controller)) or press *Single* in the page.
- Every change made in the page is a `POST /data` and counts for the
  [open connections](#known-issue-of-the-ecosystem-post-data-leaves-connections-open) of nginx.
- Opening the page in a new tab restores that tab's state and sends the transient commands
  (`lock_ctrl_aux_lock_now`, `lock_ctrl_aux_launch_lock_trig`, `lock_stream_cmd`) as 0
  (`index.html` `state_transient_zero`), which **probably releases an active lock** (a confirmar).
