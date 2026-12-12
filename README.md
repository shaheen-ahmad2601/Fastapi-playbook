# FastAPI Mastery Playbook — Everything You Need to Build Solid Backends with FastAPI

> **How to use this playbook**
> 1. Read it in order: every section adds to one **messaging API** (users, conversations, messages, templates), so the code from earlier sections comes back later.
> 2. Run every code block yourself (`pip install "fastapi[standard]" "sqlalchemy[asyncio]" aiosqlite pydantic-settings pyjwt "pwdlib[argon2]" pytest pytest-asyncio`), then try to answer the interview questions before you open the answers.
> 3. Before an interview, read Part 14 (questions, spot-the-bug, cheat sheet), then go back to any section you could not explain out loud.

**Levels:** every section is tagged (Basic), (Intermediate) or (Advanced).
**Versions:** written for Python 3.11+. Every complete example was run on FastAPI 0.168, Starlette 1.10, Pydantic 2.14 and SQLAlchemy 2.1. Where a feature is newer than you might expect, the section says so.

**About the code:** complete examples run as they are. The short ❌/✅ snippets under *Pitfalls* are fragments that show only the lines that matter.

---

## Table of Contents

**[Part 1 — How FastAPI works](#part-1)**
- [1.1 (Basic) What FastAPI is built on: Starlette + Pydantic + ASGI, and Uvicorn](#s1-1)
- [1.2 (Intermediate) `async def` vs `def` endpoints](#s1-2)
- [1.3 (Intermediate) The request lifecycle](#s1-3)
- [1.4 (Basic) Automatic OpenAPI / Swagger / ReDoc](#s1-4)

**[Part 2 — Routing & parameters](#part-2)**
- [2.1 (Basic) Path operations, HTTP methods, status codes](#s2-1)
- [2.2 (Basic) Path params, type conversion, `Enum`, path converters](#s2-2)
- [2.3 (Basic) Query params and `Query()` validation](#s2-3)
- [2.4 (Intermediate) Body, multiple bodies, `Body(embed=True)`, `Form`, `File`, `UploadFile`](#s2-4)
- [2.5 (Basic) Headers and cookies](#s2-5)
- [2.6 (Intermediate) The `Annotated` style](#s2-6)
- [2.7 (Intermediate) `APIRouter` and API versioning](#s2-7)
- [2.8 (Intermediate) Project layout for a large app](#s2-8)

**[Part 3 — Pydantic v2 for FastAPI](#part-3)**
- [3.1 (Basic) `BaseModel`, `Field`, defaults, constraints](#s3-1)
- [3.2 (Intermediate) Validators: `field_validator`, `model_validator`](#s3-2)
- [3.3 (Intermediate) Nested models, `Literal`, unions, discriminated unions](#s3-3)
- [3.4 (Intermediate) Serialization](#s3-4)
- [3.5 (Intermediate) `model_config`](#s3-5)
- [3.6 (Advanced) Generic response models](#s3-6)
- [3.7 (Basic) `pydantic-settings`](#s3-7)
- [3.8 (Intermediate) Pydantic v1 → v2 differences](#s3-8)

**[Part 4 — Responses](#part-4)**
- [4.1 (Basic) `response_model` and In / Out / DB schemas](#s4-1)
- [4.2 (Intermediate) Return types as response models](#s4-2)
- [4.3 (Intermediate) Response classes](#s4-3)
- [4.4 (Intermediate) Status codes, headers, `Response` parameter, `responses=`](#s4-4)
- [4.5 (Intermediate) `jsonable_encoder`](#s4-5)

**[Part 5 — Dependency injection](#part-5)**
- [5.1 (Basic) `Depends` basics](#s5-1)
- [5.2 (Intermediate) Sub-dependencies and the dependency graph](#s5-2)
- [5.3 (Intermediate) Per-request caching, `use_cache=False`](#s5-3)
- [5.4 (Advanced) `yield` dependencies](#s5-4)
- [5.5 (Intermediate) Class-based and callable dependencies](#s5-5)
- [5.6 (Intermediate) Path-operation, router and app dependencies](#s5-6)
- [5.7 (Advanced) `Security()` vs `Depends()`, scopes](#s5-7)
- [5.8 (Intermediate) Overriding dependencies](#s5-8)
- [5.9 (Intermediate) Common DI patterns](#s5-9)

**[Part 6 — Errors & validation](#part-6)**
- [6.1 (Basic) `HTTPException`](#s6-1)
- [6.2 (Intermediate) Custom exceptions + `@app.exception_handler`](#s6-2)
- [6.3 (Intermediate) Overriding `RequestValidationError`](#s6-3)
- [6.4 (Intermediate) Starlette vs FastAPI `HTTPException`](#s6-4)
- [6.5 (Advanced) Domain errors → HTTP errors](#s6-5)

**[Part 7 — Databases in FastAPI](#part-7)**
- [7.1 (Intermediate) SQLAlchemy 2.0 async setup](#s7-1)
- [7.2 (Basic) ORM ↔ Pydantic conversion](#s7-2)
- [7.3 (Intermediate) CRUD done properly](#s7-3)
- [7.4 (Advanced) Transactions and rollbacks in dependencies](#s7-4)
- [7.5 (Advanced) Avoiding blocking DB calls](#s7-5)
- [7.6 (Intermediate) Pagination & filtering dependencies](#s7-6)
- [7.7 (Intermediate) SQLModel](#s7-7)
- [7.8 (Intermediate) Alembic](#s7-8)

**[Part 8 — Security in FastAPI](#part-8)**
- [8.1 (Intermediate) `fastapi.security` utilities](#s8-1)
- [8.2 (Advanced) Password hashing and JWT login (access + refresh)](#s8-2)
- [8.3 (Intermediate) `get_current_user` / `get_current_active_user`](#s8-3)
- [8.4 (Advanced) Roles, permissions, `SecurityScopes`](#s8-4)
- [8.5 (Intermediate) CORS, TrustedHost, HTTPSRedirect](#s8-5)
- [8.6 (Advanced) Rate limiting and webhook signatures](#s8-6)

**[Part 9 — Middleware, lifespan & app state](#part-9)**
- [9.1 (Intermediate) `lifespan`](#s9-1)
- [9.2 (Intermediate) `app.state` and `request.state`](#s9-2)
- [9.3 (Advanced) Custom middleware: decorator, `BaseHTTPMiddleware`, pure ASGI](#s9-3)
- [9.4 (Advanced) Request IDs, timing, logging with `contextvars`](#s9-4)
- [9.5 (Intermediate) `GZipMiddleware` and middleware order](#s9-5)

**[Part 10 — Async features](#part-10)**
- [10.1 (Intermediate) `BackgroundTasks`](#s10-1)
- [10.2 (Advanced) WebSockets](#s10-2)
- [10.3 (Intermediate) Server-Sent Events and `StreamingResponse`](#s10-3)
- [10.4 (Intermediate) Shared `httpx.AsyncClient`](#s10-4)
- [10.5 (Intermediate) File uploads](#s10-5)
- [10.6 (Advanced) Concurrency inside an endpoint](#s10-6)

**[Part 11 — Testing FastAPI apps](#part-11)**
- [11.1 (Basic) `TestClient`](#s11-1)
- [11.2 (Intermediate) Async tests with `httpx.AsyncClient`](#s11-2)
- [11.3 (Advanced) Test database and per-test rollback](#s11-3)
- [11.4 (Advanced) Testing auth, WebSockets, background tasks, handlers](#s11-4)
- [11.5 (Intermediate) Fixtures and factories](#s11-5)

**[Part 12 — Advanced FastAPI](#part-12)**
- [12.1 (Advanced) Custom `APIRoute` classes](#s12-1)
- [12.2 (Intermediate) Sub-applications and `app.mount`](#s12-2)
- [12.3 (Intermediate) OpenAPI customisation](#s12-3)
- [12.4 (Intermediate) Generating API clients](#s12-4)
- [12.5 (Advanced) Performance tuning](#s12-5)
- [12.6 (Intermediate) Running in production](#s12-6)
- [12.7 (Advanced) AWS Lambda with Mangum](#s12-7)

**[Part 13 — Capstone: the messaging API end to end](#part-13)**

**[Part 14 — Interview prep](#part-14)**
- [14.1 Top 60 interview questions](#s14-1)
- [14.2 12 "spot the bug" snippets](#s14-2)
- [14.3 Comparison tables](#s14-3)
- [14.4 One-page cheat sheet](#s14-4)

**Appendices**
- [A — Glossary](#appendix-a)
- [B — Index of Python one-liners](#appendix-b)
- [C — Ecosystem libraries](#appendix-c)
- [D — Official docs](#appendix-d)

---

<a id="part-1"></a>
## Part 1 — How FastAPI works

FastAPI is easy to use, and that can hide how it works. Interviewers test this part most, because it tells them whether you can debug a slow or broken FastAPI app or only write routes.

<a id="s1-1"></a>
### 1.1 (Basic) What FastAPI is built on: Starlette + Pydantic + ASGI, and how Uvicorn runs it

#### Concept
FastAPI is a thin layer that joins two libraries:

| Layer | Library | What it gives you |
|---|---|---|
| Web layer | **Starlette** | Routing, `Request`/`Response`, middleware, WebSockets, background tasks, test client, static files |
| Data layer | **Pydantic** | Parsing, validation and serialisation of data from type hints |
| FastAPI itself | **FastAPI** | Reads your function signatures, builds dependency injection, validation and the OpenAPI schema from them |
| Protocol | **ASGI** | The standard way an async Python server talks to an async Python app |
| Server | **Uvicorn** | An ASGI server: it listens on a socket, parses HTTP and calls your app |

`FastAPI` is a subclass of `Starlette`, so anything a Starlette app can do, a FastAPI app can do too.

**ASGI** (Asynchronous Server Gateway Interface) says an app is one async callable: `async def app(scope, receive, send)`. `scope` is a dict that describes the connection (type, path, headers…), `receive` is a function you await to get incoming messages (body chunks), and `send` is a function you await to send outgoing messages (response start, body chunks). WSGI (used by Flask and classic Django) is synchronous, with one request per thread, and has no WebSockets.

#### Code
```python
# main.py — the first file of our messaging API
from fastapi import FastAPI

app = FastAPI(title="Messaging API", version="1.0.0")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}


# The same thing as a raw ASGI app: this is what Uvicorn really calls.
async def raw_asgi_app(scope: dict, receive, send) -> None:
    assert scope["type"] == "http"
    await send({"type": "http.response.start", "status": 200,
                "headers": [(b"content-type", b"application/json")]})
    await send({"type": "http.response.body", "body": b'{"status":"ok"}'})
```
> Python: **`@decorator`** — a function that takes another function and returns a changed or registered version of it; `@app.get(...)` registers `health` as a route.
>
> Python: **`async def`** — defines a coroutine function: calling it returns a coroutine object that only runs when awaited by the event loop.
>
> Python: **`await`** — pauses this coroutine until the awaited thing finishes, letting the event loop run other work in the meantime.
>
> Python: **type hints** (`-> dict[str, str]`) — annotations that describe types; Python ignores them at runtime, but FastAPI reads them to validate and document.
>
> Python: **`assert`** — raises `AssertionError` if the condition is false; used here as a sanity check.

Run it:
```bash
fastapi dev main.py                 # dev server with auto-reload (uses Uvicorn)
uvicorn main:app --reload           # the same, called directly
uvicorn main:raw_asgi_app           # the raw ASGI app also works
```

#### Under the hood
1. Uvicorn opens a socket and runs an **asyncio event loop** (with `uvloop` if installed).
2. For each HTTP request it parses the bytes (with `httptools` or `h11`), builds the `scope` dict and calls `await app(scope, receive, send)`.
3. `FastAPI.__call__` → `Starlette.__call__` → the **middleware stack** → the **router**, which matches the path and calls the matching route's ASGI handler.
4. FastAPI's route handler builds a `Request`, resolves dependencies, validates parameters with Pydantic, calls your function, serialises the result and sends it with `send`.

#### Pitfalls
❌ Thinking FastAPI is a server:
```bash
python main.py   # does nothing: there's no server in the file
```
✅ Run it with an ASGI server: `fastapi run main.py` or `uvicorn main:app`.

❌ Assuming FastAPI is fast however you write it. ✅ It is fast because of async I/O; one blocking call in an `async def` route freezes every request (see 1.2).

#### Best practices
- Learn the Starlette names (`Request`, `Response`, middleware): they are what you use when FastAPI's helpers are not enough.
- Use `fastapi dev` locally and `fastapi run` or `uvicorn` (no `--reload`) in production.
- Install `fastapi[standard]` to get Uvicorn with `uvloop` and `httptools`.

#### Interview questions
<details><summary>1. What are FastAPI's two main dependencies and what does each do?</summary>

Starlette handles the web layer (routing, requests and responses, middleware, WebSockets, background tasks, test client). Pydantic handles the data layer (validation, parsing, serialisation). FastAPI adds the glue: it reads your function signatures to build dependency injection, request validation and the OpenAPI schema.
</details>

<details><summary>2. What is ASGI and how is it different from WSGI?</summary>

ASGI is the standard interface between async Python servers and apps: an app is `async def app(scope, receive, send)`. WSGI is the older synchronous standard (`def app(environ, start_response)`), with one blocking call per request. ASGI supports concurrency in a single thread, long-lived connections (WebSockets, SSE) and lifespan events.
</details>

<details><summary>3. What does Uvicorn do?</summary>

It is an ASGI server. It listens on a socket, runs the event loop, parses HTTP/WebSocket traffic into ASGI `scope`/`receive`/`send` calls and sends responses back. FastAPI is the app; Uvicorn is the server.
</details>

<details><summary>4. Can you use Starlette features directly in a FastAPI app?</summary>

Yes. `FastAPI` subclasses `Starlette`, so Starlette middleware, `Request`, response classes, `mount`, static files and so on all work. FastAPI re-exports many of them (`fastapi.Request`, `fastapi.responses`).
</details>

<details><summary>5. Why is FastAPI called "fast"?</summary>

Two meanings. Runtime: it runs on ASGI/Starlette with async I/O, so one process can serve many I/O-bound requests at once. Development: type hints give you validation, editor support and docs for free. CPU-heavy work is not faster than in any other Python framework.
</details>

<details><summary>6. What happens between Uvicorn receiving bytes and your function running?</summary>

Uvicorn parses HTTP and calls `app(scope, receive, send)`. Starlette runs the middleware stack, the router matches the path and method, and FastAPI's route handler resolves dependencies, validates path, query, header, cookie and body parameters with Pydantic, then calls your function.
</details>

---

<a id="s1-2"></a>
### 1.2 (Intermediate) `async def` vs `def` endpoints: event loop vs thread pool, what blocks, `run_in_threadpool`

#### Concept
FastAPI accepts both kinds of endpoint and runs them differently:

| You write | FastAPI runs it | Good for |
|---|---|---|
| `async def` | **Directly on the event loop** | Code that only `await`s async libraries (`httpx.AsyncClient`, `asyncpg`, async SQLAlchemy) |
| `def` | **In a thread pool** (AnyIO worker threads, 40 by default) | Code that calls blocking libraries (`requests`, sync SQLAlchemy, file I/O, `time.sleep`) |

The event loop is **one thread**. While an `async def` endpoint runs code without hitting an `await`, nothing else in that worker process can run. A blocking call such as `time.sleep(2)` or `requests.get()` inside an `async def` endpoint freezes **every** request in the process.

Rule of thumb:
- Everything you call is awaitable → `async def`.
- You call a blocking library → `def`, or `async def` plus `await run_in_threadpool(blocking_fn, ...)`.
- Heavy CPU work → neither fixes it: use a process pool or a task queue.

The same rule applies to **dependencies**: `def` dependencies run in the thread pool, `async def` ones on the loop.

#### Code
```python
import asyncio
import time

from fastapi import FastAPI
from fastapi.concurrency import run_in_threadpool

app = FastAPI()


def render_template_slowly(name: str) -> str:   # a blocking "legacy" function
    time.sleep(1)
    return f"Hello {name}!"


@app.get("/bad/templates/{name}")
async def bad(name: str) -> dict[str, str]:
    time.sleep(1)                      # ❌ blocks the event loop for everyone
    return {"text": f"Hello {name}!"}


@app.get("/sync/templates/{name}")
def sync_ok(name: str) -> dict[str, str]:
    return {"text": render_template_slowly(name)}   # ✅ runs in the thread pool


@app.get("/async/templates/{name}")
async def async_ok(name: str) -> dict[str, str]:
    await asyncio.sleep(1)             # ✅ yields to the loop while waiting
    text = await run_in_threadpool(render_template_slowly, name)  # ✅ off-loads
    return {"text": text}
```
> Python: **`asyncio`** — the standard library for async I/O: event loop, tasks, `sleep`, `gather`, timeouts.
>
> Python: **`time.sleep(s)`** — pauses the **whole thread** for `s` seconds (blocking).
>
> Python: **`asyncio.sleep(s)`** — pauses only the **current coroutine** for `s` seconds and lets the loop run others.
>
> Python: **f-string** (`f"Hello {name}!"`) — a string literal that inserts the values of expressions in `{}`.

Try it: send 10 requests at once to `/bad/...`. They take about 10 s in total, because they run one after another. `/sync/...` and `/async/...` take about 1 s.

#### Under the hood
- FastAPI checks each endpoint and dependency with `asyncio.iscoroutinefunction` (via `inspect`) when the route is registered.
- Sync functions are called with `starlette.concurrency.run_in_threadpool`, which uses `anyio.to_thread.run_sync`. AnyIO's default thread limiter has **40** tokens; you can change it in lifespan with `anyio.to_thread.current_default_thread_limiter().total_tokens = 100`.
- With more than 40 slow sync calls at once, the extra requests wait for a free thread.
- Serialising the response and validating the body happen on the event loop, whatever kind of endpoint you wrote.

#### Pitfalls
❌ An async endpoint with a sync DB driver:
```python
@app.get("/users/{user_id}")
async def get_user(user_id: int) -> dict:
    return sync_session.get(User, user_id)   # blocks the loop
```
✅ Use `def get_user(...)`, or switch to an async driver and `await session.get(User, user_id)`.

❌ Calling a coroutine function without `await`: `asyncio.sleep(1)` creates a coroutine and does nothing (Python warns "coroutine was never awaited").
✅ `await asyncio.sleep(1)`.

❌ Thinking `def` means "slow". ✅ `def` endpoints run at the same time as each other (up to the thread limit); they are the right choice for blocking libraries.

#### Best practices
- Choose one style per code path: async all the way down, or sync in threads.
- Libraries with no async version (boto3, some SDKs): wrap the calls in `run_in_threadpool` inside async routes.
- Watch event-loop lag in production (e.g. `asyncio` debug mode, or `loop.slow_callback_duration`).
- Never use `requests` in `async def`; use `httpx.AsyncClient`.

#### Interview questions
<details><summary>1. How does FastAPI run a `def` endpoint compared with an `async def` endpoint?</summary>

`async def` endpoints are awaited directly on the event loop. `def` endpoints are run in a worker thread from AnyIO's thread pool via `run_in_threadpool`, so blocking code in them does not freeze the loop.
</details>

<details><summary>2. What happens if you call `time.sleep(5)` inside an `async def` endpoint?</summary>

The event loop thread is blocked for 5 seconds. No other request in that worker process (async or sync, since dispatch to threads also needs the loop) makes progress until it returns. Throughput falls to one request at a time.
</details>

<details><summary>3. When would you pick `def` over `async def`?</summary>

When the endpoint calls blocking libraries (sync DB drivers, `requests`, blocking file or SDK calls) and there is no async alternative. The thread pool keeps the loop free.
</details>

<details><summary>4. What is `run_in_threadpool` and when do you use it?</summary>

A Starlette helper (re-exported in `fastapi.concurrency`) that runs a sync function in a worker thread and lets you await the result. Use it inside `async def` code when you need to call one blocking function but the rest of the endpoint is async.
</details>

<details><summary>5. Is there a limit to how many `def` endpoints can run at once?</summary>

Yes. AnyIO's default thread limiter allows 40 concurrent threads per process. Further sync calls queue. You can raise it in lifespan, or run more workers.
</details>

<details><summary>6. Does `async def` make CPU-heavy code faster?</summary>

No. Async only helps with waiting on I/O. CPU-heavy code in `async def` blocks the loop; in `def` it holds the GIL and limits throughput. Use `ProcessPoolExecutor`, a task queue, or a separate service.
</details>

<details><summary>7. Do these rules apply to dependencies too?</summary>

Yes. Each dependency is checked separately: `def` dependencies run in the thread pool, `async def` dependencies on the loop. A blocking call in an `async def` dependency freezes the loop just like in an endpoint.
</details>

---

<a id="s1-3"></a>
### 1.3 (Intermediate) Request lifecycle in FastAPI

#### Concept
Every HTTP request goes through the same pipeline. Knowing the order tells you where to put each piece of logic, and why a validation error never reaches your endpoint.

```mermaid
flowchart TD
    A[Client] -->|HTTP bytes| B[Uvicorn: parse HTTP, build ASGI scope]
    B --> C[ServerErrorMiddleware]
    C --> D[User middleware<br/>CORS, GZip, custom - outermost first]
    D --> E[ExceptionMiddleware<br/>HTTPException and custom handlers]
    E --> F[Router: match path + method]
    F -->|no match| F404[404 / 405]
    F --> G[Resolve dependencies<br/>sub-deps first, cached per request]
    G --> H[Validate path, query, header, cookie, body with Pydantic]
    H -->|invalid| V[RequestValidationError → 422]
    H --> I[Call endpoint: event loop or thread pool]
    I --> J[Validate + serialise return value<br/>response_model]
    J --> K[Send Response through middleware, back out]
    K --> L[BackgroundTasks, then yield-dependency teardown]
    L --> A
```

Parameters and dependencies are resolved together, as one graph. The diagram shows them as two steps to keep it readable.

#### Code
```python
import time

from fastapi import Depends, FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def timing(request: Request, call_next):
    print("1. middleware: before")
    start = time.perf_counter()
    response = await call_next(request)        # everything below runs in here
    response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.4f}"
    print("5. middleware: after")
    return response


async def get_db():
    print("2. dependency: setup")
    yield "db-session"
    print("6. dependency: teardown")


@app.get("/conversations/{conversation_id}")
async def read_conversation(conversation_id: int, db: str = Depends(get_db)) -> dict:
    print("3. endpoint")                        # conversation_id already an int
    return {"id": conversation_id, "db": db}    # 4. serialised after return
```
> Python: **`time.perf_counter()`** — a high-resolution clock for measuring elapsed time.
>
> Python: **`yield`** — turns a function into a generator that pauses at `yield` and continues later; FastAPI uses the code after `yield` as cleanup.
>
> Python: **`print()`** — writes text to standard output.

Calling `/conversations/abc` prints only "1" and "5": the router matched, but validation failed before the endpoint ran.

#### Under the hood
- `app.build_middleware_stack()` wraps the router like an onion: `ServerErrorMiddleware` (outermost, turns unhandled errors into 500) → your middleware → `ExceptionMiddleware` (runs your `exception_handler`s) → router. FastAPI 0.100+ also adds an `AsyncExitStackMiddleware`-like mechanism for yield dependencies.
- `fastapi.routing.get_request_handler` builds the per-route handler. It reads the body (JSON or form), calls `solve_dependencies()` (which walks the dependency graph and validates every parameter), collects **all** errors and raises one `RequestValidationError`, calls your function, then `serialize_response()` validates the return value against `response_model` and turns it into JSON.
- When `yield`-dependency teardown runs has changed between versions, and interviewers ask about it: before 0.106 it ran after the response was sent; from 0.106 to 0.117 it ran before the response was sent; since **0.118** it runs again **after** the response has been sent (so `StreamingResponse` can keep using the session). Since **0.121** you can write `Depends(get_db, scope="function")` to close the resource as soon as the endpoint returns. Recent versions also have `scope="lifespan"`: the dependency runs **once at startup**, every request shares its value, and its cleanup runs at shutdown (9.1). Background tasks run after the response body is sent and, with the default scope, **before** the teardown, so a request's session is technically still open inside them. Relying on that is fragile (it breaks with `scope="function"`, and it keeps a pooled connection busy while the task runs), so open a new session inside the task.

#### Pitfalls
❌ Validating input inside the endpoint by hand (`if not isinstance(x, int)`).
✅ Declare the type. FastAPI validates before your code runs and returns a consistent 422.

❌ Expecting middleware to see `RequestValidationError`: it doesn't. That exception is caught by `ExceptionMiddleware`, which is inside your middleware, and your middleware only sees the 422 response.

❌ Reading `request.body()` in `BaseHTTPMiddleware` and expecting it to be cheap. ✅ It buffers the whole body; do body-level work in the route, a dependency or a custom `APIRoute` (12.1).

#### Best practices
- Middleware: work that applies to every request (CORS, request IDs, timing, compression).
- Dependencies: per-route needs (auth, DB session, pagination).
- Exception handlers: turning errors into responses.
- Keep endpoints thin: parse (FastAPI does that) → call a service → return a schema.

#### Interview questions
<details><summary>1. Walk me through what happens to a request in a FastAPI app.</summary>

Uvicorn parses it into an ASGI scope → `ServerErrorMiddleware` → user middleware → `ExceptionMiddleware` → the router matches path and method → FastAPI resolves dependencies and validates all parameters and the body with Pydantic → calls the endpoint (loop or thread pool) → validates and serialises the return value with `response_model` → the response goes back out through the middleware → yield-dependency teardown and background tasks run.
</details>

<details><summary>2. Where does a 422 come from, and does the endpoint run?</summary>

From `RequestValidationError`, raised while resolving parameters, before the endpoint is called. The endpoint never runs. The default handler returns 422 with a `detail` list of every error.
</details>

<details><summary>3. In what order do middleware and dependencies run?</summary>

Middleware runs first, outside routing. Dependencies run after routing, inside the route handler. On the way out the response passes back through the middleware in reverse order.
</details>

<details><summary>4. When does the code after `yield` in a dependency run?</summary>

After the endpoint returns. In current FastAPI (0.118+) the default (`scope="request"`) runs it after the response has been sent, which keeps streaming responses working; `Depends(dep, scope="function")` (0.121+) runs it right after the endpoint returns, before the response goes out. Between 0.106 and 0.117 it always ran before sending. With the default scope, background tasks run before the teardown, but they should still open their own resources (10.1).
</details>

<details><summary>5. Does FastAPI stop at the first validation error?</summary>

No. It collects errors from all parameters and the body and raises one `RequestValidationError` with the full list, so the client can fix everything at once.
</details>

<details><summary>6. Where would you put auth: middleware or a dependency?</summary>

Usually a dependency. It is per-route, shows up in OpenAPI (the Swagger "Authorize" button), can be overridden in tests and returns the user object to the endpoint. Middleware fits only global gates that need no per-route detail.
</details>

---

<a id="s1-4"></a>
### 1.4 (Basic) Automatic OpenAPI / Swagger / ReDoc

#### Concept
FastAPI builds an **OpenAPI 3.1** schema (a JSON description of every endpoint, parameter, body and response) from your type hints and Pydantic models. It serves:

| URL | What |
|---|---|
| `/openapi.json` | The raw schema |
| `/docs` | Swagger UI: try requests in the browser |
| `/redoc` | ReDoc: read-only reference docs |

The docs always match the code, because they are generated from the same type hints that drive validation.

#### Code
```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(
    title="Messaging API",
    summary="Send messages between users.",
    version="1.0.0",
    docs_url="/docs",          # set to None to turn off Swagger UI
    redoc_url="/redoc",        # set to None to turn off ReDoc
    openapi_url="/openapi.json",
)


class MessageIn(BaseModel):
    conversation_id: int
    body: str = Field(min_length=1, max_length=2000, examples=["Hi there!"])


class MessageOut(MessageIn):
    id: int


@app.post("/messages", response_model=MessageOut, status_code=201,
          tags=["messages"], summary="Send a message")
async def send_message(payload: MessageIn) -> MessageOut:
    """Send a message to a conversation. **Markdown** works here."""
    return MessageOut(id=1, **payload.model_dump())
```
> Python: **class inheritance** (`class MessageOut(MessageIn)`) — the new class gets every field and method of the parent and can add more.
>
> Python: **docstring** — a string literal right under `def`/`class`; FastAPI uses it as the endpoint description.
>
> Python: **`**dict` unpacking** — passes a dict's items as keyword arguments.

Open `/docs`: the body has a sample (`"Hi there!"`), the limits (1–2000) and a 201 response with the `MessageOut` schema.

#### Under the hood
- `app.openapi()` is called lazily on the first request to `/openapi.json` and the result is cached in `app.openapi_schema`.
- It calls `fastapi.openapi.utils.get_openapi()`, which walks `app.routes`, reads each route's dependency tree (`route.dependant`) and asks Pydantic for JSON Schemas (`model_json_schema()` / `TypeAdapter.json_schema()` in v2).
- Models used for input and output can produce two schemas (`MessageIn-Input` / `MessageIn-Output`) when their input and output shapes differ (e.g. computed fields or defaults). Turn this off with `separate_input_output_schemas=False`.
- `/docs` is a small HTML page that loads Swagger UI from a CDN and points it at `/openapi.json`.

#### Pitfalls
❌ Returning a plain `dict` with no `response_model` or return type: the docs show "string" or an empty schema.
✅ Annotate the return type or set `response_model`.

❌ Leaving docs public in production when the API is private. ✅ `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)` per environment, or protect them (12.3).

❌ Changing `app.openapi_schema` after it is generated and expecting a recompute. ✅ Override `app.openapi` (12.3).

#### Best practices
- Add `tags`, `summary`, docstrings and `examples`; the docs are your API contract.
- Use the schema to generate typed clients (12.4) and to check for breaking changes in CI.
- Keep `operation_id`s stable if clients are generated from them.

#### Interview questions
<details><summary>1. How does FastAPI produce the OpenAPI docs?</summary>

When `/openapi.json` is first requested, `app.openapi()` walks all routes, reads their parameters, dependencies, body and response models, asks Pydantic for JSON Schemas and assembles an OpenAPI 3.1 document. It is cached. Swagger UI and ReDoc are HTML pages that render that JSON.
</details>

<details><summary>2. How do you turn off the docs in production?</summary>

Pass `docs_url=None`, `redoc_url=None` and optionally `openapi_url=None` to `FastAPI()`, usually based on a settings flag.
</details>

<details><summary>3. What is the difference between `/docs` and `/redoc`?</summary>

Both render `/openapi.json`. `/docs` is Swagger UI, which is interactive ("Try it out", Authorize button). `/redoc` is ReDoc, a cleaner read-only reference page.
</details>

<details><summary>4. Which OpenAPI version does current FastAPI produce?</summary>

OpenAPI 3.1.0 (since FastAPI 0.99), which matches JSON Schema 2020-12 as used by Pydantic v2.
</details>

<details><summary>5. Where does an endpoint's description come from?</summary>

From the `description=` argument, or else from the function's docstring (Markdown supported). `summary=` defaults to the function name in title case.
</details>

---

### ✅ You can now…
- [ ] Explain how Starlette, Pydantic, ASGI and Uvicorn fit together.
- [ ] Choose between `async def` and `def` for an endpoint or dependency, and say why.
- [ ] Use `run_in_threadpool` for a blocking call inside async code.
- [ ] Draw the request lifecycle and say where middleware, dependencies, validation and serialisation happen.
- [ ] Explain where `/docs` comes from and turn it off.

---

<a id="part-2"></a>
## Part 2 — Routing & parameters

FastAPI decides where each value comes from by looking at the parameter: its name, its type and its default. This Part covers all the sources (path, query, body, form, files, headers, cookies) and how to organise routes in a large app.

**How FastAPI decides where a parameter comes from:**

| Parameter looks like | Source |
|---|---|
| Name appears in the path (`/users/{user_id}`) | Path |
| Simple type (`int`, `str`, `bool`, `Enum`, `list[str]` with `Query`) not in the path | Query |
| Pydantic model | Body (JSON) |
| `Annotated[..., Query()/Header()/Cookie()/Body()/Form()/File()]` | Whatever you declared |
| `Request`, `Response`, `BackgroundTasks`, `WebSocket`, `SecurityScopes` | Injected by FastAPI |

<a id="s2-1"></a>
### 2.1 (Basic) Path operations, HTTP methods, status codes, the `status` module

#### Concept
A **path operation** is one path plus one HTTP method, handled by one function. FastAPI has a decorator for each method: `@app.get`, `.post`, `.put`, `.patch`, `.delete`, `.options`, `.head`, `.trace`, plus `@app.api_route(methods=[...])` for several methods at once.

| Method | Use in our API | Usual success code |
|---|---|---|
| `GET` | Read a conversation | 200 |
| `POST` | Send a message | 201 Created |
| `PUT` | Replace a template | 200 |
| `PATCH` | Edit part of a message | 200 |
| `DELETE` | Delete a message | 204 No Content |

`fastapi.status` (re-exported from Starlette) has named constants such as `status.HTTP_201_CREATED`, so you don't write magic numbers.

#### Code
```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()
MESSAGES: dict[int, dict] = {1: {"id": 1, "body": "Hello"}}


@app.get("/messages/{message_id}")
async def get_message(message_id: int) -> dict:
    if message_id not in MESSAGES:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Message not found")
    return MESSAGES[message_id]


@app.post("/messages", status_code=status.HTTP_201_CREATED)
async def create_message(body: str) -> dict:
    new_id = max(MESSAGES, default=0) + 1
    MESSAGES[new_id] = {"id": new_id, "body": body}
    return MESSAGES[new_id]


@app.delete("/messages/{message_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_message(message_id: int) -> None:
    MESSAGES.pop(message_id, None)          # 204 must have no body: return None
```
> Python: **`raise`** — throws an exception, which stops the function and travels up the call stack until something catches it.
>
> Python: **`dict.pop(key, default)`** — removes a key and returns its value, or `default` if the key isn't there.
>
> Python: **`max(iterable, default=0)`** — the largest item, or `default` if the iterable is empty.

#### Under the hood
- `@app.get(path, ...)` calls `app.router.add_api_route(path, func, methods=["GET"], ...)`, which creates an `APIRoute`. The route compiles the path to a regex and builds the function's dependency tree (`Dependant`) **once, when the app starts**.
- When a path matches but the method doesn't, Starlette returns **405 Method Not Allowed** with an `Allow` header.
- For `HEAD` requests, Starlette answers `GET` routes automatically and leaves out the body.

#### Pitfalls
❌ Returning data from a 204 endpoint:
```python
@app.delete("/messages/{message_id}", status_code=204)
async def delete_message(message_id: int) -> dict:
    return {"deleted": True}   # body on a 204 breaks HTTP; some clients will hang or error
```
✅ Return `None` (or `Response(status_code=204)`).

❌ `status_code=201` on `GET`. ✅ Use 201 only when something was created; include a `Location` header if the client needs the new URL.

#### Best practices
- Use the `status` constants; they make the code easier to read and search.
- Set the success code in the decorator so it appears in the docs.
- Follow HTTP meaning: GET is safe, PUT and DELETE are idempotent, POST is not.

#### Interview questions
<details><summary>1. What is a "path operation" in FastAPI?</summary>

A path plus an HTTP method, handled by one function registered with a decorator such as `@app.get("/messages/{message_id}")`.
</details>

<details><summary>2. How do you set the success status code?</summary>

`status_code=` in the decorator (it is documented in OpenAPI). For a code that depends on the request, take a `Response` parameter and set `response.status_code`, or return a `Response` object.
</details>

<details><summary>3. What happens if the path matches but the method doesn't?</summary>

Starlette's router returns 405 Method Not Allowed with an `Allow` header listing the allowed methods.
</details>

<details><summary>4. Why is returning a body from a 204 route a problem?</summary>

HTTP says 204 has no body. Sending one breaks the protocol: clients and proxies may misread the next response on a kept-alive connection. Recent FastAPI forces an empty body for 204, but returning `None` makes the intent clear.
</details>

<details><summary>5. What's the difference between PUT and PATCH?</summary>

PUT replaces the whole resource (the client sends every field). PATCH changes only the fields sent. In FastAPI, PATCH is usually done with an all-optional model plus `model_dump(exclude_unset=True)` (see 7.3).
</details>

---

<a id="s2-2"></a>
### 2.2 (Basic) Path params, type conversion, `Enum` params, path converters

#### Concept
Path params are the `{placeholders}` in a path. FastAPI converts each one to the type in its hint and returns **422** if it can't. Use `Path()` to add checks (`gt`, `ge`, `lt`, `le`, `min_length`, `pattern`). Use an `Enum` to accept only a fixed set of values, which also shows up as a dropdown in Swagger. A Starlette **path converter** such as `{file_path:path}` lets one parameter match slashes.

#### Code
```python
from enum import Enum
from typing import Annotated

from fastapi import FastAPI, Path

app = FastAPI()


class Folder(str, Enum):
    inbox = "inbox"
    archived = "archived"
    spam = "spam"


@app.get("/users/me")                      # declare fixed paths BEFORE /users/{user_id}
async def read_me() -> dict:
    return {"user_id": 1}


@app.get("/users/{user_id}")
async def read_user(user_id: Annotated[int, Path(gt=0, description="User ID")]) -> dict:
    return {"user_id": user_id}            # already an int, and > 0


@app.get("/users/{user_id}/folders/{folder}")
async def read_folder(user_id: int, folder: Folder) -> dict:
    if folder is Folder.spam:
        return {"folder": folder, "warning": "auto-deleted after 30 days"}
    return {"folder": folder.value}


@app.get("/attachments/{file_path:path}")  # matches /attachments/2024/05/a.png
async def read_attachment(file_path: str) -> dict:
    return {"file_path": file_path}
```
> Python: **`Enum`** — a class whose members are a fixed set of named constants (`Folder.inbox`).
>
> Python: **`class Folder(str, Enum)`** — mixing in `str` makes each member a real string too, so it serialises to JSON as `"inbox"`.
>
> Python: **`Annotated[T, extra]`** — a type hint that is `T` for type checkers but carries extra metadata (here `Path(...)`) that FastAPI reads.
>
> Python: **`is`** — checks that two names point to the very same object; the usual way to compare enum members.

#### Under the hood
- Starlette compiles `/users/{user_id}` to a regex. Converters (`str` (default), `int`, `float`, `uuid`, `path`) change that regex, and `path` matches `.*`. The value that comes out is still validated by Pydantic using your type hint.
- Routes are checked **in the order they were added**; the first match wins. That's why `/users/me` must be declared before `/users/{user_id}`, or "me" would be sent to `read_user` and fail int validation with 422.
- Enum params become `{"enum": [...]}` in the OpenAPI schema.

#### Pitfalls
❌ Route order:
```python
@app.get("/users/{user_id}")
async def read_user(user_id: int) -> dict: ...
@app.get("/users/me")        # never reached: "me" goes to read_user → 422
async def read_me() -> dict: ...
```
✅ Register `/users/me` first.

❌ A plain `Enum` (without `str`) → members compare equal only to other members, not to strings. ✅ `class Folder(str, Enum)` or Python 3.11's `StrEnum`.

❌ A default value on a path param (`user_id: int = 1`). It has no effect: path params are always required.

#### Best practices
- Add constraints to IDs (`Path(gt=0)`) so bad values never reach the database.
- Use enums for fixed choices; they validate input and document the allowed values.
- Use `:path` only for real file-like paths.

#### Interview questions
<details><summary>1. What happens if a client sends `/users/abc` to `user_id: int`?</summary>

Pydantic can't parse "abc" as an int, so FastAPI returns 422 with an error at `["path", "user_id"]`. The endpoint doesn't run.
</details>

<details><summary>2. Why does route order matter?</summary>

Starlette checks routes in the order they were added and uses the first match. A parameterised route declared first catches fixed paths like `/users/me`.
</details>

<details><summary>3. How do you limit a path param to a few values?</summary>

Type it as a `str`-based `Enum` (or `Literal["inbox", "archived"]`). FastAPI validates it and lists the values in the docs.
</details>

<details><summary>4. How do you capture a path param that contains slashes?</summary>

Use the Starlette `path` converter: `/files/{file_path:path}`.
</details>

<details><summary>5. Can a path parameter be optional?</summary>

No. Path params are always required. For optional segments, register two routes or use a query param.
</details>

---

<a id="s2-3"></a>
### 2.3 (Basic) Query params: optional, defaults, lists, `Query()` validation

#### Concept
Any simple-typed function parameter that isn't in the path is a **query parameter** (`?limit=20&q=hi`).
- No default → required.
- A default → optional.
- `X | None = None` → optional and may be missing.
- `bool` accepts `true/false/1/0/yes/no/on/off`.
- Lists need `Query()` explicitly (`?tag=a&tag=b`), otherwise FastAPI would treat a list as a body.

`Query()` adds checks and metadata: `min_length`, `max_length`, `pattern`, `ge/le`, `alias`, `deprecated`, `description`, `include_in_schema`. Since FastAPI 0.115 you can also group query params in a Pydantic model.

#### Code
```python
from typing import Annotated, Literal

from fastapi import FastAPI, Query
from pydantic import BaseModel, Field

app = FastAPI()


@app.get("/messages")
async def search_messages(
    q: Annotated[str | None, Query(min_length=2, max_length=50)] = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    unread: bool = False,
    tag: Annotated[list[str], Query()] = [],                 # ?tag=a&tag=b
    sender_id: Annotated[int | None, Query(alias="senderId")] = None,
    sort: Annotated[str, Query(pattern="^(asc|desc)$")] = "desc",
    page: Annotated[int | None, Query(deprecated=True)] = None,  # shown struck through
) -> dict:
    return {"q": q, "limit": limit, "unread": unread, "tag": tag,
            "sender_id": sender_id, "sort": sort}


class ConversationFilter(BaseModel):
    model_config = {"extra": "forbid"}          # reject unknown query params
    limit: int = Field(20, ge=1, le=100)
    order_by: Literal["created_at", "updated_at"] = "created_at"


@app.get("/conversations")
async def list_conversations(filters: Annotated[ConversationFilter, Query()]) -> dict:
    return filters.model_dump()
```
> Python: **`X | None`** — a union type: the value is `X` or `None` (Python 3.10+ syntax for `Optional[X]`).
>
> Python: **`list[str]`** — a list of strings; built-in generic syntax from Python 3.9+.
>
> Python: **`Literal["a", "b"]`** — a type that only allows these exact values.

Using `[]` as a default here is safe because FastAPI builds a **new** list for every request; a plain mutable default in normal Python functions is a classic bug (see 14.2).

#### Under the hood
- FastAPI reads `request.query_params` (a Starlette `ImmutableMultiDict`). For `list[...]` it uses `getlist(name)`; for scalars, the last value.
- `alias` changes the name looked up in the URL and in the docs, not the Python variable name.
- Each `Query(...)` becomes a field in a Pydantic model that FastAPI builds behind the scenes, so the checks are standard Pydantic `Field` constraints.
- `regex=` was renamed to `pattern=` (the Pydantic v2 name); `regex` is deprecated.

#### Pitfalls
❌ A list param without `Query()`:
```python
async def search(tag: list[str] = []): ...   # FastAPI expects a JSON body!
```
✅ `tag: Annotated[list[str], Query()] = []`.

❌ `q: str = None` → the type hint is wrong (None isn't a `str`). ✅ `q: str | None = None`.

❌ `Query(regex="...")` (deprecated). ✅ `Query(pattern="...")`.

#### Best practices
- Always cap `limit`/`page_size` with `le=` to protect the database.
- Use `alias` for camelCase or hyphenated public names (`senderId`, `item-query`) and keep snake_case in Python.
- Group related filters in a Pydantic model or a dependency (5.9, 7.6) so many endpoints share them.

#### Interview questions
<details><summary>1. How does FastAPI tell a query param from a body param?</summary>

Simple types (int, str, bool, float, Enum, date…) not in the path are query params. Pydantic models are body. Lists default to body, so they need `Query()`. You can always say explicitly with `Query()` / `Body()`.
</details>

<details><summary>2. How do you accept `?tag=a&tag=b`?</summary>

`tag: Annotated[list[str], Query()] = []`. FastAPI collects every value.
</details>

<details><summary>3. What does `alias` do in `Query()`?</summary>

It sets the external name (in the URL and the docs) while the Python parameter keeps its own name. Useful for camelCase or names that aren't valid identifiers, like `item-query`.
</details>

<details><summary>4. How do you mark a query param as deprecated?</summary>

`Query(deprecated=True)`. It still works, but Swagger shows it as deprecated.
</details>

<details><summary>5. Can you use a Pydantic model for query params?</summary>

Yes, since FastAPI 0.115: `filters: Annotated[MyModel, Query()]`. Each field becomes a query param, and `extra="forbid"` rejects unknown ones.
</details>

<details><summary>6. Required vs optional query param: how do you declare each?</summary>

Required: no default (`q: str`). Optional: a default (`q: str = "x"`, or `q: str | None = None`).
</details>

---

<a id="s2-4"></a>
### 2.4 (Intermediate) Body, multiple bodies, `Body(embed=True)`, `Form`, `File`, `UploadFile`

#### Concept
- **JSON body**: declare a Pydantic model parameter.
- **Several models** → FastAPI expects one JSON object with a key per parameter name.
- **A single value in the body** → `Body()`.
- **`Body(embed=True)`** → wrap a single model under its parameter name (`{"message": {...}}`).
- **Form data** (`application/x-www-form-urlencoded`) → `Form()`.
- **File uploads** (`multipart/form-data`) → `UploadFile` (spooled to disk, streams) or `bytes` with `File()` (all in memory).

Form and file support need `python-multipart` (included in `fastapi[standard]`). A request can't have both JSON and form data, because the body has one content type.

#### Code
```python
from typing import Annotated

from fastapi import Body, FastAPI, File, Form, UploadFile
from pydantic import BaseModel

app = FastAPI()


class MessageIn(BaseModel):
    body: str


class TemplateIn(BaseModel):
    name: str
    content: str


@app.post("/conversations/{conversation_id}/messages")
async def send(conversation_id: int, message: Annotated[MessageIn, Body(embed=True)]) -> dict:
    return {"conversation_id": conversation_id, **message.model_dump()}
    # expects {"message": {"body": "hi"}}


@app.post("/templates/preview")
async def preview(template: TemplateIn, message: MessageIn,
                  importance: Annotated[int, Body(ge=1, le=5)]) -> dict:
    # expects {"template": {...}, "message": {...}, "importance": 3}
    return {"rendered": template.content.replace("{body}", message.body), "importance": importance}


@app.post("/messages/form")
async def send_form(conversation_id: Annotated[int, Form()],
                    body: Annotated[str, Form(min_length=1)]) -> dict:
    return {"conversation_id": conversation_id, "body": body}


@app.post("/messages/{message_id}/attachments")
async def upload(message_id: int, file: UploadFile,
                 caption: Annotated[str | None, Form()] = None) -> dict:
    data = await file.read()                 # async read; file is a spooled temp file
    return {"message_id": message_id, "filename": file.filename,
            "content_type": file.content_type, "size": len(data), "caption": caption}


@app.post("/avatars")
async def small_upload(avatar: Annotated[bytes, File(max_length=1_000_000)]) -> dict:
    return {"size": len(avatar)}             # whole file in memory: small files only
```
> Python: **`str.replace(old, new)`** — returns a copy of the string with every `old` replaced by `new`.
>
> Python: **`len(x)`** — the number of items (or bytes) in `x`.
>
> Python: **`1_000_000`** — underscores in number literals are ignored; they just make big numbers easier to read.

#### Under the hood
- FastAPI reads the body **once**. For JSON it runs `await request.json()`; with several body params it validates each key against its model. With exactly one model and `embed=False`, the whole JSON is that model.
- For form and multipart, Starlette's `request.form()` uses `python-multipart`. Uploaded files become `UploadFile`s backed by a `SpooledTemporaryFile` (kept in memory up to 1 MB, then on disk). `UploadFile.read/write/seek/close` are `async` and run the file I/O in a thread.
- Starlette's defaults are 1000 fields, 1000 files and 1 MB per non-file field (`max_fields`, `max_files`, `max_part_size`); recent FastAPI lets you change them with `form_limits={...}` on the app, a router or a route. There is **no total body size limit by default**: set one with `max_body_size=` on `FastAPI(...)`, `APIRouter(...)` or a single route (10.5). Too-large bodies get a **413**.

#### Pitfalls
❌ JSON body and `Form()` in the same endpoint: the client can only send one content type, so one of them always fails.
✅ Pick one. For JSON metadata plus a file, send the JSON as a form field string and parse it yourself, or make two calls.

❌ `bytes = File()` for large uploads: the whole file goes into RAM. ✅ `UploadFile`, then stream it in chunks (10.5).

❌ Expecting `{"body": "hi"}` when two models are declared. ✅ With several body params, the keys are the parameter names.

#### Best practices
- Prefer `UploadFile` over `bytes` for files.
- Use `Body(embed=True)` when you expect to add more top-level keys later.
- Set `max_body_size` (app-wide default, larger on upload routes) and check `content_type` yourself; FastAPI doesn't check the file type for you.

#### Interview questions
<details><summary>1. What does `Body(embed=True)` do?</summary>

It makes FastAPI expect the model nested under its parameter name: `{"message": {...}}` instead of `{...}`. Without it, a single model param is the whole body.
</details>

<details><summary>2. How does FastAPI handle two Pydantic models in one endpoint?</summary>

It expects one JSON object with a key per parameter name, each validated against its model.
</details>

<details><summary>3. `UploadFile` vs `bytes`?</summary>

`bytes` loads the whole file into memory. `UploadFile` is a spooled temp file (in memory up to 1 MB, then disk) with async methods and metadata (`filename`, `content_type`, `headers`, `size`). Use `UploadFile` for anything that isn't tiny.
</details>

<details><summary>4. Why can't you mix a JSON body and form fields?</summary>

An HTTP request body has one encoding: `application/json` or form/multipart. FastAPI would have to parse one body two ways.
</details>

<details><summary>5. What package do form and file params need?</summary>

`python-multipart`. FastAPI raises an error at startup if it's missing and you use `Form`/`File`.
</details>

<details><summary>6. How do you send a single plain value in the body?</summary>

`importance: Annotated[int, Body()]`. Without `Body()`, an `int` param would be a query param.
</details>

---

<a id="s2-5"></a>
### 2.5 (Basic) Headers and cookies: `Header()`, `Cookie()`, setting them on responses

#### Concept
- `Header()` reads request headers. FastAPI turns underscores into hyphens (`user_agent` → `User-Agent`) and header names are case-insensitive. Repeated headers → `list[str]`.
- `Cookie()` reads request cookies by name.
- To **set** headers or cookies on the response, take a `Response` parameter (FastAPI uses it when building the final response) or return a `Response` object yourself.

#### Code
```python
from typing import Annotated

from fastapi import Cookie, FastAPI, Header, Response
from fastapi.responses import JSONResponse

app = FastAPI()


@app.get("/whoami")
async def whoami(
    user_agent: Annotated[str | None, Header()] = None,          # reads "User-Agent"
    x_client_version: Annotated[str | None, Header()] = None,    # reads "X-Client-Version"
    x_forwarded_for: Annotated[list[str] | None, Header()] = None,
    session_id: Annotated[str | None, Cookie()] = None,
) -> dict:
    return {"ua": user_agent, "version": x_client_version,
            "forwarded": x_forwarded_for, "session": session_id}


@app.post("/login")
async def login(response: Response) -> dict:
    response.set_cookie("session_id", "abc123", httponly=True, secure=True,
                        samesite="lax", max_age=3600)
    response.headers["X-Login"] = "ok"
    return {"ok": True}                        # serialised normally; header + cookie added


@app.post("/logout")
async def logout() -> JSONResponse:
    resp = JSONResponse({"ok": True})
    resp.delete_cookie("session_id")
    return resp
```

#### Under the hood
- When you take a `Response` parameter, FastAPI creates a temporary response, passes it in, then copies its `headers`, cookies and `status_code` onto the response it builds from your return value.
- If you **return** a `Response` yourself, FastAPI sends it as is: no `response_model` validation and no serialisation.
- `convert_underscores=False` in `Header()` turns off the underscore → hyphen conversion (rarely needed; some proxies drop headers with underscores).

#### Pitfalls
❌ Setting a cookie on the injected `Response` and then returning a different `JSONResponse`: the injected one is ignored.
✅ Use one or the other: set things on the injected `Response` and return data, or set them on the response you return.

❌ Auth cookies without `httponly=True, secure=True, samesite=...`. ✅ Always set all three for session or auth cookies.

#### Best practices
- Keep headers in `Annotated` aliases if many routes use them (`ClientVersion = Annotated[str | None, Header()]`).
- Read auth headers with the `fastapi.security` classes (Part 8) instead of plain `Header()`, so Swagger shows them.

#### Interview questions
<details><summary>1. Why does `user_agent: str = Header()` work for the `User-Agent` header?</summary>

`Header()` turns underscores into hyphens by default, and HTTP header names are case-insensitive.
</details>

<details><summary>2. Two ways to set a response cookie?</summary>

Take `response: Response` and call `response.set_cookie(...)` while returning normal data, or build and return a `Response`/`JSONResponse` and call `set_cookie` on it.
</details>

<details><summary>3. What happens to `response_model` when you return a `Response` directly?</summary>

It's skipped. FastAPI sends your response as is, with no filtering or validation.
</details>

<details><summary>4. How do you read a header that is sent several times?</summary>

Type it as a list: `x_forwarded_for: Annotated[list[str] | None, Header()] = None`.
</details>

---

<a id="s2-6"></a>
### 2.6 (Intermediate) `Annotated` style for all params, and why it's recommended

#### Concept
There are two ways to add parameter metadata:

| Old style (still works) | `Annotated` style (recommended) |
|---|---|
| `limit: int = Query(20, le=100)` | `limit: Annotated[int, Query(le=100)] = 20` |
| `db: Session = Depends(get_db)` | `db: Annotated[Session, Depends(get_db)]` |

Why `Annotated` is better:
1. **The default is a real default.** The function can be called normally (in tests or other code) and type checkers understand it.
2. **Reusable.** Put `Annotated[...]` in a type alias once and use it everywhere: `CurrentUser`, `DbSession`, `MessageId`.
3. **No ordering trouble.** With old style, a parameter with `= Query(...)` counts as "having a default", which made required parameters awkward to order.
4. Other tools (Typer, Pydantic) read the same metadata.

#### Code
```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Path, Query

app = FastAPI()

# Reusable aliases, usually kept in app/api/deps.py
MessageId = Annotated[int, Path(gt=0, description="Message ID")]
Limit = Annotated[int, Query(ge=1, le=100)]


async def get_current_user_id(x_user_id: Annotated[int | None, Header()] = None) -> int:
    if x_user_id is None:
        raise HTTPException(status_code=401, detail="Missing X-User-Id")
    return x_user_id

CurrentUserId = Annotated[int, Depends(get_current_user_id)]


@app.get("/messages/{message_id}")
async def get_message(message_id: MessageId, user_id: CurrentUserId) -> dict:
    return {"message_id": message_id, "viewer": user_id}


@app.get("/conversations/{conversation_id}/messages")
async def list_messages(conversation_id: Annotated[int, Path(gt=0)],
                        user_id: CurrentUserId, limit: Limit = 20) -> dict:
    return {"conversation_id": conversation_id, "viewer": user_id, "limit": limit}
```
> Python: **type alias** (`MessageId = Annotated[...]`) — giving a type a name by assigning it to a variable, so you can reuse it.

#### Under the hood
- FastAPI uses `typing.get_type_hints(include_extras=True)` and `get_args()` to split `Annotated[T, *metadata]`. It picks out the one FastAPI marker (`Query`, `Depends`, …). Other metadata (like Pydantic's `Field`, or `annotated_types.Gt`) goes to Pydantic as validation.
- Only **one** FastAPI marker is allowed per `Annotated`.

#### Pitfalls
❌ Putting the default in both places:
```python
limit: Annotated[int, Query(default=20)] = 20   # error: default set twice
```
✅ `limit: Annotated[int, Query(le=100)] = 20`.

❌ Two FastAPI markers: `Annotated[int, Query(), Path()]`. ✅ One marker per parameter.

#### Best practices
- Use `Annotated` everywhere in new code (it's what the official docs use).
- Keep common aliases (`DbSession`, `CurrentUser`, `Pagination`) in one `deps.py`.
- Know the old style: you'll see it in older codebases and in interviews.

#### Interview questions
<details><summary>1. Why do the FastAPI docs recommend `Annotated`?</summary>

The default stays a real Python default, so the function works when called directly and type checkers understand it. The metadata can be reused through type aliases, and there are no ordering problems with required and optional params.
</details>

<details><summary>2. Rewrite `user: User = Depends(get_current_user)` in Annotated style.</summary>

`user: Annotated[User, Depends(get_current_user)]`, or define `CurrentUser = Annotated[User, Depends(get_current_user)]` once and write `user: CurrentUser`.
</details>

<details><summary>3. What happens with two FastAPI markers in one `Annotated`?</summary>

FastAPI raises an error when the route is registered: only one of `Query/Path/Body/Header/Cookie/Form/File/Depends/Security` is allowed per parameter.
</details>

<details><summary>4. Does `Annotated` change anything at runtime for normal Python?</summary>

No. `Annotated[int, X]` is just `int` to Python and type checkers; the metadata is only read by tools that look for it, such as FastAPI and Pydantic.
</details>

---

<a id="s2-7"></a>
### 2.7 (Intermediate) `APIRouter`: prefixes, tags, router-level dependencies, `include_router`, versioning

#### Concept
`APIRouter` is a group of routes you can put in its own module, then attach to the app (or to another router) with a prefix, tags, dependencies and shared responses. It's the "Blueprint" of FastAPI. Versioning is usually done by prefix: `/api/v1`, `/api/v2`.

#### Code
```python
from typing import Annotated

from fastapi import APIRouter, Depends, FastAPI, Header, HTTPException


async def require_api_key(x_api_key: Annotated[str, Header()]) -> None:
    if x_api_key != "secret":
        raise HTTPException(status_code=401, detail="Invalid API key")


users_router = APIRouter(prefix="/users", tags=["users"])
messages_router = APIRouter(prefix="/messages", tags=["messages"],
                            responses={404: {"description": "Message not found"}})


@users_router.get("/{user_id}")
async def get_user(user_id: int) -> dict:
    return {"id": user_id}


@messages_router.get("/{message_id}")
async def get_message(message_id: int) -> dict:
    return {"id": message_id}


v1 = APIRouter(prefix="/api/v1", dependencies=[Depends(require_api_key)])
v1.include_router(users_router)
v1.include_router(messages_router)

v2 = APIRouter(prefix="/api/v2", dependencies=[Depends(require_api_key)])
v2.include_router(users_router)             # reuse unchanged routers in v2

app = FastAPI()
app.include_router(v1)                      # GET /api/v1/users/{user_id}
app.include_router(v2)                      # GET /api/v2/users/{user_id}
```

#### Under the hood
- `include_router` **copies** each route into the parent with the prefix, tags, dependencies and responses merged in. Changes to a router after it's included aren't seen by the app.
- Router-level `dependencies=[...]` run for every route, before the route's own dependencies, and their return values are thrown away.
- Prefixes must start with `/` and must not end with `/`.

#### Pitfalls
❌ Adding routes to a router **after** `app.include_router(router)`: they're never registered.
✅ Import every route module before calling `include_router`.

❌ `APIRouter(prefix="/users/")` → error (trailing slash). ✅ `prefix="/users"`.

❌ The same prefix in the router and in each path (`/users/users/{id}`). ✅ Set the prefix in one place.

#### Best practices
- One router per resource (`users`, `conversations`, `messages`, `templates`), in `app/api/routes/`.
- Put the version prefix on a parent router so resource routers don't know about versions.
- Add auth as router-level dependencies for whole groups of protected routes.

#### Interview questions
<details><summary>1. What is `APIRouter` for?</summary>

Grouping related path operations into modules with a shared prefix, tags, dependencies and responses, then attaching them to the app with `include_router`. It keeps large apps organised.
</details>

<details><summary>2. How would you version a FastAPI API?</summary>

Usually with URL prefixes: a parent `APIRouter(prefix="/api/v1")` containing the resource routers, and `/api/v2` reusing unchanged routers and replacing changed ones. Header-based versioning is possible but harder to see in the docs.
</details>

<details><summary>3. Where can you attach dependencies, and in what order do they run?</summary>

On the app (`FastAPI(dependencies=...)`), on routers (`APIRouter(dependencies=...)` or `include_router(..., dependencies=...)`), on the decorator (`@router.get(..., dependencies=...)`), and as parameters. They run app → router → decorator → parameters.
</details>

<details><summary>4. What does `include_router` do to the routes?</summary>

It copies them into the parent router with the prefix, tags, dependencies and responses merged in. It's a one-time copy, not a live link.
</details>

<details><summary>5. Can routers be nested?</summary>

Yes. `router.include_router(sub_router)` works at any depth, and the prefixes add up.
</details>

---

<a id="s2-8"></a>
### 2.8 (Intermediate) Project layout for a large FastAPI app

#### Concept
FastAPI doesn't force a structure. This is the layout most production teams end up with, and the one the capstone (Part 13) uses:

```text
messaging-api/
├── app/
│   ├── main.py              # create_app(): lifespan, middleware, routers, handlers
│   ├── core/
│   │   ├── config.py        # Settings (pydantic-settings)
│   │   ├── security.py      # hashing, JWT
│   │   └── errors.py        # domain exceptions + handlers
│   ├── db/
│   │   ├── session.py       # engine, async_sessionmaker, get_db
│   │   └── models.py        # SQLAlchemy ORM models
│   ├── schemas/             # Pydantic In/Out models
│   │   ├── user.py
│   │   └── message.py
│   ├── services/            # business logic, no FastAPI imports
│   │   └── messages.py
│   └── api/
│       ├── deps.py          # DbSession, CurrentUser, Pagination aliases
│       └── routes/
│           ├── users.py
│           ├── conversations.py
│           ├── messages.py
│           └── templates.py
├── tests/
├── alembic/
├── pyproject.toml
└── Dockerfile
```

| Layer | Knows about | Doesn't know about |
|---|---|---|
| `routes` | HTTP, schemas, deps, services | SQL details |
| `services` | Domain rules, DB session, models | `Request`, `HTTPException` |
| `schemas` | Pydantic | ORM, HTTP |
| `db` | SQLAlchemy | FastAPI |

#### Code
A minimal, runnable version of the main files (put each in the path shown in its first line):
```python
# app/services/messages.py — plain Python, easy to test without HTTP
class ConversationNotFound(Exception):
    pass

_CONVERSATIONS: dict[int, list[str]] = {1: ["hello"]}


async def list_messages(conversation_id: int) -> list[str]:
    if conversation_id not in _CONVERSATIONS:
        raise ConversationNotFound(conversation_id)
    return _CONVERSATIONS[conversation_id]
```
> Python: **`class X(Exception)`** — defines your own exception type by inheriting from the built-in `Exception`.
>
> Python: **`pass`** — a statement that does nothing; used where Python needs a body.

```python
# app/api/routes/messages.py
from fastapi import APIRouter, HTTPException

from app.services import messages as service

router = APIRouter(prefix="/conversations/{conversation_id}/messages", tags=["messages"])


@router.get("")
async def list_messages(conversation_id: int) -> list[str]:
    try:
        return await service.list_messages(conversation_id)
    except service.ConversationNotFound:
        raise HTTPException(status_code=404, detail="Conversation not found")
```
> Python: **`try` / `except`** — runs code and catches a named exception type if it is raised, so you can handle it.

```python
# app/main.py
from fastapi import FastAPI

from app.api.routes import messages


def create_app() -> FastAPI:
    app = FastAPI(title="Messaging API")
    app.include_router(messages.router, prefix="/api/v1")
    return app


app = create_app()   # run: fastapi dev app/main.py
```
(Add empty `__init__.py` files in `app/`, `app/api/`, `app/api/routes/` and `app/services/`.)

#### Under the hood
Nothing magic: Python imports. The **app factory** (`create_app()`) matters for tests (build a fresh app with different settings) and keeps import side effects small.

#### Pitfalls
❌ Business rules inside route functions, raising `HTTPException` from deep in the services. Those services can't be reused from a CLI, a worker or a test without HTTP.
✅ Services raise domain exceptions; routes or exception handlers turn them into HTTP errors (6.5).

❌ Circular imports (`models` ↔ `schemas` ↔ `deps`). ✅ Dependencies point one way: routes → services → db; schemas don't import from routes.

#### Best practices
- Group by layer (as above) for small and medium apps; group by feature (`app/messages/{routes,schemas,service}.py`) when the app gets very large.
- Keep `main.py` to setup only.
- Put shared `Annotated` aliases in `api/deps.py`.

#### Interview questions
<details><summary>1. How do you structure a large FastAPI project?</summary>

An app factory in `main.py`; `core/` for settings and security; `db/` for engine, session and models; `schemas/` for Pydantic models; `services/` for business logic; `api/routes/` with one `APIRouter` per resource and `api/deps.py` for shared dependencies; tests alongside. Dependencies point one way.
</details>

<details><summary>2. Why keep `HTTPException` out of the service layer?</summary>

Services should work outside HTTP (workers, CLIs, tests). Raising domain exceptions keeps them reusable; the HTTP layer maps them to status codes in one place.
</details>

<details><summary>3. What is the app factory pattern and why use it?</summary>

A `create_app()` function that builds and configures the `FastAPI` instance. Tests can build apps with different settings, and there are fewer import-time side effects.
</details>

<details><summary>4. Layer-based or feature-based folders?</summary>

Layer-based is simple and common for small and medium apps. Feature-based (one package per domain, each with its routes, schemas and service) scales better when there are many domains or teams.
</details>

---

### ✅ You can now…
- [ ] Write path operations with the right methods and status codes.
- [ ] Use path, query, body, form, file, header and cookie params, with validation.
- [ ] Write every parameter in `Annotated` style and reuse it through aliases.
- [ ] Split an app into versioned `APIRouter`s.
- [ ] Lay out a large FastAPI project with clear layers.

---

<a id="part-3"></a>
## Part 3 — Pydantic v2 for FastAPI

Every request body, response, query model and settings object in FastAPI is a Pydantic model. Pydantic v2 has a core written in Rust (`pydantic-core`), which makes it 5–50× faster than v1, and a renamed API. This Part covers what a FastAPI developer uses every day.

<a id="s3-1"></a>
### 3.1 (Basic) `BaseModel`, `Field`, defaults, optional fields, constraints

#### Concept
A `BaseModel` subclass describes a shape of data with type hints. Creating an instance **parses and validates** the input: it converts types when it safely can (`"5"` → `5` in the default "lax" mode) and raises `ValidationError` with every problem when it can't. `Field()` adds defaults, constraints (`min_length`, `gt`, `pattern`…), aliases, descriptions and examples.

| Declaration | Required? | Can be `None`? |
|---|---|---|
| `name: str` | yes | no |
| `name: str = "x"` | no | no |
| `name: str \| None` | **yes** (must be sent, may be null) | yes |
| `name: str \| None = None` | no | yes |

#### Code
```python
from datetime import datetime, timezone
from uuid import UUID, uuid4

from pydantic import BaseModel, EmailStr, Field, ValidationError


class UserCreate(BaseModel):
    email: EmailStr                                     # needs email-validator
    display_name: str = Field(min_length=2, max_length=40)
    age: int | None = Field(default=None, ge=13, le=120)
    bio: str = ""


class Message(BaseModel):
    id: UUID = Field(default_factory=uuid4)
    conversation_id: int = Field(gt=0)
    body: str = Field(min_length=1, max_length=2000, description="Message text")
    tags: list[str] = []                                # safe: Pydantic copies defaults
    sent_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))


msg = Message(conversation_id="7", body="hi")           # "7" → 7 (lax mode)
print(msg.conversation_id, type(msg.id).__name__)       # 7 UUID

try:
    UserCreate(email="not-an-email", display_name="A")
except ValidationError as exc:
    print(exc.error_count())                            # 2
    print(exc.errors()[0]["loc"], exc.errors()[0]["type"])
```
> Python: **`datetime`** — the standard type for a date plus a time; `datetime.now(timezone.utc)` is the current time in UTC (time-zone-aware).
>
> Python: **`UUID` / `uuid4()`** — a 128-bit unique ID type and a function that makes a random one.
>
> Python: **`lambda`** — a small anonymous function written in one expression.
>
> Python: **`type(x).__name__`** — the name of `x`'s class as a string.
>
> Python: **`except E as exc`** — catches exception `E` and binds the exception object to `exc`.

#### Under the hood
- When the class is defined, Pydantic's metaclass collects the annotations and builds a **core schema**, which `pydantic-core` (Rust) compiles into a validator and a serializer. The cost is paid once per class; validation itself is fast.
- `default_factory` is called for every instance. Plain mutable defaults like `[]` are deep-copied per instance, so the usual Python mutable-default bug doesn't happen in Pydantic models.
- In FastAPI, a `ValidationError` from request data becomes `RequestValidationError` → 422. A `ValidationError` from **your return value** becomes `ResponseValidationError` → 500, because it's a server bug.

#### Pitfalls
❌ Thinking `str | None` makes a field optional:
```python
class Patch(BaseModel):
    body: str | None        # still required! client must send "body": null or a value
```
✅ `body: str | None = None`.

❌ `sent_at: datetime = datetime.now()` → evaluated **once** when the class is defined, so every message gets the same time. ✅ `Field(default_factory=...)`.

❌ Relying on lax conversion for things like money or IDs where `"1.0"` → `1` may be surprising. ✅ `Field(strict=True)` or `model_config = ConfigDict(strict=True)` where it matters.

#### Best practices
- Constrain every string and number that comes from clients (lengths, ranges).
- Use specific types: `EmailStr`, `HttpUrl`, `UUID`, `datetime`, `PositiveInt`, `constr`-style `Field` constraints.
- Store and return UTC, time-zone-aware datetimes.

#### Interview questions
<details><summary>1. What's the difference between `x: int | None` and `x: int | None = None`?</summary>

The first is required but may be null: the client must send the key. The second is optional: missing means `None`.
</details>

<details><summary>2. What is lax vs strict mode?</summary>

Lax (default) converts compatible input (`"5"` → 5, `"true"` → True). Strict accepts only the exact type. Set it per field (`Field(strict=True)`), per model (`ConfigDict(strict=True)`), or per call (`model_validate(data, strict=True)`).
</details>

<details><summary>3. Why use `default_factory`?</summary>

For defaults that must be computed fresh for each instance (timestamps, UUIDs, new collections). A plain default is evaluated once when the class is defined.
</details>

<details><summary>4. Is `tags: list[str] = []` a bug in a Pydantic model?</summary>

No. Pydantic copies mutable defaults for each instance. It is a bug in a plain function signature or a dataclass.
</details>

<details><summary>5. What happens in FastAPI when a model fails validation on input vs on output?</summary>

Input: `RequestValidationError` → 422 to the client. Output (`response_model` or return type): `ResponseValidationError` → 500, since your code produced bad data.
</details>

---

<a id="s3-2"></a>
### 3.2 (Intermediate) Validators: `field_validator`, `model_validator`, `before` vs `after` mode

#### Concept
When types and `Field` constraints aren't enough, add your own validation:

| Validator | Runs on | Typical use |
|---|---|---|
| `@field_validator("f", mode="after")` (default) | One field, **after** Pydantic parsed it to the right type | Business rules on a clean value |
| `@field_validator("f", mode="before")` | The **raw input**, before parsing | Normalising input (`"a,b"` → `["a", "b"]`) |
| `mode="wrap"` | Raw input, plus a `handler` to call the default validation | Rare: try/fallback logic |
| `@model_validator(mode="after")` | The whole built model (`self`) | Checks across fields |
| `@model_validator(mode="before")` | The raw input dict | Reshaping the payload |

`Annotated` validators (`AfterValidator`, `BeforeValidator`) put the same logic in a reusable type.

#### Code
```python
from typing import Annotated, Self

from pydantic import AfterValidator, BaseModel, ValidationError, field_validator, model_validator

BANNED = {"spam", "scam"}


def no_banned_words(text: str) -> str:
    if any(word in text.lower() for word in BANNED):
        raise ValueError("message contains banned words")
    return text

CleanText = Annotated[str, AfterValidator(no_banned_words)]   # reusable type


class TemplateCreate(BaseModel):
    name: str
    content: CleanText
    variables: list[str] = []

    @field_validator("name")                      # after mode: value is already a str
    @classmethod
    def slug_name(cls, v: str) -> str:
        if not v.replace("_", "").isalnum():
            raise ValueError("name must be letters, digits or _")
        return v.lower()

    @field_validator("variables", mode="before")  # raw input: accept "a,b" or ["a","b"]
    @classmethod
    def split_csv(cls, v: object) -> object:
        return [s.strip() for s in v.split(",")] if isinstance(v, str) else v

    @model_validator(mode="after")
    def variables_used(self) -> Self:
        missing = [v for v in self.variables if "{" + v + "}" not in self.content]
        if missing:
            raise ValueError(f"variables not used in content: {missing}")
        return self


print(TemplateCreate(name="Welcome", content="Hi {name}", variables="name"))
try:
    TemplateCreate(name="x", content="Hi", variables=["name"])
except ValidationError as e:
    print(e.errors()[0]["msg"])   # Value error, variables not used in content: ['name']
```
> Python: **`@classmethod`** — makes a method receive the class (`cls`) instead of an instance; v2 field validators are class methods.
>
> Python: **`Self`** — a type hint meaning "an instance of this same class".
>
> Python: **`any(gen)`** — `True` if at least one item is truthy.
>
> Python: **generator expression / list comprehension** (`[x for x in xs if ...]`) — a compact way to build a sequence by looping and filtering.
>
> Python: **`isinstance(x, T)`** — `True` if `x` is an instance of type `T`.
>
> Python: **`ValueError`** — the built-in exception for "right type, bad value"; Pydantic turns it into a validation error.
>
> Python: **set literal** (`{"spam", "scam"}`) — an unordered collection of unique items with fast membership checks.

#### Under the hood
- Validators become functions inside the compiled core schema. `before` runs before the type check, `after` after it.
- If a validator raises `ValueError` or `AssertionError`, Pydantic collects it as an error (type `value_error`). Any other exception is **not** caught and goes up as-is (a 500 in FastAPI).
- In FastAPI, these errors appear in the 422 `detail` list with the field's `loc`.

#### Pitfalls
❌ v1 syntax:
```python
from pydantic import validator
@validator("name")               # deprecated in v2
def check(cls, v): ...
```
✅ `@field_validator("name")` + `@classmethod`.

❌ Forgetting to return the value from a validator → the field becomes `None`. ✅ Always `return v` (or `self` in an after model validator).

❌ Raising `HTTPException` inside a validator: it isn't a validation error and skips the 422 format. ✅ Raise `ValueError`.

❌ Doing I/O (DB lookups) inside validators. Validators are sync and run on the event loop. ✅ Check uniqueness and existence in the service or a dependency.

#### Best practices
- Prefer `Field` constraints and `Annotated` types; write validators only for real rules.
- `before` for normalising, `after` for rules.
- Keep validators pure and fast.

#### Interview questions
<details><summary>1. `before` vs `after` field validators?</summary>

`before` receives the raw input before type parsing (use it to normalise). `after` (the default) receives the already-parsed, typed value (use it for rules).
</details>

<details><summary>2. How do you validate two fields against each other in v2?</summary>

`@model_validator(mode="after")` on an instance method that checks `self.a` and `self.b` and returns `self`. (In v1 this was `@root_validator`.)
</details>

<details><summary>3. What should a validator raise to produce a proper validation error?</summary>

`ValueError` (or `AssertionError`, or `PydanticCustomError` for custom error types). Other exceptions aren't caught.
</details>

<details><summary>4. How do you reuse a validator across many models?</summary>

Put it in an `Annotated` type: `CleanText = Annotated[str, AfterValidator(fn)]`, then use `CleanText` as the field type.
</details>

<details><summary>5. Why not check "email already exists" in a Pydantic validator?</summary>

Validators are sync, run on the event loop, and should be pure. A DB call there blocks the loop and mixes data access into the schema. Do it in the service or a dependency, and return a 409.
</details>

---

<a id="s3-3"></a>
### 3.3 (Intermediate) Nested models, lists, `Literal`, unions, discriminated unions

#### Concept
Models can contain other models, lists of models and dicts. When a field can be one of several shapes, use a **union**. When each shape has a tag field (`"type": "text"`), use a **discriminated union**: Pydantic reads the tag and validates against just that one model. That's faster, gives clearer errors and produces a clean OpenAPI `oneOf` with a `discriminator`.

#### Code
```python
from typing import Annotated, Literal

from fastapi import FastAPI
from pydantic import BaseModel, Field, HttpUrl


class TextContent(BaseModel):
    type: Literal["text"]
    text: str = Field(min_length=1)


class ImageContent(BaseModel):
    type: Literal["image"]
    url: HttpUrl
    width: int = Field(gt=0)


class TemplateContent(BaseModel):
    type: Literal["template"]
    template_id: int
    variables: dict[str, str] = {}


Content = Annotated[TextContent | ImageContent | TemplateContent, Field(discriminator="type")]


class Participant(BaseModel):
    user_id: int
    role: Literal["owner", "member"] = "member"


class ConversationCreate(BaseModel):
    title: str
    participants: list[Participant] = Field(min_length=2)
    first_message: Content


app = FastAPI()


@app.post("/conversations")
async def create_conversation(payload: ConversationCreate) -> dict:
    content = payload.first_message
    kind = "image" if isinstance(content, ImageContent) else content.type
    return {"participants": len(payload.participants), "first_message_type": kind}
```
> Python: **conditional expression** (`a if cond else b`) — chooses between two values in one expression.
>
> Python: **`dict[str, str]`** — a dictionary with string keys and string values.

Request:
```json
{"title": "Team", "participants": [{"user_id": 1}, {"user_id": 2}],
 "first_message": {"type": "template", "template_id": 3, "variables": {"name": "Ana"}}}
```

#### Under the hood
- A plain union is tried **left to right** in "smart mode": Pydantic first looks for an exact type match, then the first one that validates. Errors list every member that failed.
- A discriminated union looks up the tag and validates only that member. A wrong tag gives one clear `union_tag_invalid` error.
- OpenAPI: `oneOf` + `discriminator.mapping`, which client generators turn into proper tagged types.

#### Pitfalls
❌ A plain union of similar models:
```python
first_message: TextContent | TemplateContent   # without Literal tags,
# a dict that fits both may match the wrong one
```
✅ Give each a `Literal` tag and use `Field(discriminator="type")`.

❌ `participants: list[Participant] = []` with no limits → an empty or huge list is accepted. ✅ `Field(min_length=..., max_length=...)` on lists.

#### Best practices
- Model polymorphic payloads (message content, webhook events) as discriminated unions.
- Limit list lengths to protect the server.
- Name nested models clearly; their names become OpenAPI component names.

#### Interview questions
<details><summary>1. What is a discriminated union and why use one?</summary>

A union of models that each have a `Literal` tag field, declared with `Field(discriminator="type")`. Pydantic validates only the member the tag names: faster, one clear error, and a proper OpenAPI discriminator.
</details>

<details><summary>2. How does Pydantic v2 validate a plain (non-discriminated) union?</summary>

"Smart mode": it prefers an exact type match, otherwise the first member that validates, left to right. If all fail, it reports errors for each member.
</details>

<details><summary>3. How do you limit a field to a few string values?</summary>

`Literal["owner", "member"]` or a `str` `Enum`.
</details>

<details><summary>4. How do you limit a list's length?</summary>

`Field(min_length=1, max_length=50)` on the list field.
</details>

---

<a id="s3-4"></a>
### 3.4 (Intermediate) Serialization: `model_dump`, `model_dump_json`, `exclude`, `by_alias`, `computed_field`, custom serializers

#### Concept
Serialization turns a model into a dict or JSON.

| Method / option | What it does |
|---|---|
| `model_dump()` | → dict of Python objects (`datetime` stays a `datetime`) |
| `model_dump(mode="json")` | → dict of JSON-safe values (`datetime` → ISO string) |
| `model_dump_json()` | → JSON `str`, made in Rust (fastest) |
| `include=` / `exclude=` | Pick or drop fields (sets or nested dicts) |
| `exclude_unset=True` | Only fields the client actually sent (used for PATCH) |
| `exclude_none=True` / `exclude_defaults=True` | Drop `None`s / unchanged defaults |
| `by_alias=True` | Use field aliases as keys |
| `@computed_field` | Adds a value calculated from other fields to the output |
| `@field_serializer` / `@model_serializer` / `PlainSerializer` | Change how a field or the whole model is output |

#### Code
```python
from datetime import datetime, timezone
from decimal import Decimal
from typing import Annotated

from pydantic import BaseModel, Field, PlainSerializer, computed_field, field_serializer

Money = Annotated[Decimal, PlainSerializer(lambda v: f"{v:.2f}", return_type=str)]


class MessageOut(BaseModel):
    id: int
    body: str
    sender_name: str = Field(alias="senderName")
    sent_at: datetime
    password_hash: str = Field(exclude=True)        # never serialised
    cost: Money = Decimal("0.005")

    @computed_field
    @property
    def preview(self) -> str:
        return self.body[:20] + ("…" if len(self.body) > 20 else "")

    @field_serializer("sent_at")
    def iso_utc(self, v: datetime) -> str:
        return v.astimezone(timezone.utc).isoformat(timespec="seconds")


m = MessageOut(id=1, body="Hello there, this is a long message", senderName="Ana",
               sent_at=datetime(2024, 5, 1, 12, 0, tzinfo=timezone.utc), password_hash="x")
print(m.model_dump())                       # keys: id, body, sender_name, sent_at, cost, preview
print(m.model_dump(by_alias=True, include={"sender_name"}))   # {'senderName': 'Ana'}
print(m.model_dump_json(exclude={"cost"}))  # JSON string, sent_at as "...12:00:00+00:00"
```
> Python: **`Decimal`** — an exact decimal number type, used for money instead of `float`.
>
> Python: **`@property`** — makes a method readable like an attribute (`m.preview`, no parentheses).
>
> Python: **slicing** (`s[:20]`) — takes part of a sequence, here the first 20 characters.
>
> Python: **format spec** (`f"{v:.2f}"`) — formats a number with exactly 2 decimals.

#### Under the hood
- `pydantic-core` builds a serializer next to the validator. `model_dump_json()` writes JSON directly in Rust, without building a Python dict first.
- `computed_field` values are included in output and in the **serialization** (output) JSON Schema, not the input schema. This is one reason FastAPI can produce `Model-Input` and `Model-Output` schemas.
- FastAPI serialises responses with the `response_model`'s serializer (`TypeAdapter.dump_python(mode="json")`) and then `json.dumps`, or straight to JSON bytes in newer versions when it can.

#### Pitfalls
❌ `json.dumps(model.model_dump())` → fails on `datetime`/`UUID`/`Decimal`. ✅ `model.model_dump_json()` or `model_dump(mode="json")`.

❌ v1 method names: `.dict()`, `.json()`, `.copy()`, `.parse_obj()`. ✅ `.model_dump()`, `.model_dump_json()`, `.model_copy()`, `.model_validate()`.

❌ Hiding secrets only by leaving them out of the response by hand. ✅ `Field(exclude=True)`, or better, a separate Out schema (4.1).

#### Best practices
- Use `model_dump(exclude_unset=True)` for PATCH.
- Use `computed_field` for values derived from others (previews, full names, URLs).
- Use `Decimal` with a serializer for money.

#### Interview questions
<details><summary>1. `model_dump()` vs `model_dump(mode="json")` vs `model_dump_json()`?</summary>

The first returns Python objects (datetime stays datetime). `mode="json"` returns JSON-safe Python values (strings, numbers). `model_dump_json()` returns a JSON string, made in Rust: the fastest.
</details>

<details><summary>2. What does `exclude_unset=True` do and where is it useful?</summary>

It leaves out fields the caller didn't set explicitly (defaults aren't counted as set). It's the key to PATCH: apply only the fields the client sent.
</details>

<details><summary>3. What is `computed_field`?</summary>

A decorator (with `@property`) that adds a value calculated from other fields to the serialized output and the output JSON Schema.
</details>

<details><summary>4. How do you change how one field is serialised?</summary>

`@field_serializer("field")` on the model, or reuse an `Annotated[T, PlainSerializer(fn)]` type. `@model_serializer` controls the whole output.
</details>

<details><summary>5. How do you make sure a field never appears in output?</summary>

`Field(exclude=True)` on the model, or (better in FastAPI) leave it out of the response schema entirely.
</details>

---

<a id="s3-5"></a>
### 3.5 (Intermediate) `model_config`: `from_attributes`, `extra="forbid"`, `str_strip_whitespace`, aliases (camelCase ↔ snake_case)

#### Concept
`model_config = ConfigDict(...)` sets model-wide behaviour. The options you'll use most in FastAPI:

| Option | Effect |
|---|---|
| `from_attributes=True` | Build the model from object **attributes** (ORM objects); v1 called this `orm_mode` |
| `extra="forbid"` / `"ignore"` (default) / `"allow"` | Reject / drop / keep unknown fields |
| `str_strip_whitespace=True` | Trim strings |
| `alias_generator=to_camel` | Make an alias for every field (camelCase on the wire) |
| `populate_by_name=True` (or `validate_by_name=True` in 2.11+) | Accept the Python name as well as the alias as input |
| `frozen=True` | Immutable and hashable instances |
| `strict=True` | No type conversion |
| `use_enum_values=True` | Store enum `.value` instead of the member |

#### Code
```python
from datetime import datetime

from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict
from pydantic.alias_generators import to_camel


class CamelModel(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True,
                              str_strip_whitespace=True, extra="forbid",
                              from_attributes=True)


class MessageCreate(CamelModel):
    conversation_id: int
    reply_to_id: int | None = None
    body: str


class MessageOut(CamelModel):
    id: int
    conversation_id: int
    body: str
    created_at: datetime


class FakeOrmMessage:                       # stands in for a SQLAlchemy object
    def __init__(self, body: str) -> None:
        self.id, self.conversation_id, self.body = 1, 7, body
        self.created_at = datetime(2024, 1, 1)


app = FastAPI()


@app.post("/messages", response_model=MessageOut)   # outputs camelCase (by_alias default)
async def create(payload: MessageCreate) -> FakeOrmMessage:
    # input {"conversationId": 7, "body": "  hi  "} → payload.body == "hi"
    return FakeOrmMessage(payload.body)      # from_attributes lets FastAPI read attributes
```
> Python: **`__init__`** — the method that runs when a new instance is created, to set up its attributes.
>
> Python: **tuple unpacking** (`a, b = 1, 2`) — assigns several values in one statement.

#### Under the hood
- FastAPI serialises responses with `by_alias=True` by default (`response_model_by_alias=True`), so camelCase aliases appear in JSON and in the docs.
- `from_attributes` makes Pydantic read `getattr(obj, field)` instead of `obj[field]`. FastAPI validates the returned ORM object against `response_model` using it.
- `extra="forbid"` turns unknown keys into `extra_forbidden` errors → 422, which catches client typos.

#### Pitfalls
❌ v1 config:
```python
class Config:
    orm_mode = True
```
✅ `model_config = ConfigDict(from_attributes=True)`.

❌ An alias without `populate_by_name=True` → your own Python code must use the camelCase names (`MessageCreate(conversationId=1)`). ✅ Turn on populate-by-name.

❌ `extra="allow"` on input models → unknown data ends up in your model (mass-assignment risk). ✅ `"forbid"` on public input models.

#### Best practices
- Make a `CamelModel` (or `AppModel`) base class with your shared config and inherit from it.
- Use `extra="forbid"` for input schemas, and the default `"ignore"` for output and ORM conversion.
- Turn on `from_attributes` only on schemas that read ORM objects.

#### Interview questions
<details><summary>1. What is `from_attributes` and what was it called in v1?</summary>

It lets a model be built from an object's attributes (like a SQLAlchemy instance) through `Model.model_validate(obj)` or FastAPI's response validation. v1 called it `orm_mode = True` and used `from_orm()`.
</details>

<details><summary>2. How do you expose a camelCase API while writing snake_case Python?</summary>

`ConfigDict(alias_generator=to_camel, populate_by_name=True)`. FastAPI accepts camelCase input and outputs by alias by default.
</details>

<details><summary>3. What does `extra="forbid"` protect against?</summary>

Unknown fields: client typos (they get a 422 instead of being silently ignored) and mass assignment of fields you didn't mean to accept.
</details>

<details><summary>4. Where do you put model configuration in v2?</summary>

In a `model_config = ConfigDict(...)` class attribute, not an inner `class Config`.
</details>

---

<a id="s3-6"></a>
### 3.6 (Advanced) Generic response models (`Page[T]`, `ApiResponse[T]`)

#### Concept
Many endpoints return the same wrapper around different content: a page of messages, a page of users, an envelope `{data, meta}`. A **generic model** defines the wrapper once. `Page[MessageOut]` and `Page[UserOut]` are then two concrete models with correct validation and separate OpenAPI schemas (`Page_MessageOut_`).

#### Code
```python
from typing import Generic, TypeVar

from fastapi import FastAPI
from pydantic import BaseModel, Field

T = TypeVar("T")


class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int = Field(ge=0)
    limit: int
    offset: int


class ApiResponse(BaseModel, Generic[T]):
    data: T
    meta: dict[str, str] = {}


class MessageOut(BaseModel):
    id: int
    body: str


class UserOut(BaseModel):
    id: int
    display_name: str


app = FastAPI()


@app.get("/messages")
async def list_messages(limit: int = 20, offset: int = 0) -> Page[MessageOut]:
    items = [MessageOut(id=i, body=f"msg {i}") for i in range(offset, offset + limit)]
    return Page(items=items, total=1000, limit=limit, offset=offset)


@app.get("/users/{user_id}")
async def get_user(user_id: int) -> ApiResponse[UserOut]:
    return ApiResponse(data=UserOut(id=user_id, display_name="Ana"), meta={"v": "1"})
```
> Python: **`TypeVar("T")`** — declares a placeholder type that a generic class or function is written in terms of.
>
> Python: **`Generic[T]`** — base class that makes a class generic, so it can be written `Page[MessageOut]`.
>
> Python: **`range(a, b)`** — the integers from `a` up to (not including) `b`.

On Python 3.12+ you can write `class Page[T](BaseModel):` instead of `TypeVar` + `Generic`.

#### Under the hood
- `Page[MessageOut]` makes (and caches) a new concrete subclass with `T` replaced by the real type, and its own core schema.
- FastAPI names the OpenAPI component after it (`Page_MessageOut_`).
- Unfilled `Page` (no type) treats `T` as `Any`, so no validation of items.

#### Pitfalls
❌ `items: list` (no generic) → items aren't validated or documented. ✅ `list[T]` with a parameterised `Page[...]` in the return type.

❌ Returning `Page(items=...)` from a route declared `-> Page[MessageOut]` with ORM objects as items and no `from_attributes` on `MessageOut`. ✅ Turn on `from_attributes` on the item schema.

#### Best practices
- One `Page[T]` for every list endpoint, so clients paginate the same way everywhere.
- Avoid a generic envelope on every response unless clients need it; it makes each payload bigger and harder to read.

#### Interview questions
<details><summary>1. How do you make a reusable paginated response model?</summary>

`class Page(BaseModel, Generic[T])` with `items: list[T]` plus metadata, then return `Page[MessageOut]`. Each parameterisation is a separate concrete model with its own schema.
</details>

<details><summary>2. How does a generic model appear in OpenAPI?</summary>

As a separate component per parameterisation, e.g. `Page_MessageOut_`, with `items` pointing to `MessageOut`.
</details>

<details><summary>3. What happens if you use `Page` without a type parameter?</summary>

`T` becomes `Any`: items aren't validated and the schema doesn't say what they are.
</details>

<details><summary>4. What's the Python 3.12 syntax for this?</summary>

`class Page[T](BaseModel): items: list[T]`. Pydantic supports PEP 695 type parameters.
</details>

---

<a id="s3-7"></a>
### 3.7 (Basic) `pydantic-settings` for app configuration and env variables

#### Concept
`pydantic-settings` (a separate package: `pip install pydantic-settings`) gives you `BaseSettings`, a model that fills its fields from **environment variables** and `.env` files, with full type validation. If a required setting is missing or wrong, the app fails **at startup**, not hours later in production. In FastAPI you usually expose it through a cached `get_settings()` dependency so tests can override it.

#### Code
```python
from functools import lru_cache
from typing import Annotated, Literal

from fastapi import Depends, FastAPI
from pydantic import BaseModel, PostgresDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class RedisSettings(BaseModel):
    url: str = "redis://localhost:6379/0"
    ttl_seconds: int = 300


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="MSG_",
                                      env_nested_delimiter="__", extra="ignore")

    environment: Literal["dev", "test", "prod"] = "dev"
    database_url: PostgresDsn = "postgresql+asyncpg://app:app@localhost/messaging"
    jwt_secret: SecretStr                          # required: MSG_JWT_SECRET
    access_token_minutes: int = 15
    cors_origins: list[str] = ["http://localhost:3000"]   # MSG_CORS_ORIGINS='["https://a.com"]'
    redis: RedisSettings = RedisSettings()        # MSG_REDIS__TTL_SECONDS=60


@lru_cache
def get_settings() -> Settings:
    return Settings()                             # read env once, then cached


SettingsDep = Annotated[Settings, Depends(get_settings)]
app = FastAPI()


@app.get("/config")
async def show_config(settings: SettingsDep) -> dict:
    return {"env": settings.environment, "redis_ttl": settings.redis.ttl_seconds,
            "secret_set": bool(settings.jwt_secret.get_secret_value())}
```
> Python: **`@lru_cache`** (`functools`) — remembers a function's results by arguments; with no arguments, the function runs once and the result is reused.
>
> Python: **`bool(x)`** — converts a value to `True`/`False` (empty strings, 0 and `None` are `False`).

Run with `MSG_JWT_SECRET=change-me fastapi dev main.py`. Without it, `get_settings()` raises a `ValidationError` naming the missing field.

#### Under the hood
- Sources, from highest priority to lowest: init kwargs → environment variables → `.env` file → secrets directory (`secrets_dir`) → defaults. You can change this with `settings_customise_sources`.
- Complex types (`list`, `dict`, nested models) are read from env values as **JSON**; nested fields can also be set with `env_nested_delimiter`.
- `SecretStr` hides the value in `repr()` and logs (`'**********'`); call `.get_secret_value()` to read it.

#### Pitfalls
❌ A global `settings = Settings()` that tests can't swap.
✅ `get_settings()` with `@lru_cache`, used through `Depends`; tests override it (5.8) or call `get_settings.cache_clear()`.

❌ Calling `Settings()` inside every request → re-reads the env and `.env` file each time. ✅ Cache it.

❌ v1 import `from pydantic import BaseSettings`. ✅ `from pydantic_settings import BaseSettings`.

#### Best practices
- Use `SecretStr` for every secret.
- Use `env_prefix` to avoid clashing with other apps' variables.
- Never commit `.env`; commit `.env.example` instead.
- Check settings at startup (call `get_settings()` in lifespan) so a bad deploy fails fast.

#### Interview questions
<details><summary>1. How do you manage configuration in a FastAPI app?</summary>

A `pydantic-settings` `BaseSettings` class with typed fields read from env and `.env`, exposed through an `@lru_cache`'d `get_settings()` used as a dependency, so it's validated once and easy to override in tests.
</details>

<details><summary>2. Why `@lru_cache` on `get_settings`?</summary>

So the environment and `.env` are read and validated once per process, not on every request, while still being injectable and replaceable.
</details>

<details><summary>3. What's the priority order of settings sources?</summary>

Init arguments > environment variables > `.env` file > secrets directory > field defaults (changeable with `settings_customise_sources`).
</details>

<details><summary>4. How do you set a list or nested setting through env vars?</summary>

Lists and dicts as JSON (`MSG_CORS_ORIGINS='["a","b"]'`). Nested model fields with `env_nested_delimiter="__"` (`MSG_REDIS__URL=...`) or a JSON value for the whole model.
</details>

<details><summary>5. What does `SecretStr` do?</summary>

It hides the value in `repr`, `str` and logs, and serialises as `'**********'`. You read the real value only with `.get_secret_value()`.
</details>

---

<a id="s3-8"></a>
### 3.8 (Intermediate) Pydantic v1 → v2 differences (an interview favourite)

#### Concept
FastAPI 0.100+ supports v2. Support for Pydantic v1 models is deprecated in recent FastAPI releases and is being removed, so write new code for v2 only. Interviewers ask about the differences because many codebases have migrated.

| Topic | Pydantic v1 | Pydantic v2 |
|---|---|---|
| Core | Pure Python | Rust (`pydantic-core`), 5–50× faster |
| Config | `class Config:` | `model_config = ConfigDict(...)` |
| ORM mode | `orm_mode = True`, `from_orm()` | `from_attributes=True`, `model_validate(obj)` |
| To dict / JSON | `.dict()`, `.json()` | `.model_dump()`, `.model_dump_json()` |
| Parse | `parse_obj()`, `parse_raw()` | `model_validate()`, `model_validate_json()` |
| Copy | `.copy(update=...)` | `.model_copy(update=...)` |
| Schema | `.schema()` | `.model_json_schema()` |
| Field validator | `@validator` | `@field_validator` + `@classmethod` |
| Whole-model validator | `@root_validator` | `@model_validator(mode="before"/"after")` |
| Validator `always=True` | Supported | Use `validate_default=True` on the field |
| Fields set | `__fields_set__` | `model_fields_set` |
| Field info | `__fields__` | `model_fields` |
| Generic models | `GenericModel` | Plain `BaseModel, Generic[T]` |
| Custom root | `__root__` | `RootModel[list[int]]` |
| Settings | `pydantic.BaseSettings` | `pydantic_settings.BaseSettings` (separate package) |
| `Optional[X]` | Optional **and** defaults to `None` | Required unless a default is given |
| Regex | `regex=` | `pattern=` |
| Conversion | Very lax (`1.9` → `1` for int) | Lax but safer (`1.9` → error for int; `"1"` → 1 still fine) |
| Validate any type | `parse_obj_as(T, data)` | `TypeAdapter(T).validate_python(data)` |
| Constrained types | `constr(...)`, `conint(...)` | `Annotated[str, Field(...)]` (`constr` still exists) |

#### Code
```python
from pydantic import BaseModel, ConfigDict, RootModel, TypeAdapter, field_validator


class User(BaseModel):                    # v2 style throughout
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str | None = None               # v2: needs "= None" to be optional

    @field_validator("name")
    @classmethod
    def strip(cls, v: str | None) -> str | None:
        return v.strip() if v else v


class UserIds(RootModel[list[int]]):      # replaces __root__
    pass


u = User.model_validate({"id": "1", "name": " Ana "})
print(u.model_dump(), u.model_fields_set)              # {'id': 1, 'name': 'Ana'} {'id', 'name'}
print(u.model_copy(update={"name": "Bo"}).name)        # Bo
print(UserIds.model_validate([1, "2"]).root)           # [1, 2]
print(TypeAdapter(list[User]).validate_python([{"id": 2}]))  # validate non-model types
```
> Python: **`str.strip()`** — returns the string without spaces at the start and end.

#### Under the hood
Pydantic v2 ships a `pydantic.v1` module with the old API, for gradual migration. The `bump-pydantic` tool rewrites most v1 code automatically.

#### Pitfalls
❌ Assuming `Optional[str]` still means "defaults to None" after migrating. A field like `name: Optional[str]` becomes **required**.
✅ Add `= None` everywhere you meant "optional".

❌ Calling `.dict()` in v2 → works with a deprecation warning, then breaks in v3. ✅ Change to `model_dump()`.

#### Best practices
- Migrate with `bump-pydantic`, then search for `Optional[` fields with no default.
- Use `TypeAdapter` to validate non-model types (`list[User]`, `dict[str, int]`).

#### Interview questions
<details><summary>1. Name five API differences between Pydantic v1 and v2.</summary>

`class Config` → `model_config`; `orm_mode` → `from_attributes`; `.dict()`/`.json()` → `.model_dump()`/`.model_dump_json()`; `@validator`/`@root_validator` → `@field_validator`/`@model_validator`; `parse_obj` → `model_validate`; `BaseSettings` moved to `pydantic-settings`; `__root__` → `RootModel`.
</details>

<details><summary>2. Why is v2 faster?</summary>

Validation and serialization run in `pydantic-core`, written in Rust. The schema is compiled once per model, and JSON can be parsed and produced directly in Rust.
</details>

<details><summary>3. What changed about `Optional` fields?</summary>

In v1, `Optional[X]` implied a default of `None`. In v2 it only means "may be None": the field is required unless you give it a default.
</details>

<details><summary>4. How do you validate a `list[User]` without a wrapper model in v2?</summary>

`TypeAdapter(list[User]).validate_python(data)` (or `.validate_json(raw)`). v1 used `parse_obj_as`.
</details>

<details><summary>5. What replaced `__root__` models?</summary>

`RootModel[T]`: `class Ids(RootModel[list[int]])`, with the value in `.root`.
</details>

<details><summary>6. Is v1 code still usable with Pydantic v2 installed?</summary>

Through `from pydantic.v1 import BaseModel`, for gradual migration. Recent FastAPI versions deprecate `pydantic.v1` models in routes, so treat this as temporary.
</details>

---

### ✅ You can now…
- [ ] Write Pydantic v2 models with constraints, defaults and the right "optional" semantics.
- [ ] Add field and model validators in the right mode.
- [ ] Model polymorphic payloads with discriminated unions.
- [ ] Control output with `model_dump` options, `computed_field` and serializers.
- [ ] Configure models (`from_attributes`, `extra`, camelCase aliases).
- [ ] Write generic `Page[T]` responses.
- [ ] Load typed settings with `pydantic-settings`.
- [ ] List the v1 → v2 changes from memory.

---

<a id="part-4"></a>
## Part 4 — Responses

What leaves your API matters as much as what comes in. This Part covers how FastAPI filters, validates and serialises what you return, and how to take full control when you need to.

<a id="s4-1"></a>
### 4.1 (Basic) `response_model`: filtering output, separate In / Out / DB schemas, `response_model_exclude_unset`

#### Concept
`response_model` tells FastAPI the shape of the response. FastAPI then:
1. **Validates** your return value against it (a bug in your code → 500, not bad data sent to the client).
2. **Filters** it: fields not in the model are dropped (this is how you avoid leaking `password_hash`).
3. **Documents** it in OpenAPI.

That's why the standard pattern is **separate schemas** for each direction:

| Schema | Used for | Contains |
|---|---|---|
| `UserCreate` (In) | Request body | `email`, `password` |
| `UserUpdate` (In) | PATCH body | all fields optional |
| `UserOut` (Out) | Response | `id`, `email`, `display_name` (no password) |
| `User` (DB) | ORM model / internal | everything, including `password_hash` |

Options: `response_model_exclude_unset`, `response_model_exclude_none`, `response_model_exclude_defaults`, `response_model_include`, `response_model_exclude`, `response_model_by_alias`.

#### Code
```python
from fastapi import FastAPI, status
from pydantic import BaseModel, ConfigDict, EmailStr


class UserBase(BaseModel):
    email: EmailStr
    display_name: str


class UserCreate(UserBase):
    password: str


class UserOut(UserBase):
    model_config = ConfigDict(from_attributes=True)
    id: int
    bio: str | None = None
    avatar_url: str | None = None


class UserInDB(UserOut):
    password_hash: str


app = FastAPI()
FAKE_DB: dict[int, UserInDB] = {}


@app.post("/users", response_model=UserOut, status_code=status.HTTP_201_CREATED)
async def create_user(payload: UserCreate) -> UserInDB:
    user = UserInDB(id=len(FAKE_DB) + 1, email=payload.email,
                    display_name=payload.display_name,
                    password_hash="hashed:" + payload.password)
    FAKE_DB[user.id] = user
    return user                          # password_hash is removed by response_model


@app.get("/users/{user_id}", response_model=UserOut, response_model_exclude_unset=True)
async def get_user(user_id: int) -> UserInDB:
    return FAKE_DB[user_id]              # bio/avatar_url left out if never set
```

#### Under the hood
- FastAPI makes a **cloned field** for the response model. In `serialize_response()` it validates your return value against it (using `from_attributes`, so ORM objects work), then dumps it with the include/exclude/by_alias options and `mode="json"`.
- Because the return value is **validated again** against `UserOut`, an internal object that's a subclass (`UserInDB`) is filtered down to only `UserOut`'s fields. In Pydantic v2, a subclass instance doesn't keep its extra fields when serialised as the parent type.
- Validation failure → `ResponseValidationError` → 500 (logged), and the client never receives bad data.

#### Pitfalls
❌ One schema for everything:
```python
class User(BaseModel):
    id: int | None = None
    email: str
    password: str           # sent back to clients in every response!

@app.post("/users", response_model=User)
async def create(user: User) -> User: ...
```
✅ Separate `UserCreate` / `UserOut` / `UserInDB`.

❌ Using `response_model_exclude={"password_hash"}` as your security. It's easy to forget on one route. ✅ Leave the field out of the Out schema entirely.

#### Best practices
- A `Base` schema with shared fields, then `Create` / `Update` / `Out` subclasses.
- Every route gets a response model (or a return type, 4.2).
- `response_model_exclude_unset=True` is useful for sparse resources and PATCH echoes, but clients then get keys that are sometimes missing; agree on it as part of the contract.

#### Interview questions
<details><summary>1. What three things does `response_model` do?</summary>

It validates the return value, filters out fields not in the model, and documents the response in OpenAPI.
</details>

<details><summary>2. How do you make sure a password hash never reaches the client?</summary>

Use separate schemas: the Out schema doesn't contain the field. `response_model` filters the returned object (even an ORM object or a richer model) down to the Out fields.
</details>

<details><summary>3. What does `response_model_exclude_unset=True` do?</summary>

It leaves out fields that weren't explicitly set on the returned object (defaults don't count as set), so the response contains only data that was actually provided.
</details>

<details><summary>4. What happens if your endpoint returns data that doesn't match the `response_model`?</summary>

FastAPI raises `ResponseValidationError` and returns a 500. Clients never receive data that breaks the contract.
</details>

<details><summary>5. Why have both `UserOut` and `UserInDB`?</summary>

`UserInDB` (or the ORM model) holds internal fields like `password_hash`. `UserOut` is the public contract. Keeping them apart makes leaks impossible by design.
</details>

---

<a id="s4-2"></a>
### 4.2 (Intermediate) Return types as response models; `response_model=None`

#### Concept
Since FastAPI 0.89, the **return type annotation** works as the response model: `-> UserOut` gives you validation, filtering and docs, plus editor and type-checker support.

Rules:
| You write | Response model used |
|---|---|
| `-> UserOut` only | `UserOut` |
| `response_model=UserOut` and `-> UserInDB` | `response_model` wins (`UserOut`) |
| `-> Response` (or a subclass) | None: returned as is |
| `-> UserOut \| RedirectResponse` | Error: not a valid Pydantic field. Add `response_model=None` |
| `response_model=None` | No validation/filtering; return type is just for the type checker |

When to use `response_model=` instead of the return type: when you return an internal type (an ORM object, `UserInDB`) and want the type checker to be correct about it.

#### Code
```python
from fastapi import FastAPI, Response
from fastapi.responses import RedirectResponse
from pydantic import BaseModel

app = FastAPI()


class TemplateOut(BaseModel):
    id: int
    name: str


@app.get("/templates/{template_id}")
async def get_template(template_id: int) -> TemplateOut:            # return type = model
    return TemplateOut(id=template_id, name="welcome")


@app.get("/templates")
async def list_templates() -> list[TemplateOut]:
    return [TemplateOut(id=1, name="welcome")]


@app.get("/t/{short}", response_model=None)                         # union with Response
async def short_link(short: str) -> TemplateOut | RedirectResponse:
    if short == "docs":
        return RedirectResponse("/docs")
    return TemplateOut(id=1, name=short)


@app.get("/templates/{template_id}/raw")
async def raw(template_id: int) -> Response:                        # Response → no model
    return Response(content=f"template {template_id}", media_type="text/plain")
```

#### Under the hood
When a route is registered, FastAPI checks the return annotation. If `response_model` is left at its default, it uses the annotation, unless it is a `Response` subclass. It then tries to make a Pydantic field from it; unions that include a `Response` fail with `FastAPIError: Invalid args for response field`, which `response_model=None` avoids.

#### Pitfalls
❌ `-> dict` hoping for filtering. It only checks "it's a dict", with no field filtering and no docs. ✅ Return a Pydantic model type.

❌ Union of a model and a `Response` with no `response_model=None` → startup error. ✅ Add `response_model=None`.

#### Best practices
- Default to return annotations; switch to `response_model=` when the internal and public types differ.
- Make sure the return type is honest; let the type checker help you.

#### Interview questions
<details><summary>1. Can the return annotation replace `response_model`?</summary>

Yes (FastAPI 0.89+). It's used for validation, filtering and docs. If both are given, `response_model` wins.
</details>

<details><summary>2. When would you use `response_model=None`?</summary>

When the return annotation isn't a valid Pydantic type (e.g. a union with `Response`), or when you want to turn off validation and filtering entirely.
</details>

<details><summary>3. When should you still use `response_model=` explicitly?</summary>

When the function returns an internal type (ORM object, `UserInDB`) but the public response is a different schema. You keep an honest return annotation for type checking and the public model for filtering.
</details>

<details><summary>4. What happens with `-> Response`?</summary>

FastAPI skips response-model logic and sends the response object as is.
</details>

---

<a id="s4-3"></a>
### 4.3 (Intermediate) Response classes

#### Concept
Most response classes come from Starlette; FastAPI adds `EventSourceResponse` (and the now-deprecated `ORJSONResponse`/`UJSONResponse`). They're all in `fastapi.responses`.

| Class | Use for | Notes |
|---|---|---|
| `JSONResponse` | Default for returned data | With a return type or `response_model`, current FastAPI has Pydantic write the JSON bytes directly (fast, in Rust) |
| `ORJSONResponse` | *Was* the "fast JSON" option | **Deprecated** in recent FastAPI: declaring a return type or `response_model` is now faster and needs no extra class |
| `HTMLResponse` | HTML pages | `media_type="text/html"` |
| `PlainTextResponse` | Plain text | |
| `RedirectResponse` | Redirects | 307 by default (keeps method); use 303 after a POST form |
| `FileResponse` | Files from disk | Streams in chunks, sets `Content-Length`, `ETag`, `Last-Modified`; handles Range requests |
| `StreamingResponse` | Data you produce over time (CSV exports, proxying) | Takes a sync or async iterator |
| `EventSourceResponse` | Server-Sent Events | Use as `response_class=` on a path operation that `yield`s (10.3) |
| `Response` | Anything | You set `content` and `media_type` |

Set it per route with `response_class=` (documents the media type) or app-wide with `FastAPI(default_response_class=...)`.

**Streaming with `yield` (recent FastAPI):** a path operation that is itself a generator, typed `-> AsyncIterator[MessageOut]`, is streamed as **JSON Lines** (`application/jsonl`, one JSON object per line). Each item is validated against the item type and documented in OpenAPI, with no `StreamingResponse` boilerplate.

#### Code
```python
import asyncio
from collections.abc import AsyncIterator

from fastapi import FastAPI
from fastapi.responses import (FileResponse, HTMLResponse, PlainTextResponse,
                               RedirectResponse, StreamingResponse)
from pydantic import BaseModel

app = FastAPI()


class MessageOut(BaseModel):
    id: int
    body: str


@app.get("/conversations/{cid}/messages/stream")
async def stream_messages(cid: int) -> AsyncIterator[MessageOut]:   # JSON Lines
    for i in range(1, 4):
        yield MessageOut(id=i, body=f"message {i}")   # each line validated + serialised


@app.get("/conversations/{cid}/export.csv")
async def export_csv(cid: int) -> StreamingResponse:
    async def rows() -> AsyncIterator[str]:
        yield "id,body\n"
        for i in range(1, 4):
            await asyncio.sleep(0)                          # e.g. await db fetch
            yield f"{i},message {i}\n"
    return StreamingResponse(rows(), media_type="text/csv",
                             headers={"Content-Disposition": f'attachment; filename="c{cid}.csv"'})


@app.get("/attachments/{name}")
async def attachment(name: str) -> FileResponse:
    return FileResponse(f"./uploads/{name}", filename=name)   # sanitise name in real code


@app.get("/", response_class=HTMLResponse)
async def home() -> str:
    return "<h1>Messaging API</h1><a href='/docs'>docs</a>"


@app.get("/ping", response_class=PlainTextResponse)
async def ping() -> str:
    return "pong"


@app.get("/old-inbox")
async def old() -> RedirectResponse:
    return RedirectResponse("/conversations", status_code=301)
```
> Python: **async generator** (`async def` with `yield`) — produces values one at a time and can `await` between them; consumed with `async for`.
>
> Python: **`AsyncIterator[str]`** (`collections.abc`) — the type of something you loop over with `async for` that gives `str` values.
>
> Python: **`for` loop** — repeats the block once for each item of an iterable.

#### Under the hood
- When you return data (not a `Response`), FastAPI serialises it with `jsonable_encoder`/the response model and passes the result to the route's `response_class`.
- `StreamingResponse` iterates your iterator and sends each chunk with `send({"type": "http.response.body", "body": chunk, "more_body": True})`. A **sync** iterator is run in the thread pool.
- `FileResponse` reads the file in chunks (in threads via `anyio`) and never loads it whole.

#### Pitfalls
❌ `FileResponse(f"./uploads/{name}")` with a user-controlled `name` → path traversal (`../../etc/passwd`).
✅ Look up files by ID in your DB, or resolve the path and check it's inside the uploads folder.

❌ `RedirectResponse` after a form POST with the default 307 → the browser re-POSTs. ✅ `status_code=303`.

❌ Building a 500 MB CSV in memory and returning `Response`. ✅ `StreamingResponse` with a generator.

#### Best practices
- For fast JSON, declare a return type or `response_model`; FastAPI then serialises with Pydantic's Rust core. Don't add `ORJSONResponse` to new code (deprecated).
- Use a `yield` path operation (JSON Lines) for streaming lists of typed items; use `StreamingResponse` for raw bytes or text such as CSV.
- Set `response_class` on non-JSON routes so the docs show the right media type.
- Stream anything large.

#### Interview questions
<details><summary>1. How do you return a large CSV without loading it into memory?</summary>

`StreamingResponse` with a (preferably async) generator that yields rows, `media_type="text/csv"` and a `Content-Disposition` header.
</details>

<details><summary>2. `FileResponse` vs `StreamingResponse`?</summary>

`FileResponse` is for a file on disk: it streams it and sets `Content-Length`, `ETag` and `Last-Modified`, and supports Range requests. `StreamingResponse` is for content produced on the fly by an iterator.
</details>

<details><summary>3. Should you still use `ORJSONResponse` for speed?</summary>

Not in current FastAPI: it's deprecated. When a return type or `response_model` is declared, FastAPI has Pydantic serialise straight to JSON bytes in Rust, which is at least as fast. In older code you'll see `FastAPI(default_response_class=ORJSONResponse)`; interviewers may ask why it was used (orjson was much faster than `json.dumps`).
</details>

<details><summary>4. How do you stream a list of typed objects?</summary>

Make the path operation an async generator typed `-> AsyncIterator[ItemOut]` and `yield` items. Recent FastAPI streams them as JSON Lines (`application/jsonl`), validating each item.
</details>

<details><summary>5. Why might a redirect after POST use 303?</summary>

303 tells the client to follow the redirect with GET. 307 (Starlette's default) and 308 keep the original method, which would re-submit the POST.
</details>

<details><summary>6. What's the difference between `response_class=` and returning a response instance?</summary>

`response_class=` keeps FastAPI's serialisation and response-model handling, and documents the media type. Returning an instance skips all of that and gives you full control.
</details>

---

<a id="s4-4"></a>
### 4.4 (Intermediate) Custom status codes, headers, the `Response` parameter, `responses=`

#### Concept
- **Status code depends on the request** (e.g. 200 if it exists, 201 if created): take `response: Response` and set `response.status_code`.
- **Extra headers** (`Location`, `ETag`, `X-RateLimit-Remaining`): set them on the injected `Response`.
- **Document other responses** (404, 409, a different model for 202) with `responses={...}` in the decorator or router, so clients and generated SDKs know about them.

#### Code
```python
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel

app = FastAPI()


class ConversationOut(BaseModel):
    id: int
    title: str


class ErrorOut(BaseModel):
    detail: str


DB: dict[str, ConversationOut] = {}


@app.put(
    "/conversations/by-key/{key}",
    responses={
        201: {"model": ConversationOut, "description": "Created"},
        409: {"model": ErrorOut, "description": "Title already used"},
    },
)
async def upsert_conversation(key: str, title: str, response: Response) -> ConversationOut:
    if any(c.title == title and k != key for k, c in DB.items()):
        raise HTTPException(status.HTTP_409_CONFLICT, detail="Title already used")
    created = key not in DB
    DB[key] = ConversationOut(id=len(DB) + 1 if created else DB[key].id, title=title)
    if created:
        response.status_code = status.HTTP_201_CREATED
        response.headers["Location"] = f"/conversations/by-key/{key}"
    response.headers["ETag"] = f'"{hash(DB[key].title)}"'
    return DB[key]
```
> Python: **`dict.items()`** — gives `(key, value)` pairs for looping over a dict.
>
> Python: **`hash(x)`** — an integer hash of a value (used here just to make a demo ETag).

#### Under the hood
FastAPI builds a temporary `Response`, passes it to your function, then builds the real response from your return value and copies the temporary one's `status_code` (if set), headers and cookies onto it. `responses=` only changes the OpenAPI document; it has no effect at runtime.

#### Pitfalls
❌ Expecting `responses={404: ...}` to make FastAPI return 404. It's docs only. ✅ You still `raise HTTPException(404)`.

❌ Setting `response.status_code` and then returning your own `JSONResponse`: the injected response is ignored. ✅ Use one approach.

#### Best practices
- Document every error status a route can return; generated clients rely on it.
- Put shared error responses (401, 403, 422) on the router: `APIRouter(responses={401: {...}})`.
- Return `Location` with 201.

#### Interview questions
<details><summary>1. How do you return 201 or 200 from the same endpoint depending on logic?</summary>

Take `response: Response` and set `response.status_code` before returning, or return a `JSONResponse(status_code=...)` directly (which skips response-model processing).
</details>

<details><summary>2. What does `responses=` in the decorator do at runtime?</summary>

Nothing. It only adds extra responses (models, descriptions, examples) to the OpenAPI schema.
</details>

<details><summary>3. How do you add a header to a normal JSON response?</summary>

Take `response: Response`, set `response.headers["X"] = "..."` and return your data as usual.
</details>

<details><summary>4. How do you document an error response's shape?</summary>

`responses={409: {"model": ErrorOut, "description": "..."}}` on the route, or on the router for shared errors.
</details>

---

<a id="s4-5"></a>
### 4.5 (Intermediate) `jsonable_encoder` and when you need it

#### Concept
`jsonable_encoder(obj)` turns anything FastAPI understands (Pydantic models, dataclasses, `datetime`, `UUID`, `Decimal`, `Enum`, sets, nested combinations) into **JSON-compatible Python** (dicts, lists, str, int, float, bool, None). It returns Python objects, **not a JSON string**.

You need it when you build a response or store data **yourself**, outside FastAPI's normal return path:
- Returning a `JSONResponse(content=...)` directly.
- Storing a model in a JSON column, a cache (Redis) or a document DB.
- Building the body of an exception handler.

With Pydantic v2 models, `model.model_dump(mode="json")` does the same job and is faster.

#### Code
```python
from datetime import datetime, timezone
from uuid import UUID, uuid4

from fastapi import FastAPI
from fastapi.encoders import jsonable_encoder
from fastapi.responses import JSONResponse
from pydantic import BaseModel

app = FastAPI()


class MessageEvent(BaseModel):
    id: UUID
    sent_at: datetime
    tags: set[str]


CACHE: dict[str, dict] = {}


@app.post("/events")
async def store_event() -> JSONResponse:
    event = MessageEvent(id=uuid4(), sent_at=datetime.now(timezone.utc), tags={"urgent"})
    payload = jsonable_encoder(event)        # {'id': '…', 'sent_at': '2024-…', 'tags': ['urgent']}
    CACHE[str(event.id)] = payload           # safe to json.dumps / store in Redis
    # JSONResponse(content=event) would fail: json.dumps can't encode a model or UUID
    return JSONResponse(status_code=202, content=payload)
```
> Python: **`set[str]`** — a set of strings; JSON has no sets, so it's encoded as a list.
>
> Python: **`str(x)`** — converts a value to its string form.

#### Under the hood
For Pydantic models it calls `model_dump(mode="json")` (with your include/exclude/by_alias options); for dataclasses `dataclasses.asdict`; then it walks dicts and lists recursively and uses a table of encoders (`datetime` → `isoformat()`, `UUID` → `str`, `Decimal` → int or float, `Enum` → `.value`, …). FastAPI uses it internally when there's no response model.

#### Pitfalls
❌ `JSONResponse(content=model)` → `TypeError: Object of type MessageEvent is not JSON serializable`.
✅ `JSONResponse(content=jsonable_encoder(model))` or `content=model.model_dump(mode="json")`.

❌ Thinking `jsonable_encoder` returns a string, and calling `.encode()` on it. ✅ It returns dict/list; use `json.dumps` if you need a string.

❌ `Decimal` money through `jsonable_encoder` → it becomes a float and may lose precision. ✅ Serialise money as a string with a Pydantic serializer (3.4).

#### Best practices
- When you have a Pydantic model, prefer `model_dump(mode="json")` / `model_dump_json()`.
- Use `jsonable_encoder` for mixed or non-model data, and inside exception handlers.

#### Interview questions
<details><summary>1. What does `jsonable_encoder` return?</summary>

JSON-compatible Python data (dict, list, str, int, float, bool, None), not a JSON string.
</details>

<details><summary>2. When do you need it?</summary>

Whenever you bypass FastAPI's response serialisation: returning `JSONResponse` directly, writing to caches or JSON columns, building exception handler bodies.
</details>

<details><summary>3. Why does `JSONResponse(content=model)` fail?</summary>

`JSONResponse` uses `json.dumps`, which doesn't know Pydantic models, datetimes, UUIDs and so on. Encode first.
</details>

<details><summary>4. `jsonable_encoder(model)` vs `model.model_dump(mode="json")`?</summary>

Same result for a Pydantic model. `model_dump` is direct and faster; `jsonable_encoder` also handles non-model and mixed structures.
</details>

---

### ✅ You can now…
- [ ] Use separate In/Out/DB schemas so internal fields can never leak.
- [ ] Choose between `response_model=` and return annotations, and use `response_model=None` when needed.
- [ ] Pick the right response class, including streaming and files.
- [ ] Set status codes and headers per request and document extra responses.
- [ ] Use `jsonable_encoder` when you build responses yourself.

---

<a id="part-5"></a>
## Part 5 — Dependency injection (deep dive)

Dependency injection (DI) is FastAPI's most important feature. Auth, DB sessions, settings, pagination, permissions, rate limits and test doubles all use it. Interviewers spend the most time here.

<a id="s5-1"></a>
### 5.1 (Basic) `Depends` basics, and why DI matters in FastAPI

#### Concept
A **dependency** is any callable (function, class, or object with `__call__`) whose parameters FastAPI can resolve the same way it resolves an endpoint's: path, query, header, body, other dependencies. You declare it with `Depends(callable)`; FastAPI calls it for each request and passes the result into your endpoint.

Why it matters:
- **Reuse:** write the `limit/offset` parsing, the current-user lookup or the DB session once.
- **Separation:** endpoints say *what* they need, not *how* to get it.
- **Docs:** a dependency's parameters (query params, headers, security schemes) appear in OpenAPI for every route that uses it.
- **Testing:** swap any dependency with `app.dependency_overrides` (5.8).
- **Resource lifetime:** `yield` dependencies give setup and teardown around each request (5.4).

#### Code
```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()


async def pagination(
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    offset: Annotated[int, Query(ge=0)] = 0,
) -> dict[str, int]:
    return {"limit": limit, "offset": offset}

Pagination = Annotated[dict[str, int], Depends(pagination)]


@app.get("/conversations")
async def list_conversations(page: Pagination) -> dict:
    return {"page": page, "items": []}


@app.get("/templates")
async def list_templates(page: Pagination) -> dict:      # same query params, zero copy-paste
    return {"page": page, "items": []}
```

Both routes show `limit` and `offset` as query params in `/docs`, because FastAPI flattens a dependency's parameters into the route.

#### Under the hood
- When the route is registered, `get_dependant()` inspects the endpoint signature with `inspect.signature`. Each `Depends(x)` becomes a child `Dependant` built by inspecting `x` the same way. The result is a tree, built **once**.
- For each request, `solve_dependencies()` walks the tree depth-first, resolves the leaf parameters from the request, calls each dependency (on the loop if `async def`, in the thread pool if `def`), caches results (5.3) and finally gives the values to the endpoint.
- `Depends()` with no argument uses the type hint as the callable: `x: Annotated[MyClass, Depends()]`.

#### Pitfalls
❌ Calling the dependency yourself:
```python
@app.get("/conversations")
async def list_conversations(page: dict = pagination()):   # called once at import; never per request
    ...
```
✅ Pass the function itself: `Depends(pagination)`, not `pagination()`.

❌ Doing the same work by hand in every endpoint (reading headers, opening sessions). ✅ Put it in a dependency.

#### Best practices
- Write dependencies as small functions with typed returns.
- Give each common dependency an `Annotated` alias.
- Use `async def` for dependencies that only await; `def` if they block.

#### Interview questions
<details><summary>1. What is a dependency in FastAPI?</summary>

A callable that FastAPI calls for each request, resolving its parameters (path, query, header, body, other dependencies) the same way it does for endpoints, and passing the result to whoever declared `Depends(callable)`.
</details>

<details><summary>2. Why is DI useful in FastAPI specifically?</summary>

Shared logic (auth, DB sessions, pagination) without copy-paste; dependency params documented automatically in OpenAPI; resource setup and teardown with `yield`; and easy test swapping with `dependency_overrides`.
</details>

<details><summary>3. When is the dependency graph built?</summary>

Once, when the route is registered, by inspecting signatures. Each request only walks the prepared graph.
</details>

<details><summary>4. What does `Depends()` with no argument do?</summary>

It uses the parameter's type annotation as the dependency callable, e.g. `params: Annotated[Paging, Depends()]` calls `Paging(...)`.
</details>

<details><summary>5. Can a dependency read the request body?</summary>

Yes. If it declares a Pydantic model param, FastAPI reads the body for it (the body is parsed once and shared). It can also take `request: Request` directly.
</details>

---

<a id="s5-2"></a>
### 5.2 (Intermediate) Sub-dependencies and the dependency graph

#### Concept
Dependencies can depend on other dependencies, to any depth. FastAPI resolves them in the right order and gives each result to the ones that need it. In our API, getting the conversation a user may post to looks like this:

```mermaid
flowchart BT
    S[get_settings] --> T[get_token<br/>OAuth2PasswordBearer]
    DB[get_db<br/>yield session] --> U[get_current_user]
    T --> U
    S --> U
    U --> C[get_conversation_for_member]
    DB --> C
    P[conversation_id<br/>path param] --> C
    C --> E[POST /conversations/:id/messages]
    U --> E
    DB --> E
```

`get_db` is used three times and `get_current_user` twice, but each **runs once per request** (caching, 5.3).

#### Code
```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Path

app = FastAPI()
USERS = {"tok-ana": {"id": 1, "name": "Ana"}}
CONVERSATIONS = {10: {"id": 10, "members": {1, 2}}}


async def get_token(authorization: Annotated[str, Header()]) -> str:
    scheme, _, token = authorization.partition(" ")
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(401, "Bearer token required")
    return token


async def get_current_user(token: Annotated[str, Depends(get_token)]) -> dict:
    user = USERS.get(token)
    if user is None:
        raise HTTPException(401, "Invalid token")
    return user


async def get_conversation_for_member(
    conversation_id: Annotated[int, Path()],
    user: Annotated[dict, Depends(get_current_user)],
) -> dict:
    conv = CONVERSATIONS.get(conversation_id)
    if conv is None or user["id"] not in conv["members"]:
        raise HTTPException(404, "Conversation not found")   # don't reveal it exists
    return conv


@app.post("/conversations/{conversation_id}/messages")
async def send(conv: Annotated[dict, Depends(get_conversation_for_member)],
               user: Annotated[dict, Depends(get_current_user)], body: str) -> dict:
    return {"conversation": conv["id"], "from": user["name"], "body": body}
```
> Python: **`str.partition(sep)`** — splits a string at the first `sep` into `(before, sep, after)`.
>
> Python: **`_`** — a conventional variable name for a value you don't need.
>
> Python: **`dict.get(key)`** — returns the value or `None` if the key is missing (no `KeyError`).

#### Under the hood
- The `Dependant` tree is solved **depth-first, in declaration order**: `get_token` → `get_current_user` → `get_conversation_for_member`, then `get_current_user` again (cache hit), then `body`.
- If any dependency raises (e.g. `HTTPException(401)`), the rest are skipped and the exception goes to the exception handlers. `yield` dependencies that already started still clean up.
- Errors from validating **parameters** across the whole tree are collected together into one 422.

#### Pitfalls
❌ Re-checking membership in every endpoint by hand. ✅ Put the check in one "load and authorise" dependency like `get_conversation_for_member`, and use it everywhere.

❌ Cycles (`a` depends on `b`, `b` on `a`) → infinite recursion at startup. ✅ Pull the shared part into a third dependency.

#### Best practices
- Build small dependencies that each do one thing, and combine them into higher-level ones (`get_token` → `get_current_user` → `get_current_active_user` → `require_role`).
- Make "load resource + check access" dependencies return the resource, and answer 404 for "not found" and "not allowed" alike when hiding existence matters.

#### Interview questions
<details><summary>1. How does FastAPI resolve nested dependencies?</summary>

It builds a dependency tree at startup and, for each request, solves it depth-first: leaf params first, then each dependency once its inputs are ready, caching results so shared dependencies run once.
</details>

<details><summary>2. If two dependencies both depend on `get_db`, how many sessions are created?</summary>

One per request (with the default `use_cache=True`). Both receive the same session object.
</details>

<details><summary>3. What happens if a sub-dependency raises `HTTPException`?</summary>

Resolution stops, the endpoint doesn't run, the exception goes to the exception handlers, and `yield` dependencies already entered run their teardown.
</details>

<details><summary>4. Draw the dependency graph for posting a message.</summary>

`get_settings` and `get_token` → `get_current_user`; `get_current_user` + `get_db` + path `conversation_id` → `get_conversation_for_member`; the endpoint depends on that, `get_current_user` and `get_db`. See the diagram above.
</details>

---

<a id="s5-3"></a>
### 5.3 (Intermediate) Per-request caching of dependencies, `use_cache=False`

#### Concept
In **one request**, FastAPI calls each dependency **once** and reuses the result everywhere it's needed. The cache key is the callable plus its security scopes. It's **per request**: the next request starts with an empty cache. `Depends(dep, use_cache=False)` forces a fresh call at that spot.

| Need | Use |
|---|---|
| The same DB session for all dependencies in a request | Default (`use_cache=True`) |
| A fresh value each time (a new UUID, a separate session for an audit log) | `use_cache=False` |
| A value shared **across** requests (settings, clients) | `@lru_cache` or `app.state`, not DI caching |

#### Code
```python
from typing import Annotated
from uuid import uuid4

from fastapi import Depends, FastAPI

app = FastAPI()
CALLS = {"count": 0}


async def expensive_user_lookup() -> dict:
    CALLS["count"] += 1
    return {"id": 1, "lookup_no": CALLS["count"]}


async def new_trace_id() -> str:
    return uuid4().hex


async def audit(user: Annotated[dict, Depends(expensive_user_lookup)]) -> str:
    return f"audit for {user['id']}"


@app.get("/me")
async def me(
    user: Annotated[dict, Depends(expensive_user_lookup)],
    audit_line: Annotated[str, Depends(audit)],                      # reuses cached user
    trace_a: Annotated[str, Depends(new_trace_id)],
    trace_b: Annotated[str, Depends(new_trace_id, use_cache=False)],  # fresh call
) -> dict:
    return {"user": user, "audit": audit_line,
            "same_trace": trace_a == trace_b, "total_lookups": CALLS["count"]}
# First request: total_lookups == 1, same_trace == False
```
> Python: **`+=`** — adds to a variable in place (`x += 1` means `x = x + 1`).
>
> Python: **`uuid4().hex`** — the UUID as a 32-character hex string with no dashes.

#### Under the hood
`solve_dependencies` keeps a `dependency_cache: dict[(callable, tuple(scopes)), value]` for the request. Before calling a dependency it checks the key; `use_cache=False` skips the check (but the result is still stored). Because the key includes the callable's **identity**, two different closures from the same factory (`require_role("admin")` vs `require_role("mod")`) are cached separately.

#### Pitfalls
❌ Expecting the DI cache to save work across requests (e.g. "settings are read once because of Depends"). ✅ Cross-request caching needs `@lru_cache` / `app.state`.

❌ A factory that builds a **new** closure on every call inside a hot path, e.g. `Depends(make_dep())` inside a loop that registers routes. Each closure is a different cache key. Usually harmless, but it can cause double work when you expected sharing. ✅ Build parameterised dependencies once and reuse the object.

#### Best practices
- Rely on caching for sessions and current-user lookups.
- Use `use_cache=False` only when you really need a separate value.

#### Interview questions
<details><summary>1. Are dependencies cached? For how long?</summary>

Yes, per request: within one request each dependency (keyed by callable + scopes) runs once and its result is reused. The cache is thrown away after the request.
</details>

<details><summary>2. When would you use `use_cache=False`?</summary>

When each use needs its own value: a separate DB session (e.g. for an audit log that must commit even if the main one rolls back), a fresh ID, or a dependency with side effects that must happen each time.
</details>

<details><summary>3. How do you cache something across requests?</summary>

Not with DI caching. Use `@lru_cache` on a provider function (settings), store it on `app.state` in lifespan (clients, pools), or use an external cache.
</details>

<details><summary>4. Are `require_role("admin")` and `require_role("admin")` (called twice) cached together?</summary>

Only if they're the same object. Each call to the factory makes a new callable with a different identity, so they're separate cache entries. Create it once (`AdminOnly = Depends(require_role("admin"))`) and reuse it.
</details>

---

<a id="s5-4"></a>
### 5.4 (Advanced) `yield` dependencies: setup/teardown, exception handling, execution order

#### Concept
A dependency with `yield` works like a context manager around the request:
- Code **before** `yield` runs during dependency resolution (setup).
- The **yielded value** is injected.
- Code **after** `yield` runs after the endpoint (teardown).
- If the endpoint (or a later dependency) raises, the exception is **thrown into the dependency at `yield`**. You can `try/except/finally` around it to roll back, then **re-raise**.

Order: setup in resolution order; teardown in **reverse** order (last in, first out).

#### Code
```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()


class FakeSession:
    def __init__(self) -> None:
        self.log: list[str] = []
    async def commit(self) -> None: print("commit")
    async def rollback(self) -> None: print("rollback")
    async def close(self) -> None: print("close")


async def get_db() -> AsyncIterator[FakeSession]:
    session = FakeSession()
    print("db: open")
    try:
        yield session
        await session.commit()          # only if no exception
    except Exception:
        await session.rollback()
        raise                           # ALWAYS re-raise
    finally:
        await session.close()           # always runs


async def get_audit(db: Annotated[FakeSession, Depends(get_db)]) -> AsyncIterator[list[str]]:
    print("audit: start")
    yield db.log
    print("audit: flush", db.log)       # runs BEFORE get_db's teardown (reverse order)


@app.post("/messages")
async def send(body: str, audit: Annotated[list[str], Depends(get_audit)]) -> dict:
    if body == "boom":
        raise HTTPException(400, "bad message")   # → audit (skipped flush), rollback, close
    audit.append(f"sent {body}")
    return {"ok": True}
# Success prints: db: open, audit: start, audit: flush [...], commit, close
```
> Python: **`finally`** — a block that always runs after `try`, whether or not an exception happened.
>
> Python: **bare `raise`** — inside `except`, re-raises the exception currently being handled.
>
> Python: **`Exception`** — the base class of almost all built-in and user exceptions; `except Exception` catches them all.

In the error case `get_audit`'s "flush" line doesn't run, because the exception is raised at its `yield` and it has no `try`.

#### Under the hood
- FastAPI wraps each generator dependency with `contextlib.asynccontextmanager` (or `contextmanager`, run in a thread for `def` dependencies) and enters it on an `AsyncExitStack` that belongs to the request. Exiting the stack runs the teardowns in LIFO order and passes any exception into each generator.
- **When** the stack is closed has changed across versions (see 1.3). Current default (`Depends(scope="request")`): after the response has been sent. `Depends(dep, scope="function")` (0.121+): right after the endpoint returns, before the response. `Depends(dep, scope="lifespan")` (recent): setup once at app startup, teardown at shutdown, value shared by every request (used for pools and clients, 9.1). A plain `return` from the endpoint with a commit in teardown means: with the default scope, the client may already have the 201 before your commit runs and fails. For writes, **commit inside the endpoint/service, or use `scope="function"`**, so a failed commit becomes an error response.
- Since 0.110, if you catch an exception and **don't** re-raise, the client still gets a 500, but nothing is logged. Hence "always re-raise".

#### Pitfalls
❌ Swallowing the exception:
```python
async def get_db():
    session = Session()
    try:
        yield session
    except Exception:
        await session.rollback()        # no raise → 500 with no traceback in logs
```
✅ `raise` after rollback.

❌ Relying on teardown commit to report errors to the client. ✅ Commit explicitly in the request (or `scope="function"`), so a failed commit raises before the response is built.

❌ Using a yield-dependency's session inside a `BackgroundTasks` task. With the default scope it happens to still be open (background tasks run before the teardown), but it breaks with `scope="function"` and the request's transaction state leaks into the task. ✅ Open a new session in the task.

❌ Raising `HTTPException` **after** `yield` on a successful request, expecting it to change the response. The response is already decided (and may be sent). ✅ Raise before `yield`, or in the endpoint.

#### Best practices
- `try / yield / except: rollback; raise / finally: close` is the standard DB pattern.
- Keep teardown fast and safe; it shouldn't raise.
- For resources that live as long as the app (pools, clients), use `lifespan` (9.1), not yield dependencies.

#### Interview questions
<details><summary>1. How does a `yield` dependency work?</summary>

FastAPI runs the code up to `yield` during resolution, injects the yielded value, and runs the code after `yield` once the request is done (in LIFO order among yield dependencies). Exceptions from the endpoint are raised at the `yield`.
</details>

<details><summary>2. In what order do teardowns run?</summary>

The reverse of setup. A dependency that depends on another tears down first, so its resources are still available during teardown.
</details>

<details><summary>3. What happens if you catch an exception in a yield dependency and don't re-raise?</summary>

Since FastAPI 0.110, the client still gets a 500, but FastAPI can't log the original error, so you lose the traceback. Always re-raise (or raise a different exception).
</details>

<details><summary>4. Can you use the DB session from a yield dependency in a background task?</summary>

Don't. In current FastAPI with the default `scope="request"`, background tasks run after the response but **before** the yield-dependency teardown, so the session is technically still open. But that depends on the version (0.106–0.117 closed it before the response) and on the scope (`"function"` closes it before), the task inherits the request's transaction state, and a pooled connection stays busy. Background tasks should open their own session.
</details>

<details><summary>5. Where should a write be committed: in teardown or in the endpoint?</summary>

Preferably explicitly in the endpoint/service (or with `Depends(..., scope="function")`), so a commit failure becomes an error response. With the default scope, teardown may run after the response has gone out, so the client could see success for a failed commit.
</details>

<details><summary>6. What does `Depends(dep, scope="function")` change?</summary>

(FastAPI 0.121+) The dependency's exit code runs right after the endpoint function returns, before the response is sent. The default `scope="request"` runs it after the response is sent. A third option, `scope="lifespan"`, runs the dependency once per application (startup to shutdown) and shares its value across requests.
</details>

---

<a id="s5-5"></a>
### 5.5 (Intermediate) Class-based and callable dependencies (`__call__`), parameterised dependencies

#### Concept
Any callable works as a dependency:

| Form | How FastAPI calls it | Use for |
|---|---|---|
| Function | `fn(**params)` | Most dependencies |
| **Class** | `Cls(**params)`: `__init__` params become request params; you get an instance | Grouping params into a typed object (pagination, filters) |
| **Instance with `__call__`** | `obj(**params)`: `__call__` params are request params; `__init__` args are your configuration | **Parameterised** dependencies: `RequireRole("admin")`, `RateLimit(10)` |
| **Factory returning a closure** | `make_dep(config)` returns a function | Parameterised dependencies, function style |

#### Code
```python
from dataclasses import dataclass
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Query

app = FastAPI()


@dataclass
class MessageFilters:                                # class dependency: fields → query params
    q: Annotated[str | None, Query(max_length=50)] = None
    unread_only: bool = False
    limit: Annotated[int, Query(ge=1, le=100)] = 20


class RequireRole:                                   # callable instance: configured once
    def __init__(self, *roles: str) -> None:
        self.roles = set(roles)

    async def __call__(self, x_role: Annotated[str, Header()]) -> str:
        if x_role not in self.roles:
            raise HTTPException(403, f"Requires one of {sorted(self.roles)}")
        return x_role


def max_body_length(limit: int):                     # factory → closure
    async def check(body: Annotated[str, Query()]) -> str:
        if len(body) > limit:
            raise HTTPException(422, f"Body longer than {limit}")
        return body
    return check


admin_or_mod = RequireRole("admin", "moderator")     # build once, reuse (same cache key)


@app.get("/messages")
async def search(filters: Annotated[MessageFilters, Depends()]) -> MessageFilters:
    return filters


@app.delete("/messages/{message_id}", dependencies=[Depends(admin_or_mod)])
async def delete(message_id: int) -> dict:
    return {"deleted": message_id}


@app.post("/broadcasts")
async def broadcast(body: Annotated[str, Depends(max_body_length(280))],
                    role: Annotated[str, Depends(RequireRole("admin"))]) -> dict:
    return {"body": body, "by": role}
```
> Python: **`@dataclass`** — generates `__init__`, `__repr__` and `__eq__` for a class from its annotated fields.
>
> Python: **`__call__`** — the method that runs when you call an instance like a function: `obj(...)`.
>
> Python: **`*roles`** — collects any number of positional arguments into a tuple.
>
> Python: **closure** — an inner function that remembers variables from the function that created it (`limit` here).
>
> Python: **`sorted(x)`** — returns a new sorted list of the items.

#### Under the hood
- For a class, FastAPI inspects `__init__` (dataclasses generate one). For an instance, `inspect.signature(obj)` returns the `__call__` signature minus `self`, which is why only `x_role` becomes a request param.
- `Depends()` with no argument plus a class type hint = "use the class itself".

#### Pitfalls
❌ `Depends(RequireRole)` (the class, not an instance) → FastAPI tries to fill `*roles` from the request. ✅ `Depends(RequireRole("admin"))`.

❌ Mutable state on a callable instance shared across requests (`self.count += 1`) → a race, and wrong with several workers. ✅ Keep instances as read-only config; put state in Redis or the DB.

#### Best practices
- Use classes or dataclasses to group related query params into one typed object.
- Use callable instances for configurable checks (roles, quotas, feature flags).
- Create parameterised instances once at module level and reuse them.

#### Interview questions
<details><summary>1. How do you make a dependency that takes configuration, like `require_role("admin")`?</summary>

A class whose `__init__` takes the configuration and whose `__call__` takes the request params (`Depends(RequireRole("admin"))`), or a factory function that returns a closure.
</details>

<details><summary>2. What happens when you pass a class to `Depends`?</summary>

FastAPI treats `__init__`'s params as request params, calls the class and injects the instance. Handy for grouping query params.
</details>

<details><summary>3. Which signature does FastAPI inspect for a callable instance?</summary>

`__call__` (without `self`). `__init__` was already called by you with your configuration.
</details>

<details><summary>4. Why is mutable state on a dependency instance dangerous?</summary>

The instance is shared by all requests at the same time and isn't shared across worker processes, so counters or caches on it race and are inconsistent. Use external storage.
</details>

---

<a id="s5-6"></a>
### 5.6 (Intermediate) Path-operation, router-level and app-level dependencies

#### Concept
When you need a dependency's **side effect** (check auth, enforce a rate limit, verify a signature) but not its **value**, attach it with `dependencies=[...]` instead of a parameter:

| Level | Where | Runs for |
|---|---|---|
| App | `FastAPI(dependencies=[...])` | Every route |
| Router | `APIRouter(dependencies=[...])` or `include_router(r, dependencies=[...])` | Every route in the router |
| Path operation | `@app.get(..., dependencies=[...])` | That route |
| Parameter | `x: Annotated[T, Depends(dep)]` | That route; value injected |

Order: app → router (outer → inner) → decorator → parameters. Return values from `dependencies=[...]` are thrown away. They still use the same cache, so a parameter depending on the same callable won't run it again.

#### Code
```python
from typing import Annotated

from fastapi import APIRouter, Depends, FastAPI, Header, HTTPException


async def log_request(x_request_id: Annotated[str | None, Header()] = None) -> None:
    print("request id:", x_request_id)


async def verify_token(authorization: Annotated[str, Header()]) -> str:
    if authorization != "Bearer good":
        raise HTTPException(401, "Unauthorized")
    return "user-1"


async def verify_admin(x_admin: Annotated[bool, Header()] = False) -> None:
    if not x_admin:
        raise HTTPException(403, "Admins only")


app = FastAPI(dependencies=[Depends(log_request)])               # every route

templates = APIRouter(prefix="/templates", tags=["templates"],
                      dependencies=[Depends(verify_token)])      # every template route


@templates.get("")
async def list_templates() -> list[str]:
    return ["welcome"]


@templates.delete("/{tid}", dependencies=[Depends(verify_admin)])  # plus admin check
async def delete_template(tid: int,
                          user: Annotated[str, Depends(verify_token)]) -> dict:  # cached
    return {"deleted": tid, "by": user}

app.include_router(templates)
```

#### Under the hood
`include_router` and the decorators add these dependencies to the front of each route's `Dependant.dependencies` list, so they're solved first. Their params (headers, security schemes) appear in each route's docs.

#### Pitfalls
❌ An app-level auth dependency that also protects `/health` and `/docs` → your health checks fail. ✅ Put auth on the routers that need it, not on the app.

❌ Expecting a value from `dependencies=[...]`. ✅ Use a parameter if you need the value (it's cached, so no double work).

#### Best practices
- Router-level auth for protected route groups; app-level only for things that truly apply everywhere (request logging, global rate limits).
- Use decorator `dependencies=` for checks that return nothing (`verify_admin`, `verify_signature`).

#### Interview questions
<details><summary>1. How do you apply auth to all routes of one router?</summary>

`APIRouter(dependencies=[Depends(verify_token)])`, or `app.include_router(router, dependencies=[...])`.
</details>

<details><summary>2. What's the difference between `dependencies=[Depends(x)]` and a parameter `Depends(x)`?</summary>

Both run `x`. The decorator form throws away its return value and is for side effects; the parameter form injects the value.
</details>

<details><summary>3. In what order do app, router and route dependencies run?</summary>

App → router (outer to inner) → path-operation decorator → parameter dependencies (in signature order).
</details>

<details><summary>4. If a router dependency and a parameter both use `verify_token`, does it run twice?</summary>

No. Same callable, same request → cached, runs once.
</details>

---

<a id="s5-7"></a>
### 5.7 (Advanced) `Security()` vs `Depends()`, scopes

#### Concept
`Security(dep, scopes=[...])` is `Depends` plus **OAuth2 scopes**. Two things change:
1. The required scopes are **added up along the dependency path** and given to any dependency that declares a `SecurityScopes` parameter, which can check the token has them.
2. OpenAPI marks the route as needing those scopes for the security scheme (shown in Swagger's Authorize dialog).

| | `Depends` | `Security` |
|---|---|---|
| Runs a dependency | ✅ | ✅ |
| Takes `scopes=` | ❌ | ✅ |
| Fills `SecurityScopes` | Passes along scopes from callers | Adds its own scopes |
| Cache key | callable | callable + scopes |
| Use for | Everything | Scope-based authorisation |

Security **schemes** (`OAuth2PasswordBearer`, `HTTPBearer`, `APIKeyHeader`) work with either; they're what shows the Authorize button.

#### Code
```python
from typing import Annotated

from fastapi import FastAPI, HTTPException, Security
from fastapi.security import OAuth2PasswordBearer, SecurityScopes

oauth2 = OAuth2PasswordBearer(
    tokenUrl="/auth/token",
    scopes={"messages:read": "Read messages", "messages:write": "Send messages"},
)
TOKENS = {"read-only": ["messages:read"], "full": ["messages:read", "messages:write"]}
app = FastAPI()


async def get_current_user(security_scopes: SecurityScopes,
                           token: Annotated[str, Security(oauth2)]) -> dict:
    granted = TOKENS.get(token)
    if granted is None:
        raise HTTPException(401, "Invalid token",
                            headers={"WWW-Authenticate": "Bearer"})
    missing = [s for s in security_scopes.scopes if s not in granted]
    if missing:
        raise HTTPException(403, f"Missing scopes: {missing}",
                            headers={"WWW-Authenticate": f'Bearer scope="{security_scopes.scope_str}"'})
    return {"token": token, "scopes": granted}


@app.get("/messages")
async def read(user: Annotated[dict, Security(get_current_user, scopes=["messages:read"])]) -> dict:
    return {"ok": True, "user": user}


@app.post("/messages")
async def write(user: Annotated[dict, Security(get_current_user, scopes=["messages:write"])]) -> dict:
    return {"sent": True}
```
Full JWT version in 8.4.

#### Under the hood
- `Security` is a subclass of `Depends` with a `scopes` attribute. While building the `Dependant`, FastAPI joins parent scopes with child scopes and stores them on each sub-dependant. `SecurityScopes` is filled from that list.
- Security-scheme dependencies (subclasses of `SecurityBase`) are collected into the route's `security` requirements in OpenAPI.

#### Pitfalls
❌ `Depends(get_current_user, scopes=[...])` → `TypeError` (Depends has no scopes). ✅ `Security(...)`.

❌ Declaring scopes but never checking them in `get_current_user`. Scopes do nothing by themselves. ✅ Compare `security_scopes.scopes` with the token's scopes.

#### Best practices
- Use `Security` + `SecurityScopes` for OAuth2 scopes; use plain `Depends` + role checks for simpler role-based access (8.4).
- Return 401 for "who are you?" and 403 for "you can't do this".

#### Interview questions
<details><summary>1. What's the difference between `Security()` and `Depends()`?</summary>

`Security` is `Depends` plus `scopes`. Scopes add up along the dependency path and are given to `SecurityScopes` parameters, and they're added to the OpenAPI security requirements. Otherwise they behave the same.
</details>

<details><summary>2. How does a dependency know which scopes the endpoint needs?</summary>

It declares a `security_scopes: SecurityScopes` param; FastAPI fills `security_scopes.scopes` with all scopes required along the path to that dependency.
</details>

<details><summary>3. Are `Security(dep, scopes=["a"])` and `Security(dep, scopes=["b"])` cached together?</summary>

No. The cache key includes the scopes, so they're resolved separately.
</details>

<details><summary>4. Do scopes enforce anything automatically?</summary>

No. FastAPI only passes them along and documents them. Your dependency must check the token's scopes and raise 403.
</details>

---

<a id="s5-8"></a>
### 5.8 (Intermediate) Overriding dependencies (`app.dependency_overrides`) for tests and environments

#### Concept
`app.dependency_overrides` is a dict `{original_callable: replacement_callable}`. When FastAPI resolves a dependency, it checks this dict first. The replacement's own signature is used, so it can have different (or no) params. Use it for:
- Tests: fake users, a test DB session, a stubbed payment client.
- Local or dev setups: skip real auth, use fake external services.

#### Code
```python
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from fastapi.testclient import TestClient

app = FastAPI()


async def get_current_user() -> dict:
    raise HTTPException(401, "Not authenticated")       # real auth would go here


class SmsGateway:
    async def send(self, to: str, text: str) -> str:
        raise RuntimeError("would call the real SMS provider")

def get_sms() -> SmsGateway:
    return SmsGateway()


@app.post("/messages/sms")
async def send_sms(to: str, text: str,
                   user: Annotated[dict, Depends(get_current_user)],
                   sms: Annotated[SmsGateway, Depends(get_sms)]) -> dict:
    return {"id": await sms.send(to, text), "by": user["id"]}


# ---- in tests ----
class FakeSms(SmsGateway):
    async def send(self, to: str, text: str) -> str:
        return "fake-123"


def test_send_sms() -> None:
    app.dependency_overrides[get_current_user] = lambda: {"id": 42}
    app.dependency_overrides[get_sms] = FakeSms
    try:
        r = TestClient(app).post("/messages/sms", params={"to": "+100", "text": "hi"})
        assert r.json() == {"id": "fake-123", "by": 42}
    finally:
        app.dependency_overrides.clear()
```
> Python: **`RuntimeError`** — a general built-in exception for errors that don't fit another category.
>
> Python: **method overriding** — a subclass defines a method with the same name to replace the parent's behaviour.

#### Under the hood
In `solve_dependencies`, for each sub-dependant FastAPI checks `dependency_overrides_provider.dependency_overrides.get(original)`. If found, it builds a new `Dependant` from the **override's** signature and resolves that. Lookup is by the original callable's identity, so you must override the exact object used in `Depends(...)`.

#### Pitfalls
❌ Overriding a different object: `Depends(RequireRole("admin"))` creates a new instance at each use, so you can't target it. ✅ Create it once (`admin_only = RequireRole("admin")`), use `Depends(admin_only)`, override `admin_only`.

❌ Forgetting to clear overrides → they leak into the next tests. ✅ `finally: app.dependency_overrides.clear()` or a pytest fixture (Part 11).

❌ Overriding settings by setting env vars after `get_settings` was cached. ✅ Override `get_settings`, or call `get_settings.cache_clear()`.

#### Best practices
- Make every external integration (DB, SMS, email, payment, HTTP clients) a dependency so it can be overridden.
- Manage overrides in fixtures, not by hand in each test.

#### Interview questions
<details><summary>1. How do you replace a dependency in tests?</summary>

`app.dependency_overrides[original] = replacement`, then clear it after the test (usually in a fixture).
</details>

<details><summary>2. Does the override need the same signature as the original?</summary>

No. FastAPI inspects the override's own signature, so it can take different or no params.
</details>

<details><summary>3. Why might an override not take effect?</summary>

The key must be the exact callable used in `Depends(...)`. Inline-created instances (`Depends(RequireRole("admin"))`) or a different import of a wrapper won't match.
</details>

<details><summary>4. Can overrides be used outside tests?</summary>

Yes, e.g. replacing real auth or external clients with fakes in a local dev setup, decided at startup from settings.
</details>

---

<a id="s5-9"></a>
### 5.9 (Intermediate) Common DI patterns: `get_db`, `get_current_user`, `require_role("admin")`, pagination, settings

#### Concept
These five patterns cover most real apps. Here they are in one `deps.py`, ready to use (the full DB and JWT versions are in Parts 7 and 8).

#### Code
```python
# app/api/deps.py
from collections.abc import AsyncIterator, Callable, Coroutine
from dataclasses import dataclass
from functools import lru_cache
from typing import Annotated, Any

from fastapi import Depends, Header, HTTPException, Query, status
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    api_name: str = "Messaging API"
    max_page_size: int = 100

@lru_cache
def get_settings() -> Settings:                                  # 1. settings
    return Settings()
SettingsDep = Annotated[Settings, Depends(get_settings)]


async def get_db() -> AsyncIterator[dict]:                       # 2. session per request
    session = {"open": True}                                     # real: async_sessionmaker()
    try:
        yield session
    finally:
        session["open"] = False
DbSession = Annotated[dict, Depends(get_db)]


@dataclass
class User:
    id: int
    role: str
    is_active: bool = True

async def get_current_user(db: DbSession, x_user: Annotated[int, Header()]) -> User:  # 3.
    if x_user <= 0:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Not authenticated")
    return User(id=x_user, role="admin" if x_user == 1 else "member")
CurrentUser = Annotated[User, Depends(get_current_user)]


def require_role(*roles: str) -> Callable[..., Coroutine[Any, Any, User]]:  # 4. roles
    async def checker(user: CurrentUser) -> User:
        if user.role not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient role")
        return user
    return checker
AdminUser = Annotated[User, Depends(require_role("admin"))]


@dataclass
class PageParams:                                                # 5. pagination
    limit: Annotated[int, Query(ge=1, le=100)] = 20
    offset: Annotated[int, Query(ge=0)] = 0
Pagination = Annotated[PageParams, Depends()]
```
> Python: **`Callable[..., R]`** — the type of any callable that returns `R`, whatever its arguments.
>
> Python: **`Coroutine[Any, Any, R]`** — the type of the object an `async def` function returns when called; awaiting it gives `R`.
>
> Python: **`Any`** — a type hint meaning "any type; don't check".

```python
# main.py — uses the aliases from app/api/deps.py
from fastapi import FastAPI

from app.api.deps import AdminUser, CurrentUser, DbSession, Pagination, SettingsDep

app = FastAPI()


@app.get("/conversations")
async def list_conversations(user: CurrentUser, db: DbSession, page: Pagination,
                             settings: SettingsDep) -> dict:
    return {"user": user.id, "db_open": db["open"], "limit": page.limit, "api": settings.api_name}


@app.delete("/templates/{tid}")
async def delete_template(tid: int, admin: AdminUser) -> dict:
    return {"deleted": tid, "by": admin.id}
```

#### Under the hood
`AdminUser` is built once at import, so its `require_role("admin")` closure is one object: one cache key, and it can be overridden in tests as `app.dependency_overrides[AdminUser.__metadata__[0].dependency]` (or, more simply, override `get_current_user` to return an admin).

#### Pitfalls
❌ Each route writing `Depends(require_role("admin"))` inline → many distinct closures, which can't be overridden as one. ✅ One `AdminUser` alias.

❌ `get_current_user` that opens its own DB session (not `Depends(get_db)`) → two sessions per request. ✅ Depend on `get_db` so the cached session is shared.

#### Best practices
- One `deps.py` with `Annotated` aliases: `SettingsDep`, `DbSession`, `CurrentUser`, `AdminUser`, `Pagination`.
- Stack checks: `get_current_user` → `get_current_active_user` → `require_role`.
- Keep dependencies thin; heavy logic goes in services.

#### Interview questions
<details><summary>1. Write a `require_role` dependency.</summary>

A factory `require_role(*roles)` that returns `async def checker(user: CurrentUser)`, which raises 403 if `user.role not in roles` and returns the user. Use it as `Depends(require_role("admin"))`, ideally through a module-level alias.
</details>

<details><summary>2. How would you share pagination across 20 list endpoints?</summary>

A dataclass or class dependency (`PageParams` with `Query` limits) and an alias `Pagination = Annotated[PageParams, Depends()]`. Each endpoint takes `page: Pagination`.
</details>

<details><summary>3. Why should `get_current_user` depend on `get_db` instead of opening a session?</summary>

So the per-request cached session is shared by the user lookup and the endpoint: one connection, one transaction, and test overrides of `get_db` apply everywhere.
</details>

<details><summary>4. How do settings get into endpoints without globals?</summary>

`@lru_cache def get_settings()` plus `SettingsDep = Annotated[Settings, Depends(get_settings)]`: read once, injectable, overridable.
</details>

<details><summary>5. What goes in a dependency vs a service?</summary>

Dependencies get request-scoped inputs ready (session, user, params, permissions). Services hold business logic and receive those inputs as plain arguments, with no FastAPI types.
</details>

---

### ✅ You can now…
- [ ] Explain how FastAPI builds and solves the dependency graph.
- [ ] Draw a sub-dependency graph and explain per-request caching and `use_cache=False`.
- [ ] Write `yield` dependencies with correct rollback and re-raise, and explain teardown timing and `scope`.
- [ ] Write class-based and parameterised (`__call__`/factory) dependencies.
- [ ] Attach dependencies at app, router and route level.
- [ ] Use `Security` with scopes and explain how it differs from `Depends`.
- [ ] Override dependencies for tests.
- [ ] Write the standard `deps.py` with settings, DB, current user, roles and pagination.

---

<a id="part-6"></a>
## Part 6 — Errors & validation

A good API fails in a predictable way: the right status code, the same JSON shape every time, and no stack traces leaked. This Part builds the error handling the capstone uses.

<a id="s6-1"></a>
### 6.1 (Basic) `HTTPException`, custom headers on errors

#### Concept
`raise HTTPException(status_code, detail, headers)` stops the request and returns an error response: `{"detail": ...}` with that status. You **raise** it, not return it, so it works from deep inside dependencies and helper functions too. `detail` can be any JSON-serialisable value (a string, dict or list). `headers` adds response headers, e.g. `WWW-Authenticate` for 401 or `Retry-After` for 429.

#### Code
```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()
MESSAGES = {1: {"id": 1, "body": "hi", "author_id": 7}}


def get_message_or_404(message_id: int) -> dict:
    message = MESSAGES.get(message_id)
    if message is None:
        raise HTTPException(status.HTTP_404_NOT_FOUND, detail="Message not found")
    return message


@app.patch("/messages/{message_id}")
async def edit_message(message_id: int, body: str, user_id: int) -> dict:
    message = get_message_or_404(message_id)          # raising from a helper works
    if message["author_id"] != user_id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail={"code": "not_author", "message": "Only the author can edit"},
        )
    if len(body) > 2000:
        raise HTTPException(status.HTTP_429_TOO_MANY_REQUESTS, detail="Slow down",
                            headers={"Retry-After": "30"})
    message["body"] = body
    return message
```

#### Under the hood
`HTTPException` is caught by Starlette's `ExceptionMiddleware`, which looks up a handler by status code first, then by exception class (walking the class hierarchy). FastAPI's default handler returns `JSONResponse({"detail": exc.detail}, status_code=exc.status_code, headers=exc.headers)`. For status codes that can't have a body (204, 304), it returns an empty `Response`.

#### Pitfalls
❌ `return HTTPException(404)` → returned as data with a 200 status (or a serialisation error). ✅ `raise`.

❌ Catching `Exception` around code that raises `HTTPException` → you swallow your own 404:
```python
try:
    message = get_message_or_404(message_id)
except Exception:
    message = None
```
✅ Catch only the specific exceptions you expect.

❌ 401 without `WWW-Authenticate`. ✅ `headers={"WWW-Authenticate": "Bearer"}` (the `fastapi.security` classes do this for you).

#### Best practices
- 400 for bad input your schema can't express, 401 for not authenticated, 403 for not allowed, 404 for not found (or hidden), 409 for conflicts, 422 for schema validation (automatic), 429 for rate limits.
- Use a machine-readable `code` plus a human `message` in `detail` (or better, a global error format, 6.3).

#### Interview questions
<details><summary>1. Why do you `raise` `HTTPException` instead of returning it?</summary>

Raising stops execution wherever you are (endpoint, dependency, helper) and the exception handler turns it into a response. Returning it would just make it the response data.
</details>

<details><summary>2. Can `detail` be a dict?</summary>

Yes, any JSON-serialisable value: it's put under the `"detail"` key.
</details>

<details><summary>3. How do you add headers to an error?</summary>

`HTTPException(..., headers={"WWW-Authenticate": "Bearer"})`. The default handler copies them onto the response.
</details>

<details><summary>4. 401 vs 403?</summary>

401: not authenticated (missing or invalid credentials; include `WWW-Authenticate`). 403: authenticated but not allowed.
</details>

---

<a id="s6-2"></a>
### 6.2 (Intermediate) Custom exception classes + `@app.exception_handler`

#### Concept
Define your own exception classes for situations in your domain and register a handler that turns each into a response. Endpoints and services just `raise ConversationNotFound(id)`. The HTTP mapping lives in one place.

`@app.exception_handler(ExcClass)` (or `app.add_exception_handler(ExcClass, fn)`) registers `async def handler(request, exc) -> Response`. Handlers match by class, including subclasses: the most specific registered class wins.

#### Code
```python
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse


class ConversationNotFound(Exception):
    def __init__(self, conversation_id: int) -> None:
        super().__init__(f"Conversation {conversation_id} not found")
        self.conversation_id = conversation_id


class MessageTooLong(Exception):
    def __init__(self, length: int, limit: int) -> None:
        super().__init__(f"Message has {length} chars; limit is {limit}")
        self.length, self.limit = length, limit


app = FastAPI()


@app.exception_handler(ConversationNotFound)
async def conversation_not_found(request: Request, exc: ConversationNotFound) -> JSONResponse:
    return JSONResponse(status_code=status.HTTP_404_NOT_FOUND,
                        content={"error": {"code": "conversation_not_found",
                                           "message": str(exc), "path": request.url.path}})


@app.exception_handler(MessageTooLong)
async def message_too_long(request: Request, exc: MessageTooLong) -> JSONResponse:
    return JSONResponse(status_code=422,
                        content={"error": {"code": "message_too_long", "message": str(exc),
                                           "limit": exc.limit}})


@app.post("/conversations/{cid}/messages")
async def send(cid: int, body: str) -> dict:
    if cid != 1:
        raise ConversationNotFound(cid)
    if len(body) > 10:
        raise MessageTooLong(len(body), 10)
    return {"ok": True}
```
> Python: **`super().__init__(...)`** — calls the parent class's `__init__`, here so the exception keeps its message.

#### Under the hood
- FastAPI passes handlers to Starlette's `ExceptionMiddleware` (for most exceptions) or `ServerErrorMiddleware` (for a handler on `Exception` or 500). `ExceptionMiddleware` checks the exception's class hierarchy (`type(exc).__mro__`) against registered handlers.
- A handler for plain `Exception` is used by `ServerErrorMiddleware`, the outermost layer. It runs **outside** your user middleware, and the error is still re-raised afterwards so the server logs it.
- Handlers can be sync or async; returning anything other than a `Response` is an error.

#### Pitfalls
❌ Registering a handler for `Exception` and expecting your middleware (e.g. CORS) to add headers to the 500 → it runs outside them, so browsers may report a CORS error instead of the 500. ✅ Know this; catch expected errors with specific handlers.

❌ Handlers that raise → the client gets a bare 500. ✅ Keep handlers simple and safe.

❌ Exception classes without useful attributes → handlers end up parsing message strings. ✅ Store the data on the exception (`self.limit`).

#### Best practices
- One exception class per domain situation; keep HTTP knowledge in handlers.
- Register handlers in `create_app()` (or in a `register_exception_handlers(app)` function).
- Log 5xx in the handler; don't log expected 4xx at error level.

#### Interview questions
<details><summary>1. How do you register a custom exception handler?</summary>

`@app.exception_handler(MyError)` on an `async def handler(request: Request, exc: MyError) -> Response`, or `app.add_exception_handler(MyError, handler)`.
</details>

<details><summary>2. If you register handlers for both `DomainError` and its subclass `NotFound`, which runs for `NotFound`?</summary>

The `NotFound` handler. Starlette walks the exception's MRO and uses the most specific registered class.
</details>

<details><summary>3. Where does a handler for `Exception` run?</summary>

In `ServerErrorMiddleware`, the outermost layer, so after your middleware has been bypassed. The exception is still re-raised for server logging.
</details>

<details><summary>4. Why use custom exceptions instead of raising `HTTPException` everywhere?</summary>

Services stay free of HTTP, raise points read naturally, the mapping to status codes and error formats is in one place, and other entry points (workers, CLIs) can reuse the same exceptions.
</details>

---

<a id="s6-3"></a>
### 6.3 (Intermediate) Overriding `RequestValidationError` and returning a consistent error format

#### Concept
FastAPI's default 422 body looks like this:
```json
{"detail": [{"type": "missing", "loc": ["body", "body"], "msg": "Field required", "input": {...}}]}
```
It's useful but different from your other errors, and it **echoes the input** (which might contain passwords). Most production APIs override it so every error, whether validation, HTTP or domain, has **one shape**:
```json
{"error": {"code": "validation_error", "message": "...", "details": [{"field": "body.email", "message": "..."}]}}
```
Override three handlers: `RequestValidationError`, `StarletteHTTPException` (catches routing 404s and 405s as well as your `HTTPException`s) and your domain base class.

#### Code
```python
from fastapi import FastAPI, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, EmailStr
from starlette.exceptions import HTTPException as StarletteHTTPException


def error_body(code: str, message: str, details: list[dict] | None = None) -> dict:
    return {"error": {"code": code, "message": message, "details": details or []}}


app = FastAPI()


@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError) -> JSONResponse:
    details = [{"field": ".".join(str(p) for p in err["loc"]),       # e.g. "body.email"
                "message": err["msg"], "type": err["type"]}
               for err in exc.errors()]                               # note: no "input" echoed
    return JSONResponse(status_code=422,
                        content=error_body("validation_error", "Invalid request", details))


@app.exception_handler(StarletteHTTPException)
async def http_handler(request: Request, exc: StarletteHTTPException) -> JSONResponse:
    code = {404: "not_found", 405: "method_not_allowed", 401: "unauthorized",
            403: "forbidden"}.get(exc.status_code, "http_error")
    message = exc.detail if isinstance(exc.detail, str) else "Request failed"
    return JSONResponse(status_code=exc.status_code, headers=exc.headers,
                        content=error_body(code, message))


class UserCreate(BaseModel):
    email: EmailStr
    password: str


@app.post("/users")
async def create_user(user: UserCreate) -> dict:
    return {"email": user.email}
# POST /users {"email": "x"} → 422 {"error": {"code": "validation_error", ..., "details":
#   [{"field": "body.email", ...}, {"field": "body.password", "type": "missing", ...}]}}
```
> Python: **`str.join(iterable)`** — joins strings with the separator in between (`".".join(["body","email"])` → `"body.email"`).
>
> Python: **`x or default`** — returns `x` if it's truthy, otherwise `default`.

(Starlette 0.48 renamed `status.HTTP_422_UNPROCESSABLE_ENTITY` to `HTTP_422_UNPROCESSABLE_CONTENT`, following RFC 9110; the old name still works but warns. These examples use the plain number `422` so they run on any version.)

To keep FastAPI's default behaviour but add logging, call its handler: `from fastapi.exception_handlers import request_validation_exception_handler` and `return await request_validation_exception_handler(request, exc)`.

#### Under the hood
- `RequestValidationError.errors()` returns Pydantic v2 error dicts (`type`, `loc`, `msg`, `input`, `ctx`, `url`). `loc` starts with the source: `"body"`, `"query"`, `"path"`, `"header"`, `"cookie"`.
- FastAPI registers its default handlers for `HTTPException` and `RequestValidationError` at startup; registering your own for the same class replaces them.
- Routing 404/405 are raised as **Starlette's** `HTTPException`, so a handler for FastAPI's subclass alone won't catch them (6.4).

#### Pitfalls
❌ Echoing `err["input"]` → passwords and tokens end up in responses and logs. ✅ Leave out `input` (or redact it).

❌ Overriding only `fastapi.HTTPException` → unknown-route 404s still use the old `{"detail": ...}` format. ✅ Register on `starlette.exceptions.HTTPException`.

❌ Returning `exc.errors()` straight through `JSONResponse` → can fail if `ctx` contains a non-serialisable exception object. ✅ Build your own dicts, or wrap in `jsonable_encoder`.

#### Best practices
- One error envelope for the whole API, documented as a schema and added to `responses=` on routers.
- Keep `field` paths in dot or JSON-pointer form for frontends.
- Treat changes to the error format as breaking changes.

#### Interview questions
<details><summary>1. How do you change FastAPI's 422 response format?</summary>

Register `@app.exception_handler(RequestValidationError)` and build your own response from `exc.errors()`.
</details>

<details><summary>2. What does `exc.errors()` contain?</summary>

A list of Pydantic error dicts with `type`, `loc` (starting with the source, e.g. `"body"`), `msg`, `input`, and sometimes `ctx` and `url`.
</details>

<details><summary>3. Why might you remove `input` from validation errors?</summary>

It echoes what the client sent, which can include secrets (passwords, tokens) or personal data, into responses and logs.
</details>

<details><summary>4. How do you make 404s for unknown routes use your format?</summary>

Register the handler on `starlette.exceptions.HTTPException`, the base class used by the router, not just `fastapi.HTTPException`.
</details>

<details><summary>5. How do you add logging but keep the default response?</summary>

In your handler, log, then `return await request_validation_exception_handler(request, exc)` from `fastapi.exception_handlers`.
</details>

---

<a id="s6-4"></a>
### 6.4 (Intermediate) Starlette vs FastAPI `HTTPException`

#### Concept
| | `starlette.exceptions.HTTPException` | `fastapi.HTTPException` |
|---|---|---|
| Relationship | Base class | Subclass of Starlette's |
| `detail` | Typed as `str` | `Any` (anything JSON-serialisable) |
| `headers` | Supported (recent Starlette) | Supported |
| Raised by | The router (404 unknown path, 405 wrong method), Starlette internals, Starlette middleware | Your code |
| Default handler | FastAPI's handler is registered for **Starlette's** class, so both get `{"detail": ...}` | Same |

**Rule:** raise `fastapi.HTTPException` in your code; register handlers on `starlette.exceptions.HTTPException` so they catch both.

#### Code
```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

app = FastAPI()


@app.exception_handler(StarletteHTTPException)       # catches router 404/405 AND yours
async def any_http_error(request: Request, exc: StarletteHTTPException) -> JSONResponse:
    source = "app" if isinstance(exc, HTTPException) else "router"
    return JSONResponse({"error": exc.detail, "source": source},
                        status_code=exc.status_code, headers=exc.headers)


@app.get("/templates/{tid}")
async def get_template(tid: int) -> dict:
    raise HTTPException(404, detail={"template_id": tid, "reason": "deleted"})
# GET /templates/1   → {"error": {"template_id": 1, ...}, "source": "app"}
# GET /nope          → {"error": "Not Found", "source": "router"}
# POST /templates/1  → 405 {"error": "Method Not Allowed", "source": "router"}
```

#### Under the hood
FastAPI's `__init__` registers `{StarletteHTTPException: http_exception_handler, RequestValidationError: ..., WebSocketRequestValidationError: ...}`. Because lookup walks the class hierarchy, a handler on the base class catches the subclass too, but **not** the other way round.

#### Pitfalls
❌ `@app.exception_handler(fastapi.HTTPException)` and wondering why `/unknown` returns the default format. ✅ Register on Starlette's class.

#### Best practices
- Import and raise `from fastapi import HTTPException`; handle `StarletteHTTPException`.

#### Interview questions
<details><summary>1. What's the difference between FastAPI's and Starlette's `HTTPException`?</summary>

FastAPI's is a subclass that accepts any JSON-serialisable `detail` (and had `headers` support first). The router and Starlette internals raise Starlette's class.
</details>

<details><summary>2. Which one should you register handlers for, and why?</summary>

`starlette.exceptions.HTTPException`, because the handler then also catches routing 404/405 and errors from Starlette components, as well as FastAPI's subclass.
</details>

<details><summary>3. Which should you raise in your code?</summary>

`fastapi.HTTPException`, for its flexible `detail` and because it's what FastAPI documents and re-exports.
</details>

<details><summary>4. Who raises the 405 for a wrong method?</summary>

Starlette's router, using Starlette's `HTTPException`.
</details>

---

<a id="s6-5"></a>
### 6.5 (Advanced) Turning domain errors into HTTP errors cleanly

#### Concept
Put this together into one clean design:
1. A `DomainError` base class with a stable `code`, an HTTP `status_code` (as **class attributes**) and a message.
2. Subclasses for each situation: `NotFound`, `Conflict`, `PermissionDenied`, `RateLimited`…
3. Services raise them, with no FastAPI imports.
4. **One** handler turns any `DomainError` into the shared error envelope.
5. A last-resort `Exception` handler logs and returns a generic 500 **without** internal details.

#### Code
```python
# app/core/errors.py
import logging
from typing import ClassVar

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

log = logging.getLogger("app.errors")


class DomainError(Exception):
    status_code: ClassVar[int] = 400
    code: ClassVar[str] = "domain_error"

    def __init__(self, message: str, **extra: object) -> None:
        super().__init__(message)
        self.message, self.extra = message, extra


class NotFound(DomainError):
    status_code, code = 404, "not_found"

class Conflict(DomainError):
    status_code, code = 409, "conflict"

class PermissionDenied(DomainError):
    status_code, code = 403, "permission_denied"


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(DomainError)
    async def domain_handler(request: Request, exc: DomainError) -> JSONResponse:
        return JSONResponse(status_code=exc.status_code,
                            content={"error": {"code": exc.code, "message": exc.message,
                                               "details": exc.extra}})

    @app.exception_handler(Exception)
    async def unhandled(request: Request, exc: Exception) -> JSONResponse:
        log.exception("Unhandled error on %s %s", request.method, request.url.path)
        return JSONResponse(status_code=500, content={"error": {
            "code": "internal_error", "message": "Something went wrong", "details": {}}})
```
> Python: **`logging`** — the standard library for log messages; `getLogger(name)` returns a named logger and `log.exception()` logs an error together with its traceback.
>
> Python: **`ClassVar[int]`** — marks an attribute as belonging to the class, not to each instance.
>
> Python: **`**extra`** — collects any extra keyword arguments into a dict.

```python
# app/services/conversations.py + main.py
from fastapi import FastAPI

from app.core.errors import Conflict, NotFound, register_exception_handlers

_TITLES = {1: "general"}


async def rename_conversation(cid: int, title: str) -> dict:   # service: no HTTP here
    if cid not in _TITLES:
        raise NotFound("Conversation not found", conversation_id=cid)
    if title in _TITLES.values():
        raise Conflict("Title already used", title=title)
    _TITLES[cid] = title
    return {"id": cid, "title": title}


app = FastAPI()
register_exception_handlers(app)


@app.patch("/conversations/{cid}")
async def rename(cid: int, title: str) -> dict:
    return await rename_conversation(cid, title)    # 404 / 409 handled centrally
```
> Python: **`dict.values()`** — a view of the dict's values, used here for a membership check.

#### Under the hood
Handlers are matched along the MRO, so the single `DomainError` handler covers every subclass. A subclass handler (e.g. one special case for `RateLimited` that adds `Retry-After`) would take priority.

#### Pitfalls
❌ Mapping exceptions to status codes with `try/except` in each route → duplicated, inconsistent. ✅ One handler.

❌ The 500 handler returning `str(exc)` → leaks internals (SQL, file paths). ✅ A generic message; details only in logs (with a request ID, 9.4).

❌ Domain errors that inherit from `HTTPException` → services now depend on FastAPI. ✅ Inherit from `Exception`.

#### Best practices
- Stable, documented `code` strings: clients branch on `code`, not on the message.
- Include a request ID in error responses so support can find the logs.
- Unit-test services by asserting domain exceptions; test handlers once (11.4).

#### Interview questions
<details><summary>1. How do you design error handling for a large FastAPI app?</summary>

A domain exception hierarchy with `status_code` and `code` class attributes, raised from services; one handler for the base class that produces the shared envelope; handlers for `RequestValidationError` and Starlette's `HTTPException` with the same envelope; and a last-resort `Exception` handler that logs and returns a generic 500.
</details>

<details><summary>2. Why shouldn't services raise `HTTPException`?</summary>

It ties business logic to HTTP. Workers, CLIs and other callers would have to understand HTTP status codes, and the mapping gets scattered.
</details>

<details><summary>3. What should a 500 response contain?</summary>

A generic message, a stable code and ideally a request/correlation ID. Never exception text or tracebacks; those go to logs.
</details>

<details><summary>4. How can one handler cover many exception types?</summary>

Register it on the base class. Starlette's lookup walks the exception's MRO, so all subclasses match unless a more specific handler exists.
</details>

<details><summary>5. Why put `status_code` and `code` as class attributes?</summary>

Each exception type has one fixed HTTP mapping and machine code, set once in the class, and the generic handler just reads them.
</details>

---

### ✅ You can now…
- [ ] Raise `HTTPException` with the right codes, details and headers.
- [ ] Write custom exception classes and handlers.
- [ ] Replace the default 422 with a consistent, safe error format.
- [ ] Explain Starlette vs FastAPI `HTTPException`, and which to handle.
- [ ] Map domain errors to HTTP in one place.

---

<a id="part-7"></a>
## Part 7 — Databases in FastAPI

FastAPI has no built-in database layer. This Part shows the standard way to use **SQLAlchemy 2.0 (async)**: one session per request through a `yield` dependency, ORM objects converted to Pydantic schemas, correct transactions, and pagination. The examples use SQLite (`aiosqlite`) so they run anywhere; switch the URL to `postgresql+asyncpg://...` for Postgres.

`pip install "sqlalchemy[asyncio]" aiosqlite` (and `asyncpg` for Postgres).

<a id="s7-1"></a>
### 7.1 (Intermediate) SQLAlchemy 2.0 async with FastAPI: engine, `async_sessionmaker`, session-per-request

#### Concept
| Object | Lifetime | Role |
|---|---|---|
| `AsyncEngine` | **One per process** (created at import or in lifespan) | Holds the connection pool |
| `async_sessionmaker` | One per process | Factory that makes sessions with your settings |
| `AsyncSession` | **One per request** (from a `yield` dependency) | Unit of work: tracks objects, owns a transaction, borrows a connection |

Key settings:
- `expire_on_commit=False`: after `commit()`, objects keep their loaded attributes. With async you **can't** lazy-load them again implicitly, so this matters.
- `pool_size`, `max_overflow`, `pool_pre_ping=True`, `pool_recycle`: pool tuning (Postgres).

#### Code
```python
# db.py
from collections.abc import AsyncIterator
from datetime import datetime

from sqlalchemy import ForeignKey, String, func
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

DATABASE_URL = "sqlite+aiosqlite:///./messaging.db"   # postgresql+asyncpg://user:pw@host/db

engine = create_async_engine(DATABASE_URL, pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    display_name: Mapped[str] = mapped_column(String(40))
    password_hash: Mapped[str] = mapped_column(String(255), default="")
    role: Mapped[str] = mapped_column(String(20), default="member")
    is_active: Mapped[bool] = mapped_column(default=True)


class Message(Base):
    __tablename__ = "messages"
    id: Mapped[int] = mapped_column(primary_key=True)
    conversation_id: Mapped[int] = mapped_column(index=True)
    sender_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    body: Mapped[str] = mapped_column(String(2000))
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    edited_at: Mapped[datetime | None] = mapped_column(default=None)


async def get_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:                # closes (returns conn) at the end
        yield session
```
> Python: **`async with`** — enters an async context manager: runs its async setup, then always runs its async cleanup when the block ends.
>
> Python: **`__tablename__`** — a class attribute SQLAlchemy reads to name the table (dunder = "double underscore" name).

```python
# main.py
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from db import Base, User, engine, get_db


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)    # dev only: use Alembic in prod (7.8)
    yield
    await engine.dispose()                               # close the pool on shutdown

app = FastAPI(lifespan=lifespan)
DbSession = Annotated[AsyncSession, Depends(get_db)]


@app.get("/users")
async def list_users(db: DbSession) -> list[dict]:
    result = await db.execute(select(User).order_by(User.id).limit(50))
    return [{"id": u.id, "email": u.email} for u in result.scalars()]
```
> Python: **`@asynccontextmanager`** (`contextlib`) — turns an async generator with one `yield` into an async context manager: code before `yield` is setup, code after is cleanup.

#### Under the hood
- `create_async_engine` wraps a sync engine and runs SQLAlchemy's sync core inside **greenlets**, so I/O done by the async driver (`asyncpg`, `aiosqlite`) can be awaited. That's why implicit lazy loading (an attribute access that would do I/O without `await`) raises `MissingGreenlet`.
- `async with SessionLocal() as session` → `session.close()` at the end, which rolls back any transaction left open and returns the connection to the pool.
- The session only takes a connection from the pool when it first needs one (the first query), not when it's created.

#### Pitfalls
❌ Creating an engine per request:
```python
async def get_db():
    engine = create_async_engine(URL)        # new pool every request → connection storm
```
✅ One engine per process; one session per request.

❌ A global `session = SessionLocal()` shared by all requests → sessions aren't safe for concurrent use; requests corrupt each other's state. ✅ Session per request via a dependency.

❌ `expire_on_commit=True` (the default) with async → accessing `user.email` after commit triggers a refresh → `MissingGreenlet`. ✅ `expire_on_commit=False`, or `await session.refresh(obj)`.

#### Best practices
- Engine and sessionmaker in `db/session.py`; dispose the engine in lifespan.
- Use `Mapped[...]` + `mapped_column` (2.0 typed style).
- With several Uvicorn workers, each process has its own pool: total connections = workers × (pool_size + max_overflow).

#### Interview questions
<details><summary>1. How do you set up an async SQLAlchemy session in FastAPI?</summary>

One `create_async_engine` and one `async_sessionmaker(engine, expire_on_commit=False)` per process, and a `get_db` `yield` dependency that does `async with SessionLocal() as session: yield session`, used as `Annotated[AsyncSession, Depends(get_db)]`.
</details>

<details><summary>2. Why `expire_on_commit=False`?</summary>

By default a commit expires all loaded attributes, and the next access reloads them, which is implicit I/O. In async that raises `MissingGreenlet`. Keeping them loaded avoids it (and avoids extra queries when serialising).
</details>

<details><summary>3. Why not share one session globally?</summary>

`AsyncSession` isn't safe for concurrent use. Concurrent requests would mix their identity maps and transactions. Sessions are per unit of work, i.e. per request.
</details>

<details><summary>4. What is `MissingGreenlet`?</summary>

The error SQLAlchemy raises when code tries to do I/O (usually a lazy load or an expired-attribute refresh) outside an awaited call in async mode. Fix it with eager loading (`selectinload`), `expire_on_commit=False`, or `await session.refresh(...)`.
</details>

<details><summary>5. How many DB connections can a FastAPI deployment open?</summary>

Per process: `pool_size + max_overflow` (default 5 + 10). Total: that times the number of worker processes and replicas. Size it against the DB's `max_connections`.
</details>

---

<a id="s7-2"></a>
### 7.2 (Basic) ORM model ↔ Pydantic schema conversion (`from_attributes`)

#### Concept
Keep **ORM models** (tables) and **Pydantic schemas** (API contract) separate. Converting goes both ways:
- **Schema → ORM** (input): `Message(**payload.model_dump(), sender_id=user.id)`.
- **ORM → schema** (output): `MessageOut.model_validate(orm_obj)` with `from_attributes=True`, or just return the ORM object and let `response_model` convert it.

Relationships must be **loaded before** serialising (eager loading). In async mode a lazy load during serialisation fails.

#### Code
```python
# schemas.py + main.py (uses db.py from 7.1)
from datetime import datetime
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message, get_db


class MessageCreate(BaseModel):
    conversation_id: int
    body: str = Field(min_length=1, max_length=2000)


class MessageOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    conversation_id: int
    sender_id: int
    body: str
    created_at: datetime


app = FastAPI()
DbSession = Annotated[AsyncSession, Depends(get_db)]


@app.post("/messages", status_code=201)
async def send(payload: MessageCreate, db: DbSession) -> MessageOut:
    msg = Message(**payload.model_dump(), sender_id=1)     # schema → ORM
    db.add(msg)
    await db.commit()
    await db.refresh(msg)                                  # load server defaults (created_at)
    return MessageOut.model_validate(msg)                  # ORM → schema (explicit)


@app.get("/messages/{message_id}", response_model=MessageOut)
async def get(message_id: int, db: DbSession) -> Message:
    msg = await db.get(Message, message_id)
    if msg is None:
        raise HTTPException(404, "Message not found")
    return msg                                             # response_model converts
```

Eager-loading a relationship (assuming `Conversation.messages = relationship(...)` is defined):
```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload
# stmt = select(Conversation).options(selectinload(Conversation.messages)).where(Conversation.id == cid)
```

#### Under the hood
- `from_attributes=True` makes Pydantic read values with `getattr`. Nested schemas (`messages: list[MessageOut]`) read relationship attributes, which must already be loaded.
- `server_default=func.now()` is set by the DB, so the object only has it after `refresh()` (or `RETURNING`, which SQLAlchemy uses on Postgres when it can).

#### Pitfalls
❌ Lazy-loading in async:
```python
conv = await db.get(Conversation, cid)
return ConversationOut.model_validate(conv)   # touches conv.messages → MissingGreenlet
```
✅ `select(Conversation).options(selectinload(Conversation.messages))`.

❌ `Message(**payload.model_dump())` when the schema contains fields the model doesn't have (or shouldn't set, like `role`) → `TypeError` or mass assignment. ✅ Keep Create schemas to fields clients may set; add server-controlled fields explicitly.

❌ One class used as both ORM model and schema without thinking (see SQLModel trade-offs, 7.7).

#### Best practices
- Turn on `from_attributes` only on Out schemas.
- Eager-load exactly what the response needs (`selectinload` for collections, `joinedload` for many-to-one).
- Consider `lazy="raise"` on relationships so accidental lazy loads fail loudly in development.

#### Interview questions
<details><summary>1. How do you return a SQLAlchemy object from a FastAPI endpoint?</summary>

Give the Out schema `from_attributes=True`, then either return the ORM object with `response_model=OutSchema` or call `OutSchema.model_validate(obj)` yourself.
</details>

<details><summary>2. Why does serialising a relationship fail in async mode?</summary>

Accessing an unloaded relationship triggers a lazy load, which is I/O that isn't awaited, so `MissingGreenlet`. Load it up front with `selectinload`/`joinedload`.
</details>

<details><summary>3. Why keep ORM models and Pydantic schemas separate?</summary>

They change for different reasons (table layout vs API contract), you need several schemas per table (Create, Update, Out), and keeping them apart stops internal columns from leaking.
</details>

<details><summary>4. Why call `refresh()` after commit?</summary>

To load values the database generated (server defaults, triggers) that the object doesn't know yet.
</details>

---

<a id="s7-3"></a>
### 7.3 (Intermediate) CRUD endpoints done properly

#### Concept
A clean CRUD router: Create → 201 + Out schema; Read → 404 if missing; **Update with PATCH** → apply only the fields the client sent (`model_dump(exclude_unset=True)`); Delete → 204. Check ownership for writes.

#### Code
```python
# routes_messages.py (uses db.py from 7.1)
from datetime import datetime, timezone
from typing import Annotated

from fastapi import APIRouter, Depends, FastAPI, HTTPException, Response, status
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message, get_db

DbSession = Annotated[AsyncSession, Depends(get_db)]
router = APIRouter(prefix="/messages", tags=["messages"])


class MessageCreate(BaseModel):
    conversation_id: int
    body: str = Field(min_length=1, max_length=2000)

class MessageUpdate(BaseModel):                     # every field optional for PATCH
    body: str | None = Field(default=None, min_length=1, max_length=2000)

class MessageOut(MessageCreate):
    model_config = ConfigDict(from_attributes=True)
    id: int
    sender_id: int
    edited_at: datetime | None


async def get_message_or_404(message_id: int, db: DbSession) -> Message:
    msg = await db.get(Message, message_id)
    if msg is None:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Message not found")
    return msg
MessageDep = Annotated[Message, Depends(get_message_or_404)]


@router.post("", status_code=status.HTTP_201_CREATED, response_model=MessageOut)
async def create(payload: MessageCreate, db: DbSession, response: Response) -> Message:
    msg = Message(**payload.model_dump(), sender_id=1)
    db.add(msg)
    await db.commit()
    response.headers["Location"] = f"/messages/{msg.id}"
    return msg

@router.get("/{message_id}", response_model=MessageOut)
async def read(msg: MessageDep) -> Message:
    return msg

@router.patch("/{message_id}", response_model=MessageOut)
async def update(msg: MessageDep, payload: MessageUpdate, db: DbSession) -> Message:
    for field, value in payload.model_dump(exclude_unset=True).items():
        setattr(msg, field, value)                  # only fields the client sent
    msg.edited_at = datetime.now(timezone.utc)
    await db.commit()
    return msg

@router.delete("/{message_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete(msg: MessageDep, db: DbSession) -> None:
    await db.delete(msg)
    await db.commit()

app = FastAPI()
app.include_router(router)
```
> Python: **`setattr(obj, name, value)`** — sets an attribute by its name given as a string.

(Run `create_all` from 7.1's lifespan first, or add it to this app.)

#### Under the hood
- `get_message_or_404` and the endpoint both depend on `get_db`, so they share **one cached session**. The object loaded in the dependency is attached to the same session the endpoint commits.
- `exclude_unset=True` uses `model_fields_set`: fields the client actually put in the JSON, including ones explicitly set to `null`.

#### Pitfalls
❌ PATCH with `model_dump()`:
```python
for k, v in payload.model_dump().items():
    setattr(msg, k, v)          # fields the client didn't send become None!
```
✅ `model_dump(exclude_unset=True)`.

❌ PATCH where `null` should mean "clear the value" but your schema can't tell "missing" from "null". ✅ `exclude_unset` keeps explicit `null`s, so `{"body": null}` is present while `{}` isn't. Reject `null` for non-nullable columns in the schema.

❌ Fetching in the dependency with a **different** session than the endpoint commits with. ✅ Both depend on the same `get_db` (cached).

#### Best practices
- Separate `Create`, `Update` (all optional) and `Out` schemas for each resource.
- "Load or 404" dependencies, reused across read, update and delete.
- Add authorisation in the load dependency (e.g. `sender_id == user.id`).

#### Interview questions
<details><summary>1. How do you implement PATCH correctly in FastAPI?</summary>

An Update schema with all fields optional; `payload.model_dump(exclude_unset=True)` gives only the fields sent; set each on the ORM object; commit; return the Out schema.
</details>

<details><summary>2. What's the difference between `exclude_unset` and `exclude_none`?</summary>

`exclude_unset` drops fields the client didn't send. `exclude_none` drops fields whose value is `None`, including ones the client explicitly set to null. For PATCH, `exclude_unset` is right.
</details>

<details><summary>3. How do you avoid repeating "fetch or 404" in every route?</summary>

A dependency like `get_message_or_404(message_id, db)` with an alias `MessageDep`. Path params are resolved inside dependencies too.
</details>

<details><summary>4. What should a DELETE endpoint return?</summary>

Usually 204 with no body (or 200 with the deleted resource if clients need it). Deleting something that doesn't exist: 404, or 204 if you treat delete as idempotent. Be consistent.
</details>

<details><summary>5. Why can a dependency and the endpoint work on the same ORM object?</summary>

Both receive the same per-request cached `AsyncSession`, so the object loaded in the dependency is attached to the session the endpoint commits.
</details>

---

<a id="s7-4"></a>
### 7.4 (Advanced) Transactions and rollbacks inside dependencies

#### Concept
Two standard approaches:

| Approach | How | Good for |
|---|---|---|
| **Explicit commit** (recommended) | `get_db` only opens and closes; services call `await db.commit()` | Clear; commit errors become proper responses |
| **Transaction per request** | `get_db` uses `async with session.begin():` → commit if no error, rollback if error | Less boilerplate, but the commit happens in teardown (timing issue, 5.4); use `Depends(get_db, scope="function")` so a failed commit still fails the request |

Several writes that must succeed or fail together go in **one transaction**. Use `begin_nested()` (a SAVEPOINT) for a part that may fail without undoing everything.

#### Code
```python
# transactions.py (uses db.py from 7.1)
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.exc import IntegrityError
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message, SessionLocal, User


async def get_tx_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        async with session.begin():          # commit on success, rollback on exception
            yield session

TxSession = Annotated[AsyncSession, Depends(get_tx_db, scope="function")]  # FastAPI 0.121+
app = FastAPI()


@app.post("/users/{user_id}/welcome")
async def onboard(user_id: int, db: TxSession) -> dict:
    user = await db.get(User, user_id)
    if user is None:
        raise HTTPException(404, "User not found")       # → rollback, nothing written
    db.add(Message(conversation_id=1, sender_id=user.id, body="Welcome!"))
    user.role = "member"
    try:
        async with db.begin_nested():                     # SAVEPOINT
            db.add(User(email=user.email, display_name="dup"))   # unique violation
            await db.flush()
    except IntegrityError:
        pass                                              # only the savepoint is rolled back
    await db.flush()                                      # send SQL now, errors raise here
    return {"welcomed": user.id}                          # commit when the endpoint returns
```
> Python: **nested `async with`** — context managers can be stacked; inner ones exit first.

#### Under the hood
- `session.begin()` starts a transaction; on leaving without error it commits, on an exception it rolls back and re-raises.
- `flush()` sends pending SQL **inside** the transaction without committing, which makes constraint errors appear at a known point.
- With `scope="function"`, the `begin()` block exits (and commits) right after the endpoint returns, before the response, so a commit failure still produces an error response.

#### Pitfalls
❌ Committing after each write in a multi-step operation → a failure halfway leaves partial data.
✅ One transaction for the whole unit of work.

❌ Catching `IntegrityError` and carrying on with the same session without rolling back → `PendingRollbackError`. ✅ Use a savepoint (`begin_nested`), or roll back.

❌ Calling `db.commit()` inside a `session.begin()` block managed by the dependency → the outer context then tries to commit a closed transaction. ✅ Choose one style per app.

#### Best practices
- Pick one transaction style for the whole codebase and document it.
- `flush()` before returning when you need DB-generated IDs or want constraint errors to raise inside the request.
- Turn `IntegrityError` (unique violations) into 409 Conflict (domain error, 6.5).

#### Interview questions
<details><summary>1. How do you make sure a request's writes are atomic?</summary>

Do them in one transaction: either `async with session.begin()` around the unit of work (often in the dependency), or several adds followed by a single `commit()` in the service, with rollback on error.
</details>

<details><summary>2. What's the risk of committing in a yield dependency's teardown?</summary>

With the default dependency scope, teardown runs after the response is sent, so a failed commit can't change the response: the client sees success for data that wasn't saved. Use explicit commits or `scope="function"`.
</details>

<details><summary>3. What is `begin_nested()`?</summary>

A SAVEPOINT inside the current transaction. If the inner block fails, only it is rolled back and the outer transaction carries on.
</details>

<details><summary>4. What's the difference between `flush()` and `commit()`?</summary>

`flush()` sends pending SQL to the DB inside the open transaction (so you get IDs and constraint errors); `commit()` flushes and ends the transaction, making the changes permanent.
</details>

<details><summary>5. How do you handle a unique-constraint violation?</summary>

Catch `IntegrityError` (ideally around a `flush()` in a savepoint), roll back that part, and raise a domain `Conflict` → 409.
</details>

---

<a id="s7-5"></a>
### 7.5 (Advanced) Avoiding blocking DB calls in async endpoints; sync driver with `def` endpoints

#### Concept
Rule from 1.2, applied to databases:

| Driver / session | Endpoint & dependency style |
|---|---|
| Async (`asyncpg`, `aiosqlite`, `psycopg` async) + `AsyncSession` | `async def`, always `await` |
| Sync (`psycopg2`, `pymysql`, `sqlite3`) + `Session` | **`def`** (thread pool) |
| A sync-only library inside an async app | `await run_in_threadpool(...)` or `await session.run_sync(fn)` |

Sync SQLAlchemy is fine. Many production FastAPI apps use it with `def` endpoints. Just never call it from `async def`.

#### Code
```python
# sync_app.py — the sync alternative, correct version
from collections.abc import Iterator
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlalchemy import String, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker

engine = create_engine("sqlite:///./sync.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(engine, expire_on_commit=False)


class Base(DeclarativeBase):
    pass

class Template(Base):
    __tablename__ = "templates"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)

Base.metadata.create_all(engine)


def get_db() -> Iterator[Session]:                 # def → runs in the thread pool
    with SessionLocal() as session:
        yield session

DbSession = Annotated[Session, Depends(get_db)]
app = FastAPI()


@app.get("/templates")
def list_templates(db: DbSession) -> list[str]:    # def → blocking query is fine here
    return list(db.scalars(select(Template.name)))


# ❌ async def list_templates(db: DbSession): db.scalars(...)  ← blocks the event loop
```
> Python: **`with`** — enters a (sync) context manager, running its cleanup automatically when the block ends.
>
> Python: **`Iterator[T]`** — the type of a sync generator or anything you can loop over once.
>
> Python: **`list(iterable)`** — builds a list from any iterable.

#### Under the hood
- A sync `yield` dependency is wrapped with `contextmanager` and both its setup and teardown run through `run_in_threadpool`. The session's work happens in worker threads.
- `check_same_thread=False` is needed for SQLite because a request's setup, endpoint and teardown may run on **different** threads.
- Thread pool limit (40 by default) caps the number of DB calls running at once. Keep it ≥ your pool size.

#### Pitfalls
❌ Async endpoint + sync session (the most common FastAPI performance bug). ✅ Match the styles.

❌ Async endpoint + `AsyncSession` but forgetting `await`:
```python
result = db.execute(select(User))   # returns a coroutine; result.scalars() → AttributeError
```
✅ `result = await db.execute(...)`.

❌ Mixing: async endpoint calling a sync helper that queries the DB. ✅ Make the helper async, or use `run_in_threadpool`.

#### Best practices
- Pick one style per service.
- Watch for event-loop blocking in development (`PYTHONASYNCIODEBUG=1` logs slow callbacks).
- If you go sync, raise the thread limit to match your workload.

#### Interview questions
<details><summary>1. Can you use sync SQLAlchemy with FastAPI?</summary>

Yes: with `def` endpoints and dependencies, which FastAPI runs in the thread pool. Never call the sync session from `async def`.
</details>

<details><summary>2. What's the symptom of a sync DB call in an `async def` endpoint?</summary>

Throughput falls to one request at a time under load, and latency climbs for all endpoints (even ones that don't touch the DB), because the event loop is blocked during each query.
</details>

<details><summary>3. Why does SQLite need `check_same_thread=False` with FastAPI?</summary>

A request's dependency setup, endpoint and teardown can run on different thread-pool threads, but SQLite connections refuse cross-thread use by default.
</details>

<details><summary>4. How do you call a sync-only DB function from async code?</summary>

`await run_in_threadpool(fn, *args)`, or with SQLAlchemy async, `await session.run_sync(lambda sync_session: ...)`.
</details>

---

<a id="s7-6"></a>
### 7.6 (Intermediate) Pagination & filtering dependencies

#### Concept
Put pagination and filtering in dependencies so every list endpoint behaves the same:
- **Offset pagination** (`limit` + `offset`, plus `total`): simple, lets clients jump to any page, but slow for deep pages and inconsistent while rows are being added.
- **Cursor (keyset) pagination** (`before_id` / `next_cursor`): stable and fast on big, append-heavy tables, like **messages**. Clients can't jump to page N.

Filter dependencies turn query params into SQLAlchemy `where` clauses.

#### Code
```python
# pagination.py (uses db.py from 7.1)
from dataclasses import dataclass
from typing import Annotated, Generic, TypeVar

from fastapi import Depends, FastAPI, Query
from pydantic import BaseModel, ConfigDict
from sqlalchemy import Select, func, select
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message, get_db

T = TypeVar("T")
DbSession = Annotated[AsyncSession, Depends(get_db)]

class CursorPage(BaseModel, Generic[T]):
    items: list[T]
    next_cursor: int | None
    total: int | None = None

class MessageOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    sender_id: int
    body: str

@dataclass
class CursorParams:
    limit: Annotated[int, Query(ge=1, le=100)] = 50
    before_id: Annotated[int | None, Query(gt=0)] = None

@dataclass
class MessageFilters:
    sender_id: int | None = None
    q: Annotated[str | None, Query(min_length=2, max_length=50)] = None

    def apply(self, stmt: Select) -> Select:
        if self.sender_id is not None:
            stmt = stmt.where(Message.sender_id == self.sender_id)
        if self.q:
            stmt = stmt.where(Message.body.ilike(f"%{self.q}%"))
        return stmt

app = FastAPI()

@app.get("/conversations/{cid}/messages")
async def list_messages(cid: int, db: DbSession, page: Annotated[CursorParams, Depends()],
                        filters: Annotated[MessageFilters, Depends()],
                        with_total: bool = False) -> CursorPage[MessageOut]:
    base = filters.apply(select(Message).where(Message.conversation_id == cid))
    stmt = base.order_by(Message.id.desc()).limit(page.limit + 1)   # +1 to detect "more"
    if page.before_id:
        stmt = stmt.where(Message.id < page.before_id)
    rows = list((await db.scalars(stmt)).all())
    has_more = len(rows) > page.limit
    rows = rows[: page.limit]
    total = await db.scalar(select(func.count()).select_from(base.subquery())) if with_total else None
    return CursorPage(items=[MessageOut.model_validate(r) for r in rows],
                      next_cursor=rows[-1].id if has_more else None, total=total)
```

#### Under the hood
- Keyset pagination uses the index on `id` (`WHERE id < :cursor ORDER BY id DESC LIMIT n`), so the cost is the same at any depth. `OFFSET 100000` makes the DB walk past 100 000 rows.
- Fetching `limit + 1` rows tells you whether there's a next page without a second query.
- `COUNT(*)` over a subquery of the filtered statement uses the same filters; it can be expensive, hence opt-in.

#### Pitfalls
❌ No upper bound on `limit` → `?limit=1000000` overloads the DB. ✅ `Query(le=100)`.

❌ `ilike(f"%{q}%")` on large tables without a trigram/full-text index → full scans. ✅ Add the right index (that's DB work, outside FastAPI), or use search infrastructure.

❌ Building SQL strings from query params → SQL injection. ✅ Always use SQLAlchemy expressions (they're parameterised).

#### Best practices
- Cursor pagination for feeds and messages; offset for small admin lists.
- One `Page`/`CursorPage` generic for every list endpoint.
- Make `total` optional; counting is often the slowest part.

#### Interview questions
<details><summary>1. How do you implement reusable pagination in FastAPI?</summary>

A dependency (class or dataclass) with validated `limit`/`offset` or `limit`/`cursor` query params, plus a generic `Page[T]` response. Every list endpoint takes `page: Annotated[PageParams, Depends()]`.
</details>

<details><summary>2. Offset vs cursor pagination?</summary>

Offset is simple and allows page jumps, but deep pages are slow and rows shift as data changes. Cursor/keyset uses an indexed column, so it's fast and stable at any depth, but there are no random page jumps. Messages suit cursors.
</details>

<details><summary>3. How do you know if there's a next page without a count query?</summary>

Fetch `limit + 1` rows; if you got more than `limit`, there's another page. Return only `limit` rows and set `next_cursor` from the last one.
</details>

<details><summary>4. How do you keep filters safe from SQL injection?</summary>

Build queries with SQLAlchemy expressions (`where(Model.col == value)`), which use bound parameters; never format user input into SQL text.
</details>

---

<a id="s7-7"></a>
### 7.7 (Intermediate) SQLModel: what it is, pros and cons versus SQLAlchemy + Pydantic

#### Concept
**SQLModel** (by FastAPI's author) is a library where **one class** is both a SQLAlchemy table and a Pydantic model. `class User(SQLModel, table=True)` is a table; `class UserCreate(SQLModel)` (no `table=True`) is a plain schema. It's built on SQLAlchemy and Pydantic v2.

| | SQLModel | SQLAlchemy 2.0 + Pydantic |
|---|---|---|
| Boilerplate | Less (shared field definitions) | More (model and schemas written separately) |
| Learning curve | Gentle, FastAPI-style docs | Steeper |
| Advanced SQLAlchemy features | Available but awkward (`sa_column=...`) | Full, first-class |
| Typing of relationships and queries | Good for simple cases | Excellent with `Mapped[]` |
| Separation of DB vs API | Easy to blur (risk of leaking columns) | Forced by design |
| Maturity / pace | Younger, smaller community | Very mature |

#### Code
```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlmodel import Field, SQLModel, select


class TemplateBase(SQLModel):
    name: str = Field(index=True, unique=True, max_length=50)
    content: str

class Template(TemplateBase, table=True):        # table
    id: int | None = Field(default=None, primary_key=True)
    owner_id: int = 1

class TemplateCreate(TemplateBase):              # input schema
    pass

class TemplateOut(TemplateBase):                 # output schema (no owner_id)
    id: int


engine = create_async_engine("sqlite+aiosqlite:///./sqlmodel.db")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as s:
        yield s

@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    async with engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)
    yield

app = FastAPI(lifespan=lifespan)
Db = Annotated[AsyncSession, Depends(get_db)]

@app.post("/templates", response_model=TemplateOut, status_code=201)
async def create(payload: TemplateCreate, db: Db) -> Template:
    tpl = Template.model_validate(payload)
    db.add(tpl)
    await db.commit()
    await db.refresh(tpl)
    return tpl

@app.get("/templates", response_model=list[TemplateOut])
async def list_all(db: Db) -> list[Template]:
    return list((await db.execute(select(Template))).scalars())
```
(`pip install sqlmodel`.)

#### Under the hood
SQLModel's metaclass builds a Pydantic model and, when `table=True`, also maps a SQLAlchemy table. Table models **skip validation on `__init__`** (like ORM objects); use `Model.model_validate(data)` to validate.

#### Pitfalls
❌ Returning the table model directly with no response model → every column, including internal ones, goes to the client. ✅ Separate `Out` models, as above.

❌ Expecting `Template(name=123)` to raise. Table models don't validate on init. ✅ `Template.model_validate(...)`.

#### Best practices
- SQLModel suits small and medium CRUD-heavy apps and teams new to SQLAlchemy.
- For complex domains, heavy SQL, or strict DB/API separation, use plain SQLAlchemy 2.0 + Pydantic.

#### Interview questions
<details><summary>1. What is SQLModel?</summary>

A library combining SQLAlchemy and Pydantic: one class can be both a DB table (`table=True`) and a Pydantic model, which cuts duplicate field definitions in FastAPI apps.
</details>

<details><summary>2. When would you avoid SQLModel?</summary>

When you need advanced SQLAlchemy features (complex relationships, custom types, hybrid properties) or want strict separation between DB models and API schemas; the shared class can blur that line.
</details>

<details><summary>3. Do SQLModel table models validate on creation?</summary>

No. Table models skip validation in `__init__` for ORM compatibility; use `model_validate`.
</details>

<details><summary>4. How do you avoid leaking columns with SQLModel?</summary>

The same way as plain SQLAlchemy: separate non-table `Create`/`Out` models and use them as `response_model`.
</details>

---

<a id="s7-8"></a>
### 7.8 (Intermediate) Alembic with a FastAPI project (setup and workflow only)

#### Concept
**Alembic** is SQLAlchemy's migration tool: it versions your schema changes as Python scripts. In production, **never** use `create_all` (it can't change existing tables). Run `alembic upgrade head` as a deploy step, before the new app version starts.

#### Code
```bash
pip install alembic
alembic init -t async alembic          # async template (works with asyncpg/aiosqlite)
```
Edit `alembic/env.py` so Alembic sees your models and settings:
```python
# alembic/env.py (only the parts you change; the rest is generated by the async template)
from logging.config import fileConfig

from alembic import context

from app.core.config import get_settings     # your pydantic-settings
from app.db.models import Base               # import Base AFTER all models are imported

config = context.config
config.set_main_option("sqlalchemy.url", str(get_settings().database_url))
if config.config_file_name is not None:
    fileConfig(config.config_file_name)
target_metadata = Base.metadata              # enables --autogenerate
```
Daily workflow:
```bash
alembic revision --autogenerate -m "add edited_at to messages"   # writes a migration script
# review the generated file in alembic/versions/ (autogenerate is not perfect)
alembic upgrade head            # apply
alembic downgrade -1            # undo the last one
alembic current                 # show the DB's revision
```

#### Under the hood
Alembic stores the current revision in an `alembic_version` table. Autogenerate compares `target_metadata` (your models) with the live DB schema and writes `op.add_column(...)` etc. With the async template, `env.py` runs migrations with `connection.run_sync(do_run_migrations)`.

#### Pitfalls
❌ `Base.metadata.create_all()` at startup in production → new columns are never added; the schema drifts from the models. ✅ Alembic migrations.

❌ Models not imported when `env.py` runs → autogenerate thinks the tables were deleted and writes `drop_table`. ✅ Import every model module in `app/db/models/__init__.py` (or in `env.py`).

❌ Running migrations from inside app startup with many workers → several processes migrate at once. ✅ A separate deploy step or job.

#### Best practices
- Review every autogenerated migration; it can't detect renames (they look like drop + add) and can't see some constraint changes.
- Keep migrations in version control with the code change that needs them.
- Make changes backward-compatible (add a column → deploy code → drop the old column later) for zero-downtime deploys.

#### Interview questions
<details><summary>1. How do you manage schema changes in a FastAPI + SQLAlchemy app?</summary>

With Alembic: `alembic revision --autogenerate`, review the script, commit it, and run `alembic upgrade head` as a deploy step before starting the new version.
</details>

<details><summary>2. Why not use `create_all` in production?</summary>

It only creates missing tables. It never changes or removes columns, so the schema drifts and there's no history or rollback.
</details>

<details><summary>3. What does `target_metadata` do in `env.py`?</summary>

It gives Alembic your models' metadata so `--autogenerate` can diff it against the live database.
</details>

<details><summary>4. Where should migrations run?</summary>

As a separate deploy step or job (once), not inside each app worker's startup, to avoid concurrent migrations.
</details>

---

### ✅ You can now…
- [ ] Set up async SQLAlchemy with one engine per process and one session per request.
- [ ] Convert between ORM objects and Pydantic schemas, with eager loading.
- [ ] Write a full CRUD router with correct PATCH.
- [ ] Manage transactions, savepoints and commit timing.
- [ ] Choose async vs sync DB access and match endpoint styles.
- [ ] Build offset and cursor pagination and filter dependencies.
- [ ] Explain SQLModel's trade-offs.
- [ ] Set up and run Alembic migrations.

---

<a id="part-8"></a>
## Part 8 — Security in FastAPI

FastAPI doesn't come with a user system. It gives you **security-scheme classes** that read credentials and document them in OpenAPI, and you build authentication and authorisation from **dependencies**. This Part builds a full JWT login for the messaging API.

`pip install pyjwt "pwdlib[argon2]"` (the official FastAPI tutorial uses these; older code uses `python-jose` and `passlib`).

<a id="s8-1"></a>
### 8.1 (Intermediate) `fastapi.security` utilities

#### Concept
Each class is a **callable dependency** that pulls credentials from the request and adds a security scheme to OpenAPI (the Authorize button in Swagger). None of them **verify** anything; checking is your job.

| Class | Reads | Returns | Typical use |
|---|---|---|---|
| `OAuth2PasswordBearer(tokenUrl=...)` | `Authorization: Bearer <token>` | `str` token | JWT access tokens (Swagger shows a username/password login form) |
| `OAuth2PasswordRequestForm` | Form fields `username`, `password`, `scope`, `grant_type`… | Form object | The login endpoint itself |
| `HTTPBearer()` | `Authorization: Bearer <token>` | `HTTPAuthorizationCredentials(scheme, credentials)` | Bearer tokens without the OAuth2 password flow |
| `HTTPBasic()` | `Authorization: Basic ...` | `HTTPBasicCredentials(username, password)` | Internal tools |
| `APIKeyHeader(name=...)` / `APIKeyQuery` / `APIKeyCookie` | A header / query param / cookie | `str` | Service-to-service keys, webhooks |

`auto_error=True` (the default): missing credentials → **401** with `WWW-Authenticate`. `auto_error=False` returns `None` instead, so you can support several auth methods or optional auth. (Older FastAPI versions returned **403** for missing `HTTPBearer`/`APIKey*` credentials; current versions return 401.)

#### Code
```python
import secrets
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import (APIKeyHeader, HTTPAuthorizationCredentials, HTTPBearer,
                              OAuth2PasswordBearer, OAuth2PasswordRequestForm)

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")
bearer = HTTPBearer(auto_error=False)
api_key_header = APIKeyHeader(name="X-API-Key")
SERVICE_KEYS = {"svc-billing": "k-123"}


@app.post("/auth/token")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]) -> dict:
    if form.username != "ana" or form.password != "pw":     # real version in 8.2
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Bad credentials")
    return {"access_token": "token-for-ana", "token_type": "bearer"}


@app.get("/me")
async def me(token: Annotated[str, Depends(oauth2_scheme)]) -> dict:
    return {"token": token}                                  # 401 if header missing


@app.get("/public/feed")
async def feed(creds: Annotated[HTTPAuthorizationCredentials | None, Depends(bearer)]) -> dict:
    return {"personalised": creds is not None}               # optional auth


@app.post("/internal/messages")
async def internal(key: Annotated[str, Depends(api_key_header)]) -> dict:
    if not any(secrets.compare_digest(key, k) for k in SERVICE_KEYS.values()):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid API key")
    return {"accepted": True}
```
> Python: **`secrets.compare_digest(a, b)`** — compares two strings in constant time, so attackers can't guess a secret from timing differences.

#### Under the hood
- The classes subclass `SecurityBase` and have a `model` (an OpenAPI security-scheme object). When FastAPI sees one in a route's dependency tree, it adds it to `components.securitySchemes` and to the route's `security` requirements.
- `OAuth2PasswordBearer.__call__(request)` reads `Authorization`, checks the scheme is `bearer` and returns the token, or raises 401 with `WWW-Authenticate: Bearer`.
- Swagger's Authorize dialog for `OAuth2PasswordBearer` POSTs form data to `tokenUrl` and then sends `Authorization: Bearer <access_token>` with every call.

#### Pitfalls
❌ Thinking `Depends(oauth2_scheme)` authenticates the user. It only extracts a string. ✅ Decode and verify it in `get_current_user` (8.3).

❌ A login endpoint taking JSON when you want Swagger's Authorize button to work. ✅ Use `OAuth2PasswordRequestForm` (form data) for the `tokenUrl` endpoint; you can add a JSON login next to it.

❌ Comparing secrets with `==`. ✅ `secrets.compare_digest`.

#### Best practices
- Use the security classes rather than raw `Header()`, to get docs and correct 401 handling.
- Set `tokenUrl` to the real path of the login route (relative URLs are relative to the docs page).
- Use `auto_error=False` only when the route really accepts anonymous users.

#### Interview questions
<details><summary>1. What does `OAuth2PasswordBearer` do, and what doesn't it do?</summary>

It reads the bearer token from the `Authorization` header (401 if missing) and registers an OAuth2 password-flow scheme in OpenAPI. It doesn't validate the token; that's your dependency's job.
</details>

<details><summary>2. Why does the login route use `OAuth2PasswordRequestForm`?</summary>

The OAuth2 password flow (and Swagger's Authorize dialog) sends `username` and `password` as form data. The class parses those fields, plus `scope`, `grant_type`, `client_id` and `client_secret`.
</details>

<details><summary>3. What does `auto_error=False` change?</summary>

Missing credentials give `None` instead of a 401, so you can support optional auth or fall back to another scheme.
</details>

<details><summary>4. When would you use `APIKeyHeader` instead of OAuth2?</summary>

For machine-to-machine calls (internal services, partners, webhooks) where there is no user login, just a shared key per client.
</details>

<details><summary>5. What status code do security classes return for missing credentials?</summary>

401 with a `WWW-Authenticate` header in current FastAPI. Older versions returned 403 for `HTTPBearer` and the API-key classes, which you may see in legacy tests.
</details>

---

<a id="s8-2"></a>
### 8.2 (Advanced) Password hashing and a JWT login flow (access + refresh tokens)

#### Concept
- **Passwords:** store only a slow, salted hash (Argon2id via `pwdlib`, or bcrypt). Never the plain password, never a fast hash like SHA-256.
- **Access token:** a short-lived (5–15 min) signed JWT with `sub` (user ID), `exp`, `type="access"` and `scopes`. Sent on every request as `Authorization: Bearer`.
- **Refresh token:** long-lived (days), `type="refresh"`, used only at `/auth/refresh` to get a new access token. Store it in an `httponly` cookie for browsers, and keep its ID (`jti`) server-side if you need to revoke it.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as FastAPI /auth
    participant DB as Users table
    participant R as Protected route
    C->>A: POST /auth/token (form: username, password)
    A->>DB: load user by email
    A->>A: verify Argon2 hash
    A-->>C: 200 {access_token (15 min)} + Set-Cookie refresh_token (7 days, httponly)
    C->>R: GET /conversations (Authorization: Bearer access)
    R->>R: get_current_user: decode JWT, check exp + type, load user
    R-->>C: 200 data
    Note over C,R: access token expires
    C->>R: GET /conversations (expired token)
    R-->>C: 401 WWW-Authenticate: Bearer
    C->>A: POST /auth/refresh (cookie refresh_token)
    A->>A: decode, check type=refresh, (optional) check jti not revoked
    A-->>C: 200 {new access_token} (+ rotated refresh cookie)
```

#### Code
```python
# app/core/security.py
from datetime import datetime, timedelta, timezone
from typing import Any, Literal
from uuid import uuid4

import jwt
from pwdlib import PasswordHash

SECRET_KEY = "change-me-to-32+-random-bytes-from-settings!!"   # from Settings in real apps
ALGORITHM = "HS256"
ACCESS_MINUTES, REFRESH_DAYS = 15, 7
password_hash = PasswordHash.recommended()                       # Argon2id


def hash_password(plain: str) -> str:
    return password_hash.hash(plain)


def verify_password(plain: str, hashed: str) -> bool:
    return password_hash.verify(plain, hashed)


def create_token(sub: str, kind: Literal["access", "refresh"],
                 scopes: list[str] | None = None) -> str:
    now = datetime.now(timezone.utc)
    ttl = timedelta(minutes=ACCESS_MINUTES) if kind == "access" else timedelta(days=REFRESH_DAYS)
    payload: dict[str, Any] = {"sub": sub, "type": kind, "iat": now, "exp": now + ttl,
                               "jti": uuid4().hex, "scopes": scopes or []}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def decode_token(token: str, expected: Literal["access", "refresh"]) -> dict[str, Any]:
    payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])  # checks signature + exp
    if payload.get("type") != expected:
        raise jwt.InvalidTokenError("wrong token type")
    return payload
```
> Python: **`timedelta`** — a length of time (`timedelta(minutes=15)`) that you can add to a `datetime`.
>
> Python: **`jwt`** (PyJWT) — encodes and decodes JSON Web Tokens; `decode` checks the signature and `exp` and raises `InvalidTokenError` subclasses on failure.

```python
# app/api/routes/auth.py
from typing import Annotated

import jwt
from fastapi import APIRouter, Cookie, Depends, FastAPI, HTTPException, Response, status
from fastapi.security import OAuth2PasswordRequestForm

from app.core.security import create_token, decode_token, hash_password, verify_password

USERS = {"ana@example.com": {"id": 1, "hash": hash_password("s3cret!"), "scopes": ["messages:read", "messages:write"]}}
router = APIRouter(prefix="/auth", tags=["auth"])
CREDENTIALS_ERROR = HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid credentials",
                                  headers={"WWW-Authenticate": "Bearer"})


def issue(response: Response, user: dict) -> dict:
    response.set_cookie("refresh_token", create_token(str(user["id"]), "refresh"),
                        httponly=True, secure=True, samesite="strict", path="/auth/refresh")
    return {"access_token": create_token(str(user["id"]), "access", user["scopes"]),
            "token_type": "bearer"}


@router.post("/token")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()], response: Response) -> dict:
    user = USERS.get(form.username)
    if user is None or not verify_password(form.password, user["hash"]):
        raise CREDENTIALS_ERROR                                   # same error for both cases
    return issue(response, user)


@router.post("/refresh")
async def refresh(response: Response, refresh_token: Annotated[str | None, Cookie()] = None) -> dict:
    try:
        payload = decode_token(refresh_token or "", "refresh")
    except jwt.InvalidTokenError:
        raise CREDENTIALS_ERROR
    user = next((u for u in USERS.values() if str(u["id"]) == payload["sub"]), None)
    if user is None:
        raise CREDENTIALS_ERROR
    return issue(response, user)                                  # rotates the refresh cookie

app = FastAPI()
app.include_router(router)
```
> Python: **`next(iterator, default)`** — returns the first item of an iterator, or `default` if it's empty.

#### Under the hood
- A JWT is `base64url(header).base64url(payload).signature`. Anyone can **read** the payload; only someone with the key can make a valid signature. So put nothing secret in it.
- PyJWT checks `exp` (and `nbf`/`iat`) automatically during `decode` and raises `ExpiredSignatureError`. Always pass `algorithms=[...]` explicitly so an attacker can't pick the algorithm (the "alg=none" attack).
- Argon2 hashing is **deliberately slow and CPU-heavy** (~50 ms). It blocks the event loop when called in `async def`. For busy login routes, call `await run_in_threadpool(verify_password, ...)` or make the login route `def`.

#### Pitfalls
❌ Different errors for "user not found" and "wrong password" → attackers can find out which emails are registered. ✅ One generic 401.

❌ Long-lived access tokens (days) with no way to revoke them. ✅ Short access tokens plus refresh tokens; keep a revocation list or token version per user for logout everywhere.

❌ Accepting a refresh token as an access token. ✅ A `type` claim, checked on decode.

❌ `jwt.decode(token, key)` without `algorithms=` → PyJWT raises; older libraries accepted any algorithm. ✅ Always pass `algorithms=["HS256"]`.

#### Best practices
- Secrets from settings (`SecretStr`), at least 32 random bytes; use RS256/ES256 if other services verify tokens.
- Hash in a thread for high-traffic logins.
- Rotate the refresh token on every use; store the `jti` server-side to detect reuse.

#### Interview questions
<details><summary>1. Walk me through JWT authentication in FastAPI.</summary>

`POST /auth/token` takes `OAuth2PasswordRequestForm`, checks the Argon2 hash and returns a short-lived signed access JWT (plus a refresh token). Clients send `Authorization: Bearer`. `get_current_user` depends on `OAuth2PasswordBearer`, decodes and verifies the JWT (signature, `exp`, `type`), loads the user and returns them; protected routes depend on it. On expiry, the client calls `/auth/refresh`.
</details>

<details><summary>2. Why both access and refresh tokens?</summary>

Short access tokens limit the damage if one leaks, and you don't check the DB on every request. Refresh tokens let clients get new access tokens without re-entering passwords, and can be revoked server-side.
</details>

<details><summary>3. Why Argon2 or bcrypt instead of SHA-256?</summary>

They're deliberately slow and salted (Argon2 is also memory-hard), which makes brute-forcing stolen hashes impractical. SHA-256 is fast, so GPUs can try billions of guesses a second.
</details>

<details><summary>4. Is data in a JWT secret?</summary>

No. The payload is only base64-encoded and anyone can read it. The signature stops tampering, not reading. Don't put sensitive data in it.
</details>

<details><summary>5. How do you log a user out with stateless JWTs?</summary>

Delete the refresh cookie and revoke its `jti` (or increase a per-user `token_version` that is checked on refresh or decode). Access tokens stay valid until they expire, which is why they're short.
</details>

<details><summary>6. What's the performance trap with password hashing in FastAPI?</summary>

Hashing is CPU-heavy and runs on the event loop in `async def`, blocking other requests. Run it in the thread pool (`run_in_threadpool`, or a `def` route).
</details>

---

<a id="s8-3"></a>
### 8.3 (Intermediate) `get_current_user` and `get_current_active_user` dependencies

#### Concept
These two dependencies are the core of auth in FastAPI:
- `get_current_user`: token → decoded claims → user from DB, or 401.
- `get_current_active_user`: depends on the above and adds account-state checks (disabled, unverified, banned), or 403.

Every protected route depends on one of them (usually through an alias like `CurrentUser`).

#### Code
```python
# app/api/deps.py (uses db.py from 7.1 and security.py from 8.2)
from typing import Annotated

import jwt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from pydantic import BaseModel, ConfigDict
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import decode_token
from db import User, get_db

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")
DbSession = Annotated[AsyncSession, Depends(get_db)]


async def get_current_user(token: Annotated[str, Depends(oauth2_scheme)], db: DbSession) -> User:
    unauthorized = HTTPException(status.HTTP_401_UNAUTHORIZED, "Could not validate credentials",
                                 headers={"WWW-Authenticate": "Bearer"})
    try:
        payload = decode_token(token, "access")
        user_id = int(payload["sub"])
    except (jwt.InvalidTokenError, KeyError, ValueError):
        raise unauthorized
    user = await db.get(User, user_id)
    if user is None:
        raise unauthorized
    return user


async def get_current_active_user(user: Annotated[User, Depends(get_current_user)]) -> User:
    if not user.is_active:
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Account disabled")
    return user

CurrentUser = Annotated[User, Depends(get_current_active_user)]


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    email: str
    display_name: str
    role: str

app = FastAPI()


@app.get("/users/me")
async def read_me(user: CurrentUser) -> UserOut:
    return UserOut.model_validate(user)
```
> Python: **`int(x)`** — converts a string or number to an integer (raises `ValueError` if it can't).
>
> Python: **`except (A, B, C)`** — one `except` clause can catch several exception types listed in a tuple.
>
> Python: **`KeyError`** — raised when a dict key is missing (`payload["sub"]`).

#### Under the hood
- The chain is `oauth2_scheme` → `get_current_user` → `get_current_active_user` → endpoint. Because `get_current_user` depends on `get_db`, the endpoint and the auth lookup share one session (5.3).
- Swagger shows the lock icon on every route whose tree contains `oauth2_scheme`.

#### Pitfalls
❌ Trusting claims without loading the user → disabled or deleted users keep access until their token expires. ✅ Load the user (or check a short-lived cache) and check `is_active`.

❌ Catching every `Exception` around decode → bugs in your code look like 401s. ✅ Catch `jwt.InvalidTokenError` (and the specific parse errors).

❌ Returning the ORM `User` straight from `/users/me` with no Out schema → `password_hash` is exposed. ✅ `UserOut`.

#### Best practices
- Export `CurrentUser` (active user) as the default; use the bare `get_current_user` only where disabled users must still reach the route (e.g. "reactivate account").
- Raise 401 for token problems and 403 for account state or permission problems.
- Override `get_current_user` in tests (11.4).

#### Interview questions
<details><summary>1. Write `get_current_user`.</summary>

It depends on `OAuth2PasswordBearer` (token) and `get_db`. It decodes the JWT with the secret and algorithm (catching `InvalidTokenError` → 401 with `WWW-Authenticate: Bearer`), checks the token type, loads the user by `sub` (missing → 401) and returns it.
</details>

<details><summary>2. Why have both `get_current_user` and `get_current_active_user`?</summary>

To separate identity (valid token, user exists → 401 if not) from account state (active, verified → 403 if not), and so a few routes can allow inactive users.
</details>

<details><summary>3. Should you hit the DB on every authenticated request?</summary>

Usually yes, by primary key (cheap), so disabled or deleted users are cut off right away. For very hot paths, use a short cache or rely on claims plus short token lifetimes, and accept the trade-off.
</details>

<details><summary>4. How do the endpoint and `get_current_user` end up using the same DB session?</summary>

Both depend on `get_db`, and FastAPI caches dependency results per request, so they get the same `AsyncSession`.
</details>

---

<a id="s8-4"></a>
### 8.4 (Advanced) Role / permission checks with dependencies; OAuth2 scopes with `SecurityScopes`

#### Concept
Two ways to authorise, often combined:

| | Roles (RBAC) | OAuth2 scopes |
|---|---|---|
| Question | "Is this **user** an admin?" | "Was this **token** granted `messages:write`?" |
| Data lives | On the user (DB) | In the token (`scopes` claim), chosen at login or consent |
| FastAPI tool | `Depends(require_role("admin"))` | `Security(get_current_user, scopes=[...])` + `SecurityScopes` |
| Good for | Internal apps, admin panels | Third-party clients, limited tokens (read-only bots) |

Object-level checks ("is this user a member of conversation 10?") are a third layer, done in load-and-authorise dependencies (5.2).

#### Code
```python
from typing import Annotated

import jwt
from fastapi import Depends, FastAPI, HTTPException, Security, status
from fastapi.security import OAuth2PasswordBearer, SecurityScopes

from app.core.security import create_token, decode_token     # from 8.2

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="/auth/token",
    scopes={"messages:read": "Read messages", "messages:write": "Send messages",
            "templates:admin": "Manage templates"})
ROLES = {"1": "admin", "2": "member"}
app = FastAPI()


async def get_current_user(security_scopes: SecurityScopes,
                           token: Annotated[str, Depends(oauth2_scheme)]) -> dict:
    auth_value = f'Bearer scope="{security_scopes.scope_str}"' if security_scopes.scopes else "Bearer"
    try:
        payload = decode_token(token, "access")
    except jwt.InvalidTokenError:
        raise HTTPException(401, "Invalid token", headers={"WWW-Authenticate": auth_value})
    granted = set(payload.get("scopes", []))
    missing = [s for s in security_scopes.scopes if s not in granted]
    if missing:
        raise HTTPException(403, f"Missing scopes: {missing}", headers={"WWW-Authenticate": auth_value})
    return {"id": payload["sub"], "role": ROLES.get(payload["sub"], "member"), "scopes": granted}


def require_role(*roles: str):
    async def checker(user: Annotated[dict, Security(get_current_user)]) -> dict:
        if user["role"] not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient role")
        return user
    return checker

AdminUser = Annotated[dict, Security(require_role("admin"), scopes=["templates:admin"])]


@app.get("/messages")
async def read(user: Annotated[dict, Security(get_current_user, scopes=["messages:read"])]) -> dict:
    return {"user": user["id"]}


@app.delete("/templates/{tid}")
async def delete_template(tid: int, admin: AdminUser) -> dict:   # role AND scope
    return {"deleted": tid, "by": admin["id"]}


print(create_token("1", "access", ["templates:admin"])[:20], "…")  # token for manual testing
```

#### Under the hood
- `AdminUser` → `Security(require_role(...), scopes=["templates:admin"])` → `checker` → `Security(get_current_user)`. Scopes **add up downward**, so `get_current_user`'s `SecurityScopes` holds `["templates:admin"]`.
- Swagger's Authorize dialog lists the scopes from `OAuth2PasswordBearer(scopes=...)`; the requested ones are sent in the form's `scope` field (space-separated) to the login route, which decides what to grant.

#### Pitfalls
❌ Role checks inside endpoints (`if user.role != "admin": raise ...`) repeated everywhere. ✅ A `require_role` dependency.

❌ Granting whatever scopes the client asks for at login. ✅ Grant the intersection of requested scopes and what the user is allowed.

❌ Only checking roles and forgetting object-level access (any member can read any conversation by ID). ✅ "Load and authorise" dependencies for each resource.

#### Best practices
- 403 for permission failures, with a `WWW-Authenticate` scope hint when using scopes.
- Keep scope names `resource:action`.
- Write tests for every role × endpoint pair that matters (11.4).

#### Interview questions
<details><summary>1. How do you restrict an endpoint to admins?</summary>

A parameterised dependency `require_role("admin")` that depends on the current user and raises 403 if the role doesn't match, attached as a param or in `dependencies=[...]` (ideally through a module-level alias).
</details>

<details><summary>2. Roles vs scopes?</summary>

Roles describe what a user may do (server-side data). Scopes describe what a specific token may do (granted at login or consent). A read-only integration token for an admin user would have the admin role but only read scopes.
</details>

<details><summary>3. How does `SecurityScopes` get its values?</summary>

FastAPI adds up the `scopes=` of every `Security(...)` on the path from the endpoint down to the dependency that declares `SecurityScopes`, and fills it with that list.
</details>

<details><summary>4. What's object-level authorisation and how do you do it in FastAPI?</summary>

Checking access to a specific resource (this conversation, this message). Use a dependency that loads the resource by path param, checks ownership or membership against the current user, and returns it or raises 404/403.
</details>

<details><summary>5. Should a missing scope be 401 or 403?</summary>

403: the client is authenticated but the token lacks permission. Include `WWW-Authenticate: Bearer scope="..."` to say which scope is needed.
</details>

---

<a id="s8-5"></a>
### 8.5 (Intermediate) CORS with `CORSMiddleware`; `TrustedHostMiddleware`, `HTTPSRedirectMiddleware`

#### Concept
- **CORS**: browsers block JavaScript on `https://app.example.com` from reading responses from `https://api.example.com` unless the API sends `Access-Control-Allow-*` headers. `CORSMiddleware` answers preflight `OPTIONS` requests and adds those headers. It only matters for browsers; curl and servers ignore CORS.
- **`TrustedHostMiddleware`**: rejects requests whose `Host` header isn't in your allowed list (400). Protects against host-header attacks.
- **`HTTPSRedirectMiddleware`**: redirects `http://` → `https://` (and `ws` → `wss`). Usually your load balancer does this instead.
- **`strict_content_type`** (on by default in recent FastAPI): a request body without a `Content-Type` header isn't parsed as JSON. This blocks a CSRF trick where a browser sends a "simple" request that skips the CORS preflight.

#### Code
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

ALLOWED_ORIGINS = ["https://app.example.com", "http://localhost:3000"]   # from Settings
IS_PROD = False

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,          # exact origins; no "*" with credentials
    allow_credentials=True,                 # cookies / Authorization from the browser
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
    expose_headers=["X-Request-ID"],        # headers JS may read from responses
    max_age=600,                            # cache preflight for 10 minutes
)
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com", "*.example.com",
                                                         "localhost", "testserver"])
if IS_PROD:
    app.add_middleware(HTTPSRedirectMiddleware)


@app.get("/conversations")
async def conversations() -> list[dict]:
    return []
```

#### Under the hood
- Preflight: the browser sends `OPTIONS` with `Origin` and `Access-Control-Request-Method`/`-Headers`. `CORSMiddleware` replies 200 with the allow headers (or 400 if not allowed) **without** calling your app. For normal requests it adds `Access-Control-Allow-Origin` when the origin is allowed.
- `allow_origins=["*"]` with `allow_credentials=True` isn't allowed by the CORS spec. Starlette then echoes the request's origin instead of `*`, which effectively allows **every** site with credentials. Don't do it.
- Each `add_middleware` wraps the app **outside** the previous ones (the last added runs first). See 9.5.

#### Pitfalls
❌ `allow_origins=["*"]` plus cookies or auth → any website can make authenticated calls in the user's browser. ✅ An explicit origin list from settings.

❌ Adding CORS after other middleware that may return early (auth middleware returning 401) → those 401s have no CORS headers, and the browser shows a confusing "CORS error". ✅ Add `CORSMiddleware` **last**, so it's outermost.

❌ An unhandled exception becomes a 500 in `ServerErrorMiddleware`, which sits outside CORS, so it has no CORS headers. ✅ Handle expected errors; know this happens when debugging.

#### Best practices
- Origins per environment in settings; use `allow_origin_regex` for preview deployments.
- Keep `allow_methods`/`allow_headers` tight.
- Put `TrustedHostMiddleware` in production with your real host names (`testserver` lets `TestClient` through).

#### Interview questions
<details><summary>1. How do you enable CORS in FastAPI?</summary>

`app.add_middleware(CORSMiddleware, allow_origins=[...], allow_credentials=..., allow_methods=[...], allow_headers=[...])`.
</details>

<details><summary>2. Why can't you combine `allow_origins=["*"]` with credentials?</summary>

The CORS spec forbids a wildcard origin with credentials. Starlette works around it by echoing the request origin, which would let any site make credentialed requests: a security hole.
</details>

<details><summary>3. Does CORS protect your API from non-browser clients?</summary>

No. CORS is enforced by browsers. curl, servers and scripts ignore it. Use auth for access control.
</details>

<details><summary>4. What is a preflight request?</summary>

An automatic `OPTIONS` request the browser sends before "non-simple" requests (custom headers, JSON content type, PUT/DELETE…) to ask whether the real request is allowed. `CORSMiddleware` answers it without calling your endpoint.
</details>

<details><summary>5. What does `TrustedHostMiddleware` protect against?</summary>

Host-header attacks (e.g. poisoned password-reset links or caches) by rejecting requests whose `Host` isn't in the allowed list.
</details>

---

<a id="s8-6"></a>
### 8.6 (Advanced) Rate limiting in FastAPI (slowapi) and verifying webhook signatures in a dependency

#### Concept
- **Rate limiting:** `slowapi` (a port of Flask-Limiter) adds per-route limits with a decorator, using memory or Redis storage. The decorated endpoint must take `request: Request`. You can also write your own limiter as a dependency on top of Redis `INCR` + `EXPIRE`.
- **Webhook signatures:** providers sign the **raw body** with a shared secret (HMAC-SHA256) and send the signature in a header. Verify it in a dependency that reads `await request.body()`, computes the HMAC, compares in constant time and checks a timestamp to stop replays. Raw bytes are needed because re-serialised JSON wouldn't match byte for byte.

#### Code
```python
import hashlib
import hmac
import time
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address, storage_uri="memory://")  # "redis://..." in prod
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
WEBHOOK_SECRET = b"whsec_from_settings"


@app.post("/messages")
@limiter.limit("20/minute")                       # must be BELOW the route decorator
async def send_message(request: Request, body: str) -> dict:
    return {"sent": body}


async def verify_signature(request: Request,
                           x_signature: Annotated[str, Header()],
                           x_timestamp: Annotated[int, Header()]) -> bytes:
    if abs(time.time() - x_timestamp) > 300:
        raise HTTPException(401, "Stale webhook")
    raw = await request.body()                    # exact bytes the provider signed
    expected = hmac.new(WEBHOOK_SECRET, f"{x_timestamp}.".encode() + raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, x_signature):
        raise HTTPException(401, "Bad signature")
    return raw


@app.post("/webhooks/sms-delivery")
async def sms_delivery(raw: Annotated[bytes, Depends(verify_signature)]) -> dict:
    return {"received_bytes": len(raw)}           # parse JSON from raw yourself if needed
```
> Python: **`hmac`** — the standard library for keyed hashes; `hmac.new(key, msg, hashlib.sha256).hexdigest()` computes an HMAC-SHA256 as hex, and `hmac.compare_digest` compares in constant time.
>
> Python: **`hashlib`** — the standard library for hash functions such as SHA-256.
>
> Python: **`time.time()`** — the current Unix time in seconds.
>
> Python: **`abs(x)`** — the absolute value.
>
> Python: **`str.encode()`** — converts text to bytes (UTF-8 by default).
>
> Python: **bytes literal** (`b"..."`) — a sequence of raw bytes rather than text.

#### Under the hood
- `@limiter.limit` wraps your endpoint and finds `request` among its arguments to compute the key. That's why the parameter is required and the decorator must sit **under** `@app.post`, so FastAPI registers the wrapped function. `functools.wraps` keeps the signature visible to FastAPI.
- Starlette caches the body on the `Request`. FastAPI shares that cache, so reading `await request.body()` in a dependency and also declaring a body model on the endpoint works.

#### Pitfalls
❌ In-memory rate-limit storage with several workers or replicas → each process counts separately (effective limit = limit × processes). ✅ Redis storage.

❌ `get_remote_address` behind a proxy → every request seems to come from the proxy IP. ✅ Run Uvicorn with `--proxy-headers --forwarded-allow-ips=<proxy ip>`, or key by user ID or API key.

❌ Verifying a webhook against `json.dumps(parsed_body)` → key order and whitespace differ. ✅ The raw bytes.

❌ `expected == x_signature` → timing leak. ✅ `hmac.compare_digest`.

#### Best practices
- Rate-limit login, signup, password reset and message sending more strictly than reads.
- Return 429 with `Retry-After`.
- Make webhook handlers idempotent (store the provider's event ID) because providers retry.

#### Interview questions
<details><summary>1. How would you add rate limiting to a FastAPI app?</summary>

`slowapi`: create a `Limiter` with a key function and Redis storage, set `app.state.limiter`, register the `RateLimitExceeded` handler, decorate routes with `@limiter.limit("20/minute")` (they must take `request: Request`). Or write a Redis-backed dependency yourself.
</details>

<details><summary>2. Why must rate-limit counters live in Redis in production?</summary>

Each worker process and replica has its own memory; counters must be shared to enforce one limit.
</details>

<details><summary>3. How do you verify a webhook signature in FastAPI?</summary>

A dependency takes `Request` and the signature/timestamp headers, reads `await request.body()`, computes the HMAC with the shared secret, compares with `hmac.compare_digest`, rejects stale timestamps, and returns the raw body or parsed event.
</details>

<details><summary>4. Why use the raw body and not the parsed JSON?</summary>

The provider signed the exact bytes. Re-serialising parsed JSON can change whitespace, key order or number formats and break the signature.
</details>

<details><summary>5. How do you stop webhook replay attacks?</summary>

Include a timestamp in the signed data and reject old ones (e.g. older than 5 minutes), and store processed event IDs to ignore duplicates.
</details>

---

### ✅ You can now…
- [ ] Choose and use the right `fastapi.security` class for each kind of client.
- [ ] Hash passwords with Argon2 and build a JWT access + refresh flow.
- [ ] Write `get_current_user` / `get_current_active_user` and share them through aliases.
- [ ] Combine role checks, OAuth2 scopes and object-level checks.
- [ ] Configure CORS, trusted hosts and HTTPS redirects correctly.
- [ ] Add rate limits and verify webhook signatures in dependencies.

---

<a id="part-9"></a>
## Part 9 — Middleware, lifespan & app state

This Part covers code that runs around **every** request (middleware) and around the **whole app's life** (lifespan), and where to keep shared objects (`app.state`, lifespan state, lifespan dependencies).

<a id="s9-1"></a>
### 9.1 (Intermediate) `lifespan`: opening/closing DB pools, HTTP clients, caches

#### Concept
Some resources should be created **once per process** and closed cleanly: DB engines, `httpx.AsyncClient`, Redis pools, ML models, caches. FastAPI gives you three ways:

| Way | How | Use |
|---|---|---|
| **`lifespan` context manager** (standard) | `FastAPI(lifespan=fn)`; code before `yield` = startup, after = shutdown | App-wide setup: pools, clients, checking settings, warming caches |
| **Lifespan state** | `yield {"http": client}` from lifespan → read `request.state.http` | Sharing those objects with requests without globals |
| **Lifespan-scoped dependency** (recent FastAPI) | `Depends(get_http, scope="lifespan")` | Typed injection of a shared resource; setup at startup, cleanup at shutdown |
| ~~`@app.on_event("startup")`~~ | Old style | **Deprecated**; you'll still see it in older code and interviews |

#### Code
```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated, TypedDict

import httpx
from fastapi import Depends, FastAPI, Request


class AppState(TypedDict):
    http: httpx.AsyncClient
    banned_words: set[str]


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[AppState]:
    http = httpx.AsyncClient(timeout=5.0)               # startup
    banned = {"spam", "scam"}                           # e.g. loaded from DB/file
    print("startup complete")
    yield {"http": http, "banned_words": banned}        # → request.state.http, ...
    await http.aclose()                                 # shutdown
    print("shutdown complete")


app = FastAPI(lifespan=lifespan)


@app.get("/link-preview")
async def link_preview(url: str, request: Request) -> dict:
    client: httpx.AsyncClient = request.state.http
    resp = await client.head(url, follow_redirects=True)
    return {"status": resp.status_code, "type": resp.headers.get("content-type")}


# Alternative: a lifespan-scoped dependency (runs once at startup, shared by all requests)
async def get_template_cache() -> AsyncIterator[dict[str, str]]:
    cache = {"welcome": "Hi {name}!"}                   # e.g. load all templates
    yield cache
    cache.clear()                                       # runs at shutdown

TemplateCache = Annotated[dict[str, str], Depends(get_template_cache, scope="lifespan")]


@app.get("/templates/{name}/render")
async def render(name: str, user: str, cache: TemplateCache) -> dict:
    return {"text": cache.get(name, "").format(name=user)}
```
> Python: **`TypedDict`** — a type for dicts with fixed, typed keys (`state["http"]` is known to be an `AsyncClient`).
>
> Python: **`str.format(**kw)`** — fills `{name}` placeholders in a string with the given values.
>
> Python: **`httpx`** — an HTTP client library with both sync and async APIs; `AsyncClient` reuses connections and must be closed.

Old style, for recognition only:
```python
from fastapi import FastAPI

app = FastAPI()

@app.on_event("startup")          # ❌ deprecated: use lifespan
async def startup() -> None:
    app.state.ready = True
```

#### Under the hood
- Uvicorn sends ASGI `lifespan.startup` once per **worker process**. Starlette enters your context manager. If startup raises, the worker exits and never serves traffic (good: fail fast). On `lifespan.shutdown` (SIGTERM), the code after `yield` runs.
- A dict yielded from lifespan becomes the **lifespan state**. Starlette copies it (shallowly) into each request's `request.state`, so the objects are shared but adding new keys per request doesn't leak to other requests.
- Lifespan-scoped dependencies are entered during startup and their teardowns are run at shutdown. In routes they're just cached values.
- `TestClient` runs lifespan **only when used as a context manager** (`with TestClient(app) as c:`). `httpx.AsyncClient(transport=ASGITransport(app))` doesn't run it at all; use `asgi-lifespan`'s `LifespanManager` or call lifespan yourself (11.2).
- Lifespan of **mounted sub-apps** isn't run by the parent; only the main app's lifespan runs.

#### Pitfalls
❌ Creating `httpx.AsyncClient()` inside every request → no connection reuse, slow TLS handshakes, leaked sockets if you forget to close. ✅ One client in lifespan.

❌ Mixing `lifespan=` with `@app.on_event` → when `lifespan` is set, `on_event` handlers are **ignored**. ✅ Only lifespan.

❌ Heavy blocking work at startup (loading a large model with sync I/O) is fine; the same work inside a request isn't.

❌ Tests using `TestClient(app)` without `with` → lifespan never ran → `request.state.http` raises `AttributeError`. ✅ `with TestClient(app) as client:`.

#### Best practices
- One lifespan per app that composes smaller ones (`async with db_lifespan(app), http_lifespan(app): yield`).
- Prefer lifespan state or lifespan-scoped dependencies over module globals; they're easy to replace in tests.
- Load and check settings at startup so a misconfigured deploy fails right away.

#### Interview questions
<details><summary>1. What is the lifespan function and why did it replace `on_event`?</summary>

An async context manager passed as `FastAPI(lifespan=...)`: code before `yield` runs at startup, after at shutdown. It keeps setup and teardown of a resource together in one scope (startup variables are visible at shutdown), supports `async with`, and matches the ASGI lifespan protocol. `on_event` is deprecated, and ignored when `lifespan` is set.
</details>

<details><summary>2. How do you share an `httpx.AsyncClient` across requests?</summary>

Create it in lifespan and either yield it in the lifespan state (`request.state.http`), store it on `app.state`, or provide it through a `Depends(..., scope="lifespan")` dependency; close it after `yield`.
</details>

<details><summary>3. How often does lifespan run with 4 Uvicorn workers?</summary>

4 times: once per worker process. Each has its own pools and clients.
</details>

<details><summary>4. Why might lifespan not run in your tests?</summary>

`TestClient` only runs it when used as a context manager, and `httpx.AsyncClient` with `ASGITransport` never runs it. Use `with TestClient(app)` or `asgi-lifespan`'s `LifespanManager`.
</details>

<details><summary>5. What happens if startup code raises?</summary>

The worker reports a lifespan startup failure and exits without serving requests, which is what you want for bad config or an unreachable dependency at boot.
</details>

<details><summary>6. What's a lifespan-scoped dependency?</summary>

A dependency declared with `Depends(dep, scope="lifespan")` (recent FastAPI). It runs once at app startup, all requests get the same value, and its `yield` cleanup runs at shutdown. It gives typed DI for shared resources without `app.state`.
</details>

---

<a id="s9-2"></a>
### 9.2 (Intermediate) `app.state` and `request.state`

#### Concept
| | `app.state` | `request.state` |
|---|---|---|
| Lifetime | Process (all requests) | One request |
| Typical contents | Engine, clients, limiter, loaded config | Request ID, current user (set by middleware), start time, lifespan state copies |
| Access | `request.app.state.x`, or `app.state.x` | `request.state.x` |
| Typing | Untyped attribute bag | Untyped attribute bag |

Both are Starlette `State` objects: you can set any attribute on them. Prefer dependencies for anything endpoints need (typed and overridable); use `state` for plumbing between middleware, lifespan and dependencies.

#### Code
```python
import time
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    app.state.message_counter = 0                 # process-wide (per worker!)
    yield


app = FastAPI(lifespan=lifespan)


@app.middleware("http")
async def mark_start(request: Request, call_next):
    request.state.started_at = time.perf_counter()   # per-request
    request.state.client_version = request.headers.get("x-client-version", "unknown")
    return await call_next(request)


def get_client_version(request: Request) -> str:  # turn state into a typed dependency
    return request.state.client_version


@app.post("/messages")
async def send(request: Request,
               version: Annotated[str, Depends(get_client_version)]) -> dict:
    request.app.state.message_counter += 1
    elapsed = time.perf_counter() - request.state.started_at
    return {"count_this_worker": request.app.state.message_counter,
            "client_version": version, "elapsed_ms": round(elapsed * 1000, 2)}
```
> Python: **`round(x, n)`** — rounds a number to `n` decimal places.

#### Under the hood
- `request.state` is stored in `scope["state"]`, a dict shared by all the ASGI layers that handle that request. That's how middleware and endpoints (and the lifespan state copy) see the same values, including pure ASGI middleware that writes `scope["state"]` directly.
- `app.state` lives on the Starlette app object; with several workers each process has its own.

#### Pitfalls
❌ Using `app.state` as a shared counter or cache across workers → each worker has its own copy, and concurrent updates aren't atomic. ✅ Redis or the DB for shared mutable state.

❌ Reading `request.state.user` in many endpoints → untyped, and easy to break by reordering middleware. ✅ Wrap it in a dependency (`get_client_version` above).

#### Best practices
- `app.state`: read-mostly objects set in lifespan.
- `request.state`: values computed by middleware, exposed to endpoints through small dependencies.

#### Interview questions
<details><summary>1. Difference between `app.state` and `request.state`?</summary>

`app.state` lives for the process and is shared by all requests (one copy per worker). `request.state` lives for one request and is shared between the middleware, dependencies and endpoint handling it.
</details>

<details><summary>2. How does middleware pass data to an endpoint?</summary>

By setting attributes on `request.state` (stored in the ASGI scope). The endpoint or a dependency reads them, ideally through a dependency so it's typed and overridable.
</details>

<details><summary>3. Is `app.state` safe for counters?</summary>

No. It isn't shared across worker processes or replicas, and read-modify-write isn't atomic. Use Redis or the DB.
</details>

<details><summary>4. Why wrap `request.state` access in dependencies?</summary>

Type safety, a single place to change, test overrides, and it shows clearly which endpoints rely on what.
</details>

---

<a id="s9-3"></a>
### 9.3 (Advanced) Writing custom middleware: `@app.middleware("http")`, `BaseHTTPMiddleware`, pure ASGI

#### Concept
| Style | Shape | Pros | Cons |
|---|---|---|---|
| `@app.middleware("http")` | `async def mw(request, call_next)` | Shortest to write | Built on `BaseHTTPMiddleware`, so it shares its drawbacks; HTTP only (no WebSockets) |
| `BaseHTTPMiddleware` subclass | `async def dispatch(self, request, call_next)` | Reusable class with config | Extra overhead per request (runs the app in a task and streams through memory channels); HTTP only; changing the response body is awkward |
| **Pure ASGI** | `async def __call__(self, scope, receive, send)` | Fastest; sees WebSockets and lifespan; works with streaming; can wrap `receive`/`send` | More code; you work with raw ASGI messages |

Use the decorator or `BaseHTTPMiddleware` for simple header or logging work in apps without heavy streaming. Use **pure ASGI** for library-quality middleware, streaming/SSE/WebSockets, or anything performance-sensitive.

#### Code
```python
import time

from fastapi import FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware, RequestResponseEndpoint
from starlette.responses import Response
from starlette.types import ASGIApp, Message, Receive, Scope, Send

app = FastAPI()


@app.middleware("http")                                    # 1. decorator
async def add_api_version(request: Request, call_next: RequestResponseEndpoint) -> Response:
    response = await call_next(request)
    response.headers["X-API-Version"] = "1"
    return response


class MaintenanceMiddleware(BaseHTTPMiddleware):           # 2. class-based
    def __init__(self, app: ASGIApp, enabled: bool = False) -> None:
        super().__init__(app)
        self.enabled = enabled

    async def dispatch(self, request: Request, call_next: RequestResponseEndpoint) -> Response:
        if self.enabled and request.url.path != "/health":
            return Response("Down for maintenance", status_code=503)   # short-circuit
        return await call_next(request)


class TimingMiddleware:                                     # 3. pure ASGI
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":                         # pass websocket/lifespan through
            await self.app(scope, receive, send)
            return
        start = time.perf_counter()

        async def send_wrapper(message: Message) -> None:
            if message["type"] == "http.response.start":    # headers are still editable here
                ms = (time.perf_counter() - start) * 1000
                message.setdefault("headers", []).append((b"server-timing", f"app;dur={ms:.1f}".encode()))
            await send(message)

        await self.app(scope, receive, send_wrapper)


app.add_middleware(MaintenanceMiddleware, enabled=False)
app.add_middleware(TimingMiddleware)


@app.get("/health")
async def health() -> dict:
    return {"ok": True}
```
> Python: **`dict.setdefault(key, default)`** — returns the value for `key`, first inserting `default` if the key is missing.
>
> Python: **nested function** — a `def` inside another function; here `send_wrapper` can use `start` and `send` from the outer function.

#### Under the hood
- `add_middleware` stores `Middleware(cls, **options)` in `app.user_middleware`. The stack is built (once) on the first request, and adding middleware after the app has started raises an error.
- `BaseHTTPMiddleware.call_next` runs the rest of the app in a separate task and passes the body back through a memory stream. This is why it costs more and why, historically, it caused problems with `contextvars` set downstream and with streaming responses (many are fixed in recent Starlette, but the overhead remains).
- In pure ASGI middleware you change requests by wrapping `receive`, and responses by wrapping `send`: headers in `http.response.start`, body chunks in `http.response.body`.

#### Pitfalls
❌ Reading `await request.body()` in `BaseHTTPMiddleware` for logging → buffers every upload into memory. ✅ Log only metadata, or use a custom `APIRoute` (12.1) for body logging on specific routes.

❌ Expecting `@app.middleware("http")` to run for WebSockets. ✅ Pure ASGI middleware that handles `scope["type"] == "websocket"`.

❌ Catching exceptions in middleware to "handle" HTTP errors. `HTTPException` is already turned into a response by `ExceptionMiddleware` (inside yours), so you'll only see real crashes. ✅ Use exception handlers (Part 6).

#### Best practices
- Keep middleware light and generic; per-route logic goes in dependencies.
- Pure ASGI for anything reusable, or anything that touches streaming or WebSockets.
- Always pass non-HTTP scopes through unchanged.

#### Interview questions
<details><summary>1. What are the ways to write middleware in FastAPI?</summary>

`@app.middleware("http")` functions, `BaseHTTPMiddleware` subclasses with `dispatch(request, call_next)`, and pure ASGI classes with `__call__(scope, receive, send)`, added via `app.add_middleware`.
</details>

<details><summary>2. Why prefer pure ASGI middleware over `BaseHTTPMiddleware`?</summary>

Less overhead (no extra task or memory stream per request), it works with WebSockets and lifespan, it streams naturally, and it avoids the historical context-variable and streaming issues of `BaseHTTPMiddleware`.
</details>

<details><summary>3. How do you add a response header in pure ASGI middleware?</summary>

Wrap `send`; when `message["type"] == "http.response.start"`, append `(name_bytes, value_bytes)` to `message["headers"]` before forwarding it.
</details>

<details><summary>4. Middleware or dependency for authentication?</summary>

Usually a dependency: per-route, documented in OpenAPI, overridable in tests, gives the endpoint a typed user. Middleware fits global gates that need no per-route detail (e.g. an IP allowlist).
</details>

<details><summary>5. Can middleware short-circuit a request?</summary>

Yes: return a response without calling `call_next` (or without calling `self.app` in ASGI), as the maintenance middleware does.
</details>

---

<a id="s9-4"></a>
### 9.4 (Advanced) Request IDs, timing and logging middleware with `contextvars`

#### Concept
To trace one request through your logs, give each request an ID (reuse the incoming `X-Request-ID` from the load balancer, or create one), return it in the response, and include it in **every log line**, including logs from deep in services that don't know about `Request`.

`contextvars.ContextVar` is the tool: a variable whose value is local to the current async task (and copied into tasks it starts). Set it once in middleware; read it anywhere in that request. A `logging.Filter` adds it to every log record.

#### Code
```python
import logging
import time
from contextvars import ContextVar
from uuid import uuid4

from fastapi import FastAPI
from starlette.types import ASGIApp, Message, Receive, Scope, Send

request_id_var: ContextVar[str] = ContextVar("request_id", default="-")


class RequestIdFilter(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        record.request_id = request_id_var.get()           # add the field to every record
        return True


logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s %(levelname)s [%(request_id)s] %(name)s: %(message)s")
for handler in logging.getLogger().handlers:
    handler.addFilter(RequestIdFilter())
log = logging.getLogger("app.access")


class RequestContextMiddleware:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        headers = dict(scope["headers"])
        rid = headers.get(b"x-request-id", b"").decode()[:64] or uuid4().hex
        token = request_id_var.set(rid)
        start, status = time.perf_counter(), 500

        async def send_wrapper(message: Message) -> None:
            nonlocal status
            if message["type"] == "http.response.start":
                status = message["status"]
                message.setdefault("headers", []).append((b"x-request-id", rid.encode()))
            await send(message)
        try:
            await self.app(scope, receive, send_wrapper)
        finally:
            log.info("%s %s %s %.1fms", scope["method"], scope["path"], status,
                     (time.perf_counter() - start) * 1000)
            request_id_var.reset(token)


app = FastAPI()
app.add_middleware(RequestContextMiddleware)


@app.post("/messages")
async def send_message(body: str) -> dict:
    logging.getLogger("app.messages").info("sending message of %d chars", len(body))
    return {"request_id": request_id_var.get()}            # same ID, no Request needed
```
> Python: **`contextvars.ContextVar`** — a variable whose value is separate for each async task/context; `.set()` returns a token, `.get()` reads, `.reset(token)` restores the old value.
>
> Python: **`logging.Filter`** — a class whose `filter(record)` can change or drop log records; here it adds `request_id`.
>
> Python: **`nonlocal`** — lets a nested function assign to a variable of the enclosing function.
>
> Python: **`bytes.decode()`** — converts bytes to text (UTF-8 by default).
>
> Python: **`%` log formatting** (`"%s %d"`) — logging fills the placeholders only if the message is actually emitted.

Output:
```text
2026-01-01 12:00:00 INFO [3f2a…] app.messages: sending message of 5 chars
2026-01-01 12:00:00 INFO [3f2a…] app.access: POST /messages 200 2.3ms
```

#### Under the hood
- Each request runs in its own task, with a **copy** of the context. A value set in pure ASGI middleware is visible to everything downstream in the same task: dependencies, endpoint, `def` endpoints (AnyIO copies the context into worker threads) and tasks created with `asyncio.create_task`.
- `reset(token)` in `finally` restores the old value, which matters if the server reuses contexts.
- Recent FastAPI also has built-in OpenTelemetry support (`FastAPI(telemetry={...})`) for distributed tracing; request-ID logging is still useful next to it.

#### Pitfalls
❌ Setting the ContextVar inside a `BaseHTTPMiddleware` and reading it in a **different** middleware above it → it doesn't flow upward, because changes made in a child context are not visible to the parent. ✅ Set it in the outermost pure ASGI middleware.

❌ Trusting an incoming `X-Request-ID` without limits → log injection or huge values. ✅ Limit its length and characters (the `[:64]` above), or only accept it from your proxy.

❌ A global variable (`CURRENT_REQUEST_ID = ...`) → overwritten by concurrent requests. ✅ `ContextVar`.

#### Best practices
- Put the request ID in error responses (Part 6) and in logs; use structured (JSON) logs in production.
- Add the user ID to the context after authentication (a dependency can `set` another ContextVar).
- Put the request-context middleware outermost so its timing includes everything.

#### Interview questions
<details><summary>1. How do you add a request ID to every log line in FastAPI?</summary>

A pure ASGI middleware reads or creates the ID, stores it in a `ContextVar`, adds an `X-Request-ID` response header and resets the var at the end. A `logging.Filter` copies `request_id_var.get()` into every record, and the formatter prints it.
</details>

<details><summary>2. Why `contextvars` and not a global or thread-local?</summary>

Many requests run at the same time on one thread with asyncio, so globals and thread-locals would be shared. A `ContextVar` is separate for each task/context and flows into awaited code, child tasks and thread-pool calls.
</details>

<details><summary>3. Does a ContextVar set in middleware reach a `def` endpoint running in a thread?</summary>

Yes. Starlette/AnyIO copy the current context into the worker thread.
</details>

<details><summary>4. How do you measure request duration accurately?</summary>

`time.perf_counter()` at the start of the outermost middleware, then log in `finally` after the app returns (or measure at `http.response.start` for time to first byte).
</details>

---

<a id="s9-5"></a>
### 9.5 (Intermediate) `GZipMiddleware` and middleware order

#### Concept
`GZipMiddleware` compresses responses when the client sends `Accept-Encoding: gzip` and the body is larger than `minimum_size` (500 bytes by default). Current Starlette skips content types that don't benefit, such as images, archives and **`text/event-stream`** (so SSE isn't held up by buffering), via `exclude_content_types`.

**Order rule:** each `app.add_middleware()` wraps everything added before it, so the **last added runs first** (outermost) on the request and last on the response. With `FastAPI(middleware=[...])`, the **first** in the list is outermost.

```mermaid
flowchart LR
    R[Request] --> SE[ServerErrorMiddleware] --> C[CORS<br/>added last] --> RC[RequestContext] --> G[GZip<br/>added first] --> EX[ExceptionMiddleware] --> RT[Router]
```

#### Code
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from starlette.middleware import Middleware

from starlette.types import ASGIApp, Receive, Scope, Send


class Tag:                                    # tiny pure-ASGI middleware that logs order
    def __init__(self, app: ASGIApp, name: str) -> None:
        self.app, self.name = app, name

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] == "http":
            print("enter", self.name)
        await self.app(scope, receive, send)


app = FastAPI()
app.add_middleware(GZipMiddleware, minimum_size=1000, compresslevel=6)  # innermost
app.add_middleware(Tag, name="request-context")
app.add_middleware(CORSMiddleware, allow_origins=["https://app.example.com"])  # outermost

# Same order, declared as a list (first = outermost):
app2 = FastAPI(middleware=[
    Middleware(CORSMiddleware, allow_origins=["https://app.example.com"]),
    Middleware(Tag, name="request-context"),
    Middleware(GZipMiddleware, minimum_size=1000, compresslevel=6),
])


@app.get("/conversations/{cid}/messages")
async def big(cid: int) -> list[dict]:
    return [{"id": i, "body": "x" * 100} for i in range(100)]   # ~13 KB → gzipped
```
> Python: **string repetition** (`"x" * 100`) — repeats a string 100 times.

#### Under the hood
- `build_middleware_stack()` does `for cls, args, kwargs in reversed(middleware): app = cls(app, ...)`, so the first item of the list ends up outermost. `add_middleware` **inserts at position 0**, which is why the last call is outermost.
- GZip waits for the first body chunk. If the response is small (below `minimum_size`) and finished, it's sent uncompressed; otherwise headers are rewritten (`Content-Encoding: gzip`, `Vary: Accept-Encoding`, `Content-Length` removed) and chunks are compressed as they stream.

#### Pitfalls
❌ CORS added before (inside) a middleware that can return early → the early responses have no CORS headers. ✅ CORS outermost (added last).

❌ Compressing already-compressed or tiny responses → wasted CPU. ✅ Sensible `minimum_size`; rely on the default excluded types.

❌ Double compression when a reverse proxy (nginx, CDN) also compresses. ✅ Compress in one place, usually the proxy.

#### Best practices
- Typical order, outermost → innermost: CORS → TrustedHost/HTTPS redirect → request context/logging → rate limit → GZip → app.
- `compresslevel` 5–6 gives most of the size saving for much less CPU than 9.
- Write down your middleware order in `create_app()` with comments.

#### Interview questions
<details><summary>1. In what order does FastAPI run middleware?</summary>

The last added with `add_middleware` runs first on the way in (outermost) and last on the way out. With `FastAPI(middleware=[...])`, the first item is outermost. `ServerErrorMiddleware` is always outermost and `ExceptionMiddleware` innermost.
</details>

<details><summary>2. Where should `CORSMiddleware` go and why?</summary>

Outermost (added last), so every response, including early returns from other middleware, gets CORS headers and preflights are answered before other processing.
</details>

<details><summary>3. When does `GZipMiddleware` compress?</summary>

When the client sends `Accept-Encoding: gzip`, the body exceeds `minimum_size`, and the content type isn't excluded (images, archives, SSE…).
</details>

<details><summary>4. Should you gzip in FastAPI or at the proxy?</summary>

Usually at the reverse proxy or CDN, which is faster and keeps CPU off the Python workers. Use `GZipMiddleware` when no proxy compresses for you. Never both.
</details>

---

### ✅ You can now…
- [ ] Manage process-wide resources with `lifespan`, lifespan state and lifespan-scoped dependencies.
- [ ] Use `app.state` and `request.state` appropriately.
- [ ] Write middleware in all three styles and choose between them.
- [ ] Add request IDs, timing and request-aware logging with `contextvars`.
- [ ] Order middleware correctly and configure GZip.

---

<a id="part-10"></a>
## Part 10 — Async features

This Part covers background work, real-time channels (WebSockets, SSE), outgoing HTTP calls, file uploads and concurrency inside a request: the features that make the messaging API feel alive.

<a id="s10-1"></a>
### 10.1 (Intermediate) `BackgroundTasks`: how it works, its limits, when to switch to a real task queue

#### Concept
`BackgroundTasks` runs functions **after the response has been sent**, in the same process. The client doesn't wait for them. Use it for small fire-and-forget work tied to a request: send a notification email, write an audit row, invalidate a cache.

| | `BackgroundTasks` | Task queue (Celery, ARQ, Dramatiq, RQ, Taskiq) |
|---|---|---|
| Runs in | The same Uvicorn worker, after the response | Separate worker processes |
| Survives a crash or redeploy | ❌ Lost | ✅ Persisted in the broker |
| Retries / scheduling | ❌ | ✅ |
| Result tracking | ❌ | ✅ |
| CPU-heavy work | ❌ Slows the API worker | ✅ Isolated |
| Setup | None | Broker (Redis/RabbitMQ) + workers |
| Good for | Under a second, OK to lose occasionally | Must happen, slow, heavy, scheduled |

#### Code
```python
import asyncio
import logging
from typing import Annotated

from fastapi import BackgroundTasks, Depends, FastAPI, status

log = logging.getLogger("app.notify")
app = FastAPI()


def write_audit(user_id: int, action: str) -> None:            # sync → run in thread pool
    log.warning("audit user=%s action=%s", user_id, action)


async def push_notification(recipient_ids: list[int], preview: str) -> None:  # async → on the loop
    await asyncio.sleep(0.1)                                     # e.g. call a push provider
    log.warning("pushed %r to %s", preview, recipient_ids)


def get_notifier(bg: BackgroundTasks) -> BackgroundTasks:       # dependencies can add tasks too
    bg.add_task(write_audit, 0, "request-start")
    return bg


@app.post("/conversations/{cid}/messages", status_code=status.HTTP_202_ACCEPTED)
async def send_message(cid: int, body: str, background: BackgroundTasks,
                       _: Annotated[BackgroundTasks, Depends(get_notifier)]) -> dict:
    message_id = 123                                             # saved to DB here
    background.add_task(push_notification, [2, 3], body[:30])   # same object as in the dependency
    background.add_task(write_audit, 1, f"sent {message_id}")
    return {"id": message_id}                                    # client gets this immediately
```
> Python: **`%r`** — a format placeholder that inserts `repr(value)` (with quotes for strings).

#### Under the hood
- FastAPI creates **one** `BackgroundTasks` per request and passes the same object to the endpoint and every dependency that asks for it. After your function returns, it's attached to the response (`response.background`).
- Starlette's `Response.__call__` sends the whole body, **then** awaits each task in order: `async def` ones on the loop, `def` ones in the thread pool. In current FastAPI (default dependency scope), yield-dependency teardown runs **after** the background tasks.
- The connection (and the worker's slot for that request) stays busy until the tasks finish. With `BaseHTTPMiddleware` in the stack, background tasks may delay the middleware's completion too.
- If a task raises, the error is logged and later tasks in the list **don't run**. The client already has its response.

#### Pitfalls
❌ Long or CPU-heavy work (video transcoding, sending 10 000 emails) in `BackgroundTasks` → it blocks or slows the worker and is lost on redeploy. ✅ A task queue.

❌ Passing the request's DB session or ORM objects into the task. ✅ Pass IDs; open a fresh session inside the task.

❌ Assuming the task runs if the server is shutting down. Uvicorn's graceful shutdown waits a limited time. ✅ Use a queue for anything that must happen.

#### Best practices
- Keep tasks short and idempotent, and wrap them in `try/except` with logging.
- Return 202 Accepted when the main work happens later.
- Move to ARQ/Taskiq (async) or Celery as soon as you need retries, schedules or guarantees.

#### Interview questions
<details><summary>1. When do `BackgroundTasks` run?</summary>

After the response body has been sent, in the same worker process, in the order they were added. In current FastAPI, before yield-dependency teardown with the default scope.
</details>

<details><summary>2. What are the limits of `BackgroundTasks`?</summary>

No persistence (lost on crash or redeploy), no retries, scheduling or results, they share the worker's CPU and event loop, and an exception stops the remaining tasks.
</details>

<details><summary>3. When do you switch to Celery/ARQ/etc.?</summary>

When the work is slow or CPU-heavy, must not be lost, needs retries or scheduling, or must scale separately from the API.
</details>

<details><summary>4. Can dependencies add background tasks?</summary>

Yes. They declare `BackgroundTasks` and get the same per-request object as the endpoint.
</details>

<details><summary>5. Sync or async task functions?</summary>

Both work: async tasks run on the event loop (must not block), sync tasks run in the thread pool.
</details>

---

<a id="s10-2"></a>
### 10.2 (Advanced) WebSockets: connect, receive, send, broadcast, auth, disconnect handling

#### Concept
A WebSocket is a long-lived, two-way connection. In FastAPI: `@app.websocket(path)` with a `websocket: WebSocket` parameter, `await websocket.accept()`, then a loop of `receive_*` / `send_*` until `WebSocketDisconnect` is raised.

- **Auth:** browsers can't set an `Authorization` header on WebSockets. Use a token in the **query string** (or a cookie, or the first message), checked **before** `accept()`. Reject with `WebSocketException(code=1008)`.
- **Broadcast:** keep a connection manager (`conversation_id → set of sockets`). It only knows the sockets in **its own process**. With several workers or replicas, publish through Redis pub/sub so every process can deliver to its local sockets.
- Dependencies (`Depends`, `Query`, `Header`, `Cookie`) work in WebSocket routes too.

#### Code
```python
import asyncio
from collections import defaultdict
from typing import Annotated

from fastapi import (Depends, FastAPI, Query, WebSocket, WebSocketDisconnect,
                     WebSocketException, status)

app = FastAPI()
TOKENS = {"tok-ana": 1, "tok-bo": 2}


class ConnectionManager:
    def __init__(self) -> None:
        self.rooms: defaultdict[int, set[WebSocket]] = defaultdict(set)

    async def connect(self, cid: int, ws: WebSocket) -> None:
        await ws.accept()
        self.rooms[cid].add(ws)

    def disconnect(self, cid: int, ws: WebSocket) -> None:
        self.rooms[cid].discard(ws)

    async def broadcast(self, cid: int, payload: dict) -> None:
        sockets = list(self.rooms[cid])
        results = await asyncio.gather(*(ws.send_json(payload) for ws in sockets),
                                       return_exceptions=True)
        for ws, result in zip(sockets, results):
            if isinstance(result, Exception):          # dead socket: drop it
                self.disconnect(cid, ws)


manager = ConnectionManager()


async def ws_user(token: Annotated[str | None, Query()] = None) -> int:
    if token not in TOKENS:
        raise WebSocketException(code=status.WS_1008_POLICY_VIOLATION, reason="Invalid token")
    return TOKENS[token]


@app.websocket("/ws/conversations/{cid}")
async def conversation_ws(websocket: WebSocket, cid: int,
                          user_id: Annotated[int, Depends(ws_user)]) -> None:
    await manager.connect(cid, websocket)
    await manager.broadcast(cid, {"type": "joined", "user_id": user_id})
    try:
        while True:
            data = await websocket.receive_json()      # {"body": "..."}
            await manager.broadcast(cid, {"type": "message", "from": user_id,
                                          "body": str(data.get("body", ""))[:2000]})
    except WebSocketDisconnect:
        manager.disconnect(cid, websocket)
        await manager.broadcast(cid, {"type": "left", "user_id": user_id})
```
> Python: **`defaultdict(set)`** (`collections`) — a dict that creates an empty `set` for a key the first time you access it.
>
> Python: **`set.discard(x)`** — removes `x` if present, without error if it isn't.
>
> Python: **`zip(a, b)`** — pairs items from several iterables, position by position.
>
> Python: **`*(generator)` in a call** — unpacks the items as separate positional arguments.
>
> Python: **`while True`** — a loop that runs until something inside it `break`s, `return`s or raises.

Client (browser): `new WebSocket("wss://api.example.com/ws/conversations/10?token=tok-ana")`.

#### Under the hood
- ASGI WebSocket events: `websocket.connect` → your `accept()` sends `websocket.accept`; `receive_*` awaits `websocket.receive`; a `websocket.disconnect` event becomes `WebSocketDisconnect(code)`.
- Raising `WebSocketException` **before** accepting makes the server reject the handshake (HTTP 403 to the client); after accepting, it closes with that code.
- Each connection holds one coroutine in the worker for its whole life. Thousands are fine (they're cheap while waiting), but they don't move between processes.
- `@app.middleware("http")` and `BaseHTTPMiddleware` don't run for WebSockets; pure ASGI middleware does. `CORSMiddleware` doesn't apply either: check the `Origin` header yourself if needed.

#### Pitfalls
❌ An in-memory manager with `--workers 4` → users on different workers can't see each other's messages. ✅ Redis pub/sub (or another broker): every worker subscribes in lifespan and forwards to its local sockets.

❌ Not catching `WebSocketDisconnect` → noisy errors and stale sockets in the manager. ✅ `try/except WebSocketDisconnect` plus cleanup (and `finally` for other errors).

❌ Accepting first and then checking auth. ✅ Check before `accept()`.

❌ A slow client blocking the broadcast loop for everyone. ✅ Send concurrently (`gather`) with timeouts, or a per-connection send queue.

#### Best practices
- Validate incoming messages with Pydantic (`Model.model_validate(await ws.receive_json())`).
- Send heartbeats (ping messages) so proxies don't close idle connections.
- Use short-lived, single-purpose tokens in the query string (it can end up in access logs).

#### Interview questions
<details><summary>1. How do you authenticate a WebSocket in FastAPI?</summary>

Browsers can't send custom headers, so pass a token in the query string (or cookie / first message) and validate it in a dependency before `accept()`. On failure raise `WebSocketException(code=1008)`.
</details>

<details><summary>2. How do you detect a client disconnect?</summary>

`receive_*` raises `WebSocketDisconnect` when the client goes away. Catch it, remove the socket from your manager and run any cleanup.
</details>

<details><summary>3. How do you broadcast across multiple workers or servers?</summary>

Each process keeps only its local connections. Publish messages to a broker (Redis pub/sub, NATS…). A subscriber task started in lifespan in each process forwards them to its local sockets.
</details>

<details><summary>4. Does HTTP middleware run for WebSockets?</summary>

`@app.middleware("http")`/`BaseHTTPMiddleware` and CORS don't. Pure ASGI middleware receives `scope["type"] == "websocket"` and can handle it.
</details>

<details><summary>5. Can you use `Depends` in a WebSocket endpoint?</summary>

Yes. Dependencies, path, query, header and cookie params all work; raise `WebSocketException` in them, not `HTTPException`.
</details>

---

<a id="s10-3"></a>
### 10.3 (Intermediate) Server-Sent Events and `StreamingResponse`

#### Concept
**SSE** is a one-way server → client stream over plain HTTP (`text/event-stream`). The browser's `EventSource` reconnects automatically and sends `Last-Event-ID`. It suits live notifications, typing indicators and streaming AI or LLM output: anything where the client doesn't need to send messages back on the same channel.

| | SSE | WebSocket |
|---|---|---|
| Direction | Server → client | Both ways |
| Protocol | Normal HTTP (works through proxies, HTTP/2) | Upgrade to WS |
| Reconnect | Built into `EventSource` | You write it |
| Auth | Cookies / headers (with `fetch`-based clients) | Query token / cookie |

**Recent FastAPI** has built-in SSE: put `response_class=EventSourceResponse` on a path operation that `yield`s. Each yielded object becomes a `data:` line (JSON-encoded); yield `ServerSentEvent(...)` for `event`, `id`, `retry` or a raw string. FastAPI sends a keep-alive `: ping` comment every 15 s. The older, manual way is a `StreamingResponse` with an async generator that formats the lines itself.

#### Code
```python
import asyncio
from collections.abc import AsyncIterator

from fastapi import FastAPI, Request
from fastapi.responses import EventSourceResponse, StreamingResponse
from fastapi.sse import ServerSentEvent
from pydantic import BaseModel

app = FastAPI()


class Notification(BaseModel):
    conversation_id: int
    preview: str


@app.get("/notifications/stream", response_class=EventSourceResponse)
async def notifications(request: Request) -> AsyncIterator[Notification | ServerSentEvent]:
    yield ServerSentEvent(comment="connected", retry=5000)      # tell client: retry after 5 s
    for i in range(1, 4):
        if await request.is_disconnected():                       # stop work for gone clients
            break
        await asyncio.sleep(0.5)                                  # e.g. wait on a Redis channel
        yield Notification(conversation_id=10, preview=f"new message {i}")
    yield ServerSentEvent(event="typing", data={"user_id": 2}, id="evt-4")


@app.get("/legacy/stream")                                        # manual SSE, older FastAPI
async def legacy_stream() -> StreamingResponse:
    async def events() -> AsyncIterator[str]:
        for i in range(3):
            yield f"id: {i}\nevent: tick\ndata: {{\"n\": {i}}}\n\n"
            await asyncio.sleep(0.5)
    return StreamingResponse(events(), media_type="text/event-stream",
                             headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})
```
> Python: **`{{` / `}}` in f-strings** — write a literal brace inside an f-string.

Wire output of `/notifications/stream`:
```text
: connected
retry: 5000

data: {"conversation_id":10,"preview":"new message 1"}

event: typing
data: {"user_id": 2}
id: evt-4
```

#### Under the hood
- FastAPI sees the generator endpoint plus `EventSourceResponse`, validates each yielded item against the declared type, encodes it in the SSE format, and runs a keep-alive timer that inserts `: ping` comments while your generator is waiting.
- If the client disconnects, Starlette cancels the streaming task, so `CancelledError` is raised at your current `await`. Use `try/finally` in the generator for cleanup (unsubscribe from Redis, etc.).
- `GZipMiddleware` skips `text/event-stream` by default, so events aren't held back by buffering.

#### Pitfalls
❌ A proxy (nginx) buffering the stream → the client gets everything at the end. ✅ `X-Accel-Buffering: no` / turn off proxy buffering for SSE routes.

❌ A blocking loop (`time.sleep`, sync Redis) inside the generator → the event loop is blocked. ✅ Async sources only.

❌ One SSE connection per tab on HTTP/1.1 → browsers allow about 6 connections per host. ✅ HTTP/2, or one shared stream per client.

#### Best practices
- Use `EventSourceResponse` in new code, so you get validation, documented item schemas and keep-alives for free.
- Send `id`s so reconnecting clients can resume from `Last-Event-ID`.
- Clean up subscriptions in `finally`.

#### Interview questions
<details><summary>1. How do you implement SSE in FastAPI?</summary>

In current FastAPI: a path operation with `response_class=EventSourceResponse` that `yield`s items (models or dicts become JSON `data:`) or `ServerSentEvent` objects for `event`/`id`/`retry`. In older versions: `StreamingResponse(generator, media_type="text/event-stream")` with hand-formatted lines.
</details>

<details><summary>2. SSE or WebSockets for a notifications feed?</summary>

SSE: one-way, plain HTTP, works through proxies and HTTP/2, reconnects by itself. Use WebSockets when the client sends frequent messages back on the same channel (chat input, collaborative editing).
</details>

<details><summary>3. How do you stop work when the client disconnects?</summary>

Check `await request.is_disconnected()` in the loop, and/or handle the cancellation (`try/finally`) that Starlette triggers when the connection closes.
</details>

<details><summary>4. Why might SSE events arrive all at once?</summary>

Something in between is buffering: a reverse proxy, compression middleware or a CDN. Turn off buffering (`X-Accel-Buffering: no`), avoid compressing the stream, and make sure your generator yields as it goes.
</details>

---

<a id="s10-4"></a>
### 10.4 (Intermediate) Async HTTP calls from endpoints with a shared `httpx.AsyncClient` (created in lifespan)

#### Concept
When your API calls other services (SMS provider, link preview, push notifications), use **one** `httpx.AsyncClient` per process, created in lifespan and closed on shutdown. It keeps a connection pool (reusing TCP+TLS connections), and you set timeouts and limits once. Give it to endpoints through a dependency, so tests can swap in an `httpx.MockTransport`.

#### Code
```python
from collections.abc import AsyncIterator
from typing import Annotated

import httpx
from fastapi import Depends, FastAPI, HTTPException


async def get_http() -> AsyncIterator[httpx.AsyncClient]:
    async with httpx.AsyncClient(
        base_url="https://sms.example.com",
        timeout=httpx.Timeout(5.0, connect=2.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
        headers={"Authorization": "Bearer from-settings"},
    ) as client:
        yield client                                  # closed at shutdown

Http = Annotated[httpx.AsyncClient, Depends(get_http, scope="lifespan")]
app = FastAPI()


@app.post("/messages/{message_id}/sms")
async def send_sms(message_id: int, to: str, http: Http) -> dict:
    try:
        resp = await http.post("/v1/messages", json={"to": to, "ref": message_id})
        resp.raise_for_status()
    except httpx.TimeoutException:
        raise HTTPException(504, "SMS provider timed out")
    except httpx.HTTPStatusError as exc:
        raise HTTPException(502, f"SMS provider error {exc.response.status_code}")
    except httpx.RequestError:
        raise HTTPException(502, "SMS provider unreachable")
    return {"provider_id": resp.json()["id"]}


# Test: swap the client with a mock transport, no network involved
def fake_http() -> httpx.AsyncClient:
    def handler(request: httpx.Request) -> httpx.Response:
        return httpx.Response(200, json={"id": "sms-1"})
    return httpx.AsyncClient(transport=httpx.MockTransport(handler), base_url="https://sms.example.com")

app.dependency_overrides[get_http] = fake_http        # in a fixture, then clear()
```
(Before lifespan-scoped dependencies existed, the usual way was to create the client in the `lifespan` function and read it from `request.state` or `app.state`, as in 9.1. Both are fine.)

#### Under the hood
- `AsyncClient` has a connection pool per origin. Reusing it skips DNS, TCP and TLS setup on every call, often 50–200 ms saved per request.
- With `scope="lifespan"`, FastAPI enters `get_http` once at startup; every request gets the same client; `__aexit__` closes it at shutdown.
- `raise_for_status()` raises `HTTPStatusError` for 4xx/5xx; network problems raise subclasses of `RequestError` (`ConnectError`, `ReadTimeout`…).

#### Pitfalls
❌ `requests.get(...)` in `async def` → blocks the loop. ✅ `httpx.AsyncClient`.

❌ `async with httpx.AsyncClient() as c:` inside each request → a new pool and TLS handshake every time. ✅ One shared client.

❌ No timeout → a hung provider holds your requests (and their DB connections) forever. httpx's default is 5 s, but set it on purpose. ✅ Explicit `Timeout`.

❌ Passing the provider's error body straight to your clients. ✅ Map it to your own 502/504 error format.

#### Best practices
- One client per upstream service (different base URLs, auth, timeouts), each a lifespan-scoped dependency or lifespan state entry.
- Map upstream failures to 502/504 domain errors.
- Add retries with backoff for idempotent calls (`httpx.AsyncHTTPTransport(retries=2)` for connection errors, or `tenacity`).

#### Interview questions
<details><summary>1. How should a FastAPI app call external APIs?</summary>

With one `httpx.AsyncClient` per process created at startup (lifespan or a `scope="lifespan"` dependency), with explicit timeouts and limits, injected through a dependency, closed at shutdown, and with upstream errors mapped to 502/504.
</details>

<details><summary>2. Why not create a client per request?</summary>

You lose connection pooling: every call pays for DNS, TCP and TLS setup, sockets leak if you forget to close, and you can exhaust file descriptors under load.
</details>

<details><summary>3. How do you test code that calls an external API?</summary>

Override the client dependency with an `httpx.AsyncClient(transport=httpx.MockTransport(handler))` that returns canned responses (or use `respx`).
</details>

<details><summary>4. What status should you return when an upstream service fails?</summary>

502 Bad Gateway for errors or bad responses from upstream, 504 Gateway Timeout for timeouts, using your standard error format, without exposing upstream internals.
</details>

---

<a id="s10-5"></a>
### 10.5 (Intermediate) File uploads: `UploadFile`, size limits, saving or streaming to storage

#### Concept
- `UploadFile` gives you a spooled temp file plus `filename`, `content_type`, `size` and `headers`. Read it **in chunks** to save it, never `await file.read()` all at once for big files.
- **Size limits:** recent FastAPI has `max_body_size=` on `FastAPI(...)`, `APIRouter(...)` or a single route. The body is cut off as it streams and the client gets **413**. Also check per-file limits yourself, and limit uploads at the proxy (nginx `client_max_body_size`).
- **Type checks:** `content_type` comes from the client and can be faked. Check magic bytes for anything security-sensitive.
- **Storage:** write to disk with async file I/O (`anyio`), or stream to object storage (S3) with a multipart upload. For very large files, skip multipart parsing entirely: read `request.stream()`, or have clients upload straight to S3 with a **pre-signed URL**.

#### Code
```python
from pathlib import Path
from uuid import uuid4

import anyio
from fastapi import FastAPI, HTTPException, Request, UploadFile, status

UPLOAD_DIR = Path("./uploads")
UPLOAD_DIR.mkdir(exist_ok=True)
ALLOWED = {"image/png": b"\x89PNG", "image/jpeg": b"\xff\xd8\xff", "application/pdf": b"%PDF"}
MAX_FILE = 10 * 1024 * 1024
CHUNK = 1024 * 1024

app = FastAPI(max_body_size=1 * 1024 * 1024)            # 1 MB default for every route


@app.post("/messages/{message_id}/attachments", status_code=201,
          max_body_size=MAX_FILE + 64 * 1024)           # this route: 10 MB + form overhead
async def upload_attachment(message_id: int, file: UploadFile) -> dict:
    head = await file.read(8)
    magic = ALLOWED.get(file.content_type or "")
    if magic is None or not head.startswith(magic):
        raise HTTPException(status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, "Only PNG, JPEG or PDF")
    await file.seek(0)
    dest = UPLOAD_DIR / f"{uuid4().hex}{Path(file.filename or '').suffix[:10]}"  # never trust filename
    size = 0
    async with await anyio.open_file(dest, "wb") as out:
        while chunk := await file.read(CHUNK):
            size += len(chunk)
            if size > MAX_FILE:
                await anyio.Path(dest).unlink(missing_ok=True)
                raise HTTPException(413, "File too large")
            await out.write(chunk)
    return {"message_id": message_id, "stored_as": dest.name, "size": size}


@app.put("/attachments/raw/{name}", max_body_size=500 * 1024 * 1024)
async def raw_upload(name: str, request: Request) -> dict:     # no multipart parsing at all
    size = 0
    async for chunk in request.stream():                        # forward to S3 multipart here
        size += len(chunk)
    return {"name": name, "received": size}
```
> Python: **`pathlib.Path`** — an object for file-system paths; `/` joins parts, `.suffix` is the extension, `.mkdir()` creates the folder.
>
> Python: **walrus operator** (`while chunk := ...`) — assigns a value and uses it in the same expression; here it loops until `read` returns empty bytes.
>
> Python: **`async for`** — loops over an async iterator, awaiting each item.
>
> Python: **`anyio`** — the async library Starlette runs on; `anyio.open_file` gives async file I/O (done in threads), `anyio.Path` is an async `Path`.
>
> Python: **`bytes.startswith(prefix)`** — checks whether the bytes begin with `prefix`.

#### Under the hood
- Multipart parsing (`python-multipart`) runs **before** your endpoint. Each file is written to a `SpooledTemporaryFile` (in memory up to 1 MB, then on disk), so by the time your code runs the whole upload has already been received. `max_body_size` stops the upload *while* it's arriving; checking `size` in your loop only catches it afterwards.
- `max_body_size` is applied by Starlette's `RequestBodyLimitMiddleware`, which counts bytes as `receive()` gives them, so `Content-Length` lies and chunked uploads are caught too.
- `request.stream()` gives raw body chunks as they arrive, with no temp files. Don't declare `Form`/`File` params on that route.

#### Pitfalls
❌ `content = await file.read()` for user uploads → a 2 GB file goes into RAM. ✅ Chunked reads.

❌ Saving under `file.filename` → path traversal (`../../app.py`) and overwrites. ✅ Generate the name; keep the original name only as data.

❌ Trusting `file.content_type`. ✅ Check magic bytes (or use `python-magic`), and scan for malware if users share files.

❌ No body limit anywhere → anyone can fill your disk. ✅ `max_body_size` plus a proxy limit.

#### Best practices
- Big files: give clients pre-signed S3 URLs and only store the metadata in FastAPI.
- Store uploads outside the code directory and serve them through an authorised endpoint (`FileResponse`) or signed CDN URLs.
- Set a small app-wide `max_body_size` and raise it only on upload routes.

#### Interview questions
<details><summary>1. How do you limit upload size in FastAPI?</summary>

In recent FastAPI, `max_body_size=` on the app, router or route (413 when exceeded, enforced while streaming). Also a limit at the reverse proxy, and per-file checks while reading chunks. Older versions needed custom middleware or a proxy limit.
</details>

<details><summary>2. How do you save a large `UploadFile` efficiently?</summary>

Read it in chunks (`await file.read(1 MB)` in a loop) and write each chunk with async file I/O or to an S3 multipart upload. Never read the whole file into memory.
</details>

<details><summary>3. Why not use `file.filename` as the saved path?</summary>

It's client-controlled: path traversal, overwriting other files, odd characters. Generate your own name (UUID) and store the original as metadata.
</details>

<details><summary>4. When would you use `request.stream()` instead of `UploadFile`?</summary>

For very large or raw-binary uploads where you want to forward bytes as they arrive (e.g. to S3) without multipart parsing and temp files.
</details>

<details><summary>5. How do you check an upload's real type?</summary>

Look at its magic bytes (file signature), not just the client's `Content-Type`. Allow only the types you expect.
</details>

---

<a id="s10-6"></a>
### 10.6 (Advanced) Concurrency inside an endpoint: `asyncio.gather`, timeouts

#### Concept
When one request needs several **independent** I/O operations (load a conversation, its members and unread count; call two services), run them **at the same time** instead of one after another.

| Tool | Use |
|---|---|
| `asyncio.gather(a(), b())` | Run awaitables together, get results in order; `return_exceptions=True` to collect errors |
| `asyncio.TaskGroup()` (3.11+) | Structured concurrency: if one fails, the others are cancelled and the errors raised together |
| `asyncio.timeout(s)` (3.11+) / `asyncio.wait_for` | Limit how long something may take |
| `asyncio.Semaphore(n)` | Limit how many run at once (e.g. fan-out to 100 recipients, 10 at a time) |
| `Depends(dep, max_concurrency=n)` (recent FastAPI) | Limit how many requests run a dependency at the same time, per process |

**One `AsyncSession` can't run queries concurrently.** Use separate sessions for parallel queries, or keep DB calls sequential and parallelise only network calls.

#### Code
```python
import asyncio
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()


async def fetch_conversation(cid: int) -> dict:
    await asyncio.sleep(0.2)                           # e.g. DB call (its own session)
    return {"id": cid, "title": "Team"}

async def fetch_presence(cid: int) -> list[int]:
    await asyncio.sleep(0.3)                           # e.g. Redis
    return [1, 2]

async def fetch_link_previews(cid: int) -> list[str]:
    await asyncio.sleep(5)                             # slow external service
    return ["https://example.com"]


@app.get("/conversations/{cid}/overview")
async def overview(cid: int) -> dict:
    conv, presence = await asyncio.gather(fetch_conversation(cid), fetch_presence(cid))  # ~0.3 s
    try:
        async with asyncio.timeout(1.0):               # optional extra: give up after 1 s
            previews = await fetch_link_previews(cid)
    except TimeoutError:
        previews = []
    return {"conversation": conv, "online": presence, "previews": previews}


async def notify(user_id: int, sem: asyncio.Semaphore) -> None:
    async with sem:                                    # at most 10 at once
        await asyncio.sleep(0.05)


@app.post("/broadcasts")
async def broadcast(recipients: list[int]) -> dict:
    sem = asyncio.Semaphore(10)
    try:
        async with asyncio.TaskGroup() as tg:          # all-or-nothing, cancels on failure
            for uid in recipients:
                tg.create_task(notify(uid, sem))
    except* OSError as eg:
        raise HTTPException(502, f"{len(eg.exceptions)} deliveries failed")
    return {"notified": len(recipients)}


async def expensive_report_slot() -> None:             # e.g. a heavy query
    await asyncio.sleep(0.1)

@app.get("/reports/daily", dependencies=[Depends(expensive_report_slot, max_concurrency=2)])
async def daily_report() -> dict:                      # at most 2 run at once per worker
    return {"ok": True}
```
> Python: **`asyncio.gather(*aws)`** — runs awaitables concurrently and returns their results as a list, in the same order.
>
> Python: **`asyncio.timeout(s)`** — an async context manager (3.11+) that cancels the block and raises `TimeoutError` after `s` seconds.
>
> Python: **`asyncio.TaskGroup`** — runs tasks as a group (3.11+); leaving the block waits for all, and one failure cancels the rest.
>
> Python: **`asyncio.Semaphore(n)`** — a counter that lets at most `n` coroutines into an `async with` block at a time.
>
> Python: **`except*`** — catches matching exceptions out of an `ExceptionGroup` (raised by `TaskGroup`); `eg.exceptions` lists them.
>
> Python: **`OSError`** — the built-in base class for system and network errors (`ConnectionError` is a subclass).

#### Under the hood
- `gather` wraps each coroutine in a Task, so they run interleaved on the same event loop. The total time is about the slowest one, not the sum.
- On timeout, `asyncio.timeout` cancels the inner task (`CancelledError` inside it) and turns that into `TimeoutError` at the `async with`.
- `max_concurrency` on `Depends` uses a limiter tied to that `Depends` object. Waiting requests don't use a thread. The limit is per process and per event loop.

#### Pitfalls
❌ Sharing one `AsyncSession` across `gather`:
```python
await asyncio.gather(db.execute(q1), db.execute(q2))   # IllegalStateChangeError / corrupted state
```
✅ Separate sessions per concurrent query, or run them one after another.

❌ `gather` without `return_exceptions=True` → the first error propagates, but the other tasks **keep running** in the background. ✅ `TaskGroup` (cancels the rest) or `return_exceptions=True` and handle each.

❌ Unbounded fan-out (`gather` over 10 000 HTTP calls) → overloads you and the upstream service. ✅ A semaphore or batching.

❌ Expecting concurrency from CPU-heavy functions. ✅ `run_in_threadpool` for blocking I/O; processes or a queue for CPU work.

#### Best practices
- Parallelise independent network calls; keep each DB session sequential.
- Give every external call a timeout, and degrade gracefully (empty previews) when optional data is slow.
- Prefer `TaskGroup` for new code; use `gather(return_exceptions=True)` when partial results are fine.

#### Interview questions
<details><summary>1. How do you speed up an endpoint that makes three independent I/O calls?</summary>

Run them concurrently with `asyncio.gather` or a `TaskGroup`; latency becomes about the slowest call instead of the sum.
</details>

<details><summary>2. Can you run two queries concurrently on one SQLAlchemy `AsyncSession`?</summary>

No. A session (and its connection) handles one operation at a time. Use separate sessions per concurrent query.
</details>

<details><summary>3. `gather` vs `TaskGroup`?</summary>

`gather` returns results in order; on error it raises the first exception but doesn't cancel the others (unless the gather itself is cancelled). `TaskGroup` (3.11+) cancels the other tasks when one fails and raises an `ExceptionGroup`: structured, safer cleanup.
</details>

<details><summary>4. How do you put a timeout on part of an endpoint?</summary>

`async with asyncio.timeout(seconds):` (or `await asyncio.wait_for(coro, seconds)`), catching `TimeoutError` to fall back or return 504.
</details>

<details><summary>5. How do you limit concurrency for an expensive dependency?</summary>

In recent FastAPI, `Depends(dep, max_concurrency=n)` (per process; reuse the same `Depends` object to share the limit). Otherwise a module-level `asyncio.Semaphore` used in the dependency. For limits across processes, use Redis.
</details>

---

### ✅ You can now…
- [ ] Use `BackgroundTasks` correctly and know when to move to a task queue.
- [ ] Build authenticated WebSocket rooms with broadcast and disconnect handling.
- [ ] Stream Server-Sent Events with `EventSourceResponse` (and the manual way).
- [ ] Share one `httpx.AsyncClient` with timeouts and mock it in tests.
- [ ] Accept uploads safely with size limits, type checks and chunked writes.
- [ ] Run independent I/O concurrently with timeouts and limits.

---

<a id="part-11"></a>
## Part 11 — Testing FastAPI apps

FastAPI apps are easy to test because everything is a dependency you can swap and the app is an ASGI callable you can call without a server. This Part goes from a one-line `TestClient` test to an isolated test database with per-test rollback.

`pip install pytest pytest-asyncio httpx` and add this to `pyproject.toml`:
```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"                 # async tests and fixtures without decorators
asyncio_default_fixture_loop_scope = "function"
```

<a id="s11-1"></a>
### 11.1 (Basic) `TestClient` basics

#### Concept
`fastapi.testclient.TestClient` (from Starlette, built on `httpx`) calls your app **in process**: no server, no network. You write normal **sync** tests: `client.get(...)`, `client.post(json=...)`, then check `status_code`, `json()` and `headers`.
- `with TestClient(app) as client:` runs the **lifespan** (startup/shutdown). Without `with`, lifespan doesn't run.
- `raise_server_exceptions=True` (the default): an unhandled exception in your app is **re-raised in the test** (you see the traceback). Set it to `False` to see the 500 response instead.

#### Code
```python
# test_basics.py — run with: pytest -q
from fastapi import FastAPI, HTTPException
from fastapi.testclient import TestClient
from pydantic import BaseModel

app = FastAPI()
MESSAGES: dict[int, str] = {}


class MessageIn(BaseModel):
    body: str


@app.post("/messages", status_code=201)
async def create(payload: MessageIn) -> dict:
    mid = len(MESSAGES) + 1
    MESSAGES[mid] = payload.body
    return {"id": mid, "body": payload.body}


@app.get("/messages/{mid}")
async def read(mid: int) -> dict:
    if mid not in MESSAGES:
        raise HTTPException(404, "Message not found")
    return {"id": mid, "body": MESSAGES[mid]}


client = TestClient(app)


def test_create_and_read_message() -> None:
    created = client.post("/messages", json={"body": "hi"})
    assert created.status_code == 201
    mid = created.json()["id"]
    assert client.get(f"/messages/{mid}").json() == {"id": mid, "body": "hi"}


def test_missing_message_is_404() -> None:
    r = client.get("/messages/999")
    assert r.status_code == 404
    assert r.json() == {"detail": "Message not found"}


def test_validation_error_is_422() -> None:
    r = client.post("/messages", json={})
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"] == ["body", "body"]
```
> Python: **pytest** — the standard Python test runner: any `test_*` function in a `test_*.py` file is a test, and a plain `assert` is the check.

#### Under the hood
`TestClient` is an `httpx.Client` with a transport that turns each request into an ASGI `scope`/`receive`/`send` call on your app. Because your app is async, it runs the app in an AnyIO **portal**: a separate thread with its own event loop. That's why sync tests can call async apps.

#### Pitfalls
❌ `client = TestClient(app)` with no `with` for an app whose lifespan creates clients or tables → `AttributeError` on `request.state.http`. ✅ `with TestClient(app) as client:` (usually in a fixture, 11.5).

❌ Tests that share global state (like `MESSAGES` above) and depend on order. ✅ Reset state in fixtures, or use a per-test database (11.3).

❌ Using `TestClient` inside an `async def` test → it starts its own loop in another thread; async resources made in your test loop (DB sessions) can't be shared. ✅ Use `httpx.AsyncClient` for async tests (11.2).

#### Best practices
- Test through HTTP (status, body, headers): that's your contract.
- One test, one behaviour, with a clear name (`test_missing_message_is_404`).
- Check error **shapes** too, not only status codes.

#### Interview questions
<details><summary>1. How do you test a FastAPI endpoint?</summary>

With `TestClient(app)` (in process, sync, httpx API): send a request, assert on `status_code`, `json()` and headers. Swap dependencies with `app.dependency_overrides`.
</details>

<details><summary>2. Does `TestClient` run the lifespan?</summary>

Only when used as a context manager: `with TestClient(app) as client:`.
</details>

<details><summary>3. How does a sync `TestClient` call an async app?</summary>

It runs the app on an event loop in a background thread (an AnyIO blocking portal) and passes requests to it through an httpx transport.
</details>

<details><summary>4. How do you test that an endpoint returns 500?</summary>

`TestClient(app, raise_server_exceptions=False)`. By default the exception is re-raised in the test instead.
</details>

---

<a id="s11-2"></a>
### 11.2 (Intermediate) Async tests with `httpx.AsyncClient` + `ASGITransport` and pytest-asyncio / anyio

#### Concept
When the test itself must be `async` (to await async fixtures like a DB session, or to share the same event loop with the app), use `httpx.AsyncClient(transport=ASGITransport(app=app))`. It calls the app directly **in the test's event loop**.

| | `TestClient` | `httpx.AsyncClient` + `ASGITransport` |
|---|---|---|
| Test style | `def test_...` | `async def test_...` |
| Event loop | Its own, in another thread | The test's loop |
| Lifespan | With `with` | **Never**: use `asgi-lifespan`'s `LifespanManager` |
| WebSockets | ✅ `websocket_connect` | ❌ (use `TestClient` or `httpx-ws`) |
| Use when | Most tests | Tests that need async fixtures (DB) shared with the app |

Run async tests with **pytest-asyncio** (`asyncio_mode = "auto"`) or with AnyIO's pytest plugin (`@pytest.mark.anyio`).

#### Code
```python
# test_async.py
from collections.abc import AsyncIterator

import pytest
from asgi_lifespan import LifespanManager          # pip install asgi-lifespan
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from httpx import ASGITransport, AsyncClient


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[dict]:
    yield {"motd": "Welcome to the messaging API"}

app = FastAPI(lifespan=lifespan)


@app.get("/motd")
async def motd(request: Request) -> dict:
    return {"motd": request.state.motd}


@pytest.fixture
async def client() -> AsyncIterator[AsyncClient]:
    async with LifespanManager(app) as manager:      # runs startup/shutdown
        transport = ASGITransport(app=manager.app)
        async with AsyncClient(transport=transport, base_url="http://test") as ac:
            yield ac


async def test_motd(client: AsyncClient) -> None:    # auto mode: no marker needed
    r = await client.get("/motd")
    assert r.status_code == 200
    assert r.json()["motd"].startswith("Welcome")
```
> Python: **`@pytest.fixture`** — marks a function that prepares something for tests; a test receives it by naming it as a parameter, and code after `yield` in the fixture is cleanup.
>
> Python: **`str.startswith(prefix)`** — `True` if the string begins with `prefix`.

#### Under the hood
- `ASGITransport` builds the ASGI scope for each request and awaits `app(scope, receive, send)` directly, with no thread and no portal.
- `LifespanManager` sends `lifespan.startup` / `lifespan.shutdown` to the app and exposes `manager.app`, which carries the lifespan state into requests.
- pytest-asyncio creates an event loop per test (function scope by default), runs async fixtures and tests in it, and closes it afterwards.

#### Pitfalls
❌ `AsyncClient(app=app)` → the `app=` shortcut was removed from httpx. ✅ `AsyncClient(transport=ASGITransport(app=app), base_url="http://test")`.

❌ Forgetting `base_url` → httpx complains about relative URLs. ✅ Any base URL works, e.g. `http://test`.

❌ Session-scoped async fixtures (engine) with function-scoped event loops → "attached to a different loop" errors. ✅ Match loop scopes (`loop_scope="session"` on both fixture and tests), or keep async resources function-scoped.

#### Best practices
- Default to `TestClient`; use `AsyncClient` where async fixtures must share the app's loop.
- Put the client fixture in `conftest.py` (11.5).
- Pick one async plugin (pytest-asyncio *or* anyio) for the whole suite.

#### Interview questions
<details><summary>1. How do you write async tests for FastAPI?</summary>

Use `httpx.AsyncClient(transport=ASGITransport(app=app), base_url="http://test")` inside `async def` tests run by pytest-asyncio (or `@pytest.mark.anyio`).
</details>

<details><summary>2. Why would you choose `AsyncClient` over `TestClient`?</summary>

When the test needs async resources (an `AsyncSession`, an async Redis client) on the same event loop as the app. `TestClient` runs the app in another thread and loop.
</details>

<details><summary>3. Does `ASGITransport` run the lifespan?</summary>

No. Wrap the app in `asgi_lifespan.LifespanManager`, or set up the resources yourself in fixtures.
</details>

<details><summary>4. Can you test WebSockets with `AsyncClient`?</summary>

Not with plain httpx. Use `TestClient.websocket_connect` (or a plugin like `httpx-ws`).
</details>

---

<a id="s11-3"></a>
### 11.3 (Advanced) Test database setup and per-test rollback with dependency overrides

#### Concept
Tests should run against a real database engine (same SQL behaviour), but **each test must start clean**. The standard pattern:
1. Create the schema once (or per test for SQLite in memory).
2. For each test: open a connection, **begin a transaction**, bind a session to that connection with `join_transaction_mode="create_savepoint"`, so the app's own `commit()` calls only release savepoints.
3. Override `get_db` to yield that session.
4. After the test, **roll back** the outer transaction: everything the test wrote disappears.

This is fast (no re-creating tables) and lets the code under test call `commit()` normally.

#### Code
```python
# tests/conftest.py (uses db.py from 7.1 and the CRUD router from 7.3)
from collections.abc import AsyncIterator

import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.pool import StaticPool

from db import Base, get_db
from routes_messages import app

TEST_DB_URL = "sqlite+aiosqlite:///:memory:"        # use a real Postgres test DB in CI


@pytest.fixture
async def engine() -> AsyncIterator:
    eng = create_async_engine(TEST_DB_URL, poolclass=StaticPool)   # one shared connection
    async with eng.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield eng
    await eng.dispose()


@pytest.fixture
async def db_session(engine) -> AsyncIterator[AsyncSession]:
    async with engine.connect() as conn:
        outer = await conn.begin()                               # the test's transaction
        session = AsyncSession(bind=conn, expire_on_commit=False,
                               join_transaction_mode="create_savepoint")
        try:
            yield session
        finally:
            await session.close()
            await outer.rollback()                               # undo everything


@pytest.fixture
async def client(db_session: AsyncSession) -> AsyncIterator[AsyncClient]:
    async def override_get_db() -> AsyncIterator[AsyncSession]:
        yield db_session
    app.dependency_overrides[get_db] = override_get_db
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as ac:
        yield ac
    app.dependency_overrides.clear()
```

```python
# tests/test_messages.py
from httpx import AsyncClient
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message


async def test_create_message_persists(client: AsyncClient, db_session: AsyncSession) -> None:
    r = await client.post("/messages", json={"conversation_id": 1, "body": "hello"})
    assert r.status_code == 201
    count = await db_session.scalar(select(func.count()).select_from(Message))
    assert count == 1                          # visible in the same transaction


async def test_starts_with_empty_table(db_session: AsyncSession) -> None:
    count = await db_session.scalar(select(func.count()).select_from(Message))
    assert count == 0                          # previous test was rolled back
```

#### Under the hood
- `join_transaction_mode="create_savepoint"` (SQLAlchemy 2.0): when the session is bound to a connection that already has a transaction, `session.commit()` releases a SAVEPOINT instead of committing the real transaction, and `rollback()` rolls back to the savepoint. The outer transaction stays open until the fixture rolls it back.
- The overridden `get_db` yields the **same** session to the app and to the test, so the test can check what the endpoint wrote.
- `StaticPool` with in-memory SQLite keeps one connection, so the tables still exist for every query in that test.

#### Pitfalls
❌ Running tests against the dev or production database. ✅ A separate test DB URL from settings (and a guard that refuses to run otherwise).

❌ `Base.metadata.drop_all/create_all` around **every** test on Postgres → slow suites. ✅ Create once per session; roll back per test.

❌ Code under test that opens its **own** sessions (e.g. `SessionLocal()` inside a background task) → its writes aren't in the test transaction and aren't rolled back. ✅ Inject session factories as dependencies too, and override them.

❌ SQLite in tests, Postgres in production → JSON, time zones, `ILIKE` and constraints behave differently. ✅ Run Postgres in CI (a Docker service).

#### Best practices
- Use the same database engine as production in CI; SQLite is fine for quick local runs.
- Apply Alembic migrations (not `create_all`) once per test session in CI, to test the migrations too.
- Keep the override and rollback logic in `conftest.py`.

#### Interview questions
<details><summary>1. How do you isolate database state between FastAPI tests?</summary>

Wrap each test in a transaction: open a connection, begin, bind an `AsyncSession` to it with `join_transaction_mode="create_savepoint"`, override `get_db` to yield it, and roll back the outer transaction after the test.
</details>

<details><summary>2. How can the endpoint call `commit()` if you roll back afterwards?</summary>

With `create_savepoint`, the session's commits only release SAVEPOINTs inside the outer test transaction; the real commit never happens.
</details>

<details><summary>3. How does the test see what the endpoint wrote?</summary>

The overridden `get_db` yields the same session to the app and the test, so both are in the same transaction.
</details>

<details><summary>4. Why not use SQLite for tests if production is Postgres?</summary>

SQL behaviour differs (types, constraints, case-insensitive matching, JSON, locking), so tests may pass and production fail. Use a Postgres container in CI.
</details>

---

<a id="s11-4"></a>
### 11.4 (Advanced) Testing auth-protected routes, WebSockets, background tasks and exception handlers

#### Concept
| What | How |
|---|---|
| Protected routes | Override `get_current_user` with a fake user (fast, focused) **and** have a few end-to-end tests that log in for real |
| Role checks | Parametrise over users with different roles; expect 200 vs 403 |
| WebSockets | `with client.websocket_connect(url) as ws:` then `send_json` / `receive_json` |
| Background tasks | `TestClient` runs them **before** returning the response to the test, so check their effects right after the call; or override the dependency that does the real work |
| Exception handlers | Raise the exception from a test-only route, or use `raise_server_exceptions=False` for 500s |

#### Code
```python
# test_auth_ws_bg.py
from typing import Annotated

import pytest
from fastapi import BackgroundTasks, Depends, FastAPI, HTTPException, WebSocket
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

app = FastAPI()
SENT: list[str] = []


async def get_current_user() -> dict:
    raise HTTPException(401, "Not authenticated")

def require_admin(user: Annotated[dict, Depends(get_current_user)]) -> dict:
    if user["role"] != "admin":
        raise HTTPException(403, "Admins only")
    return user


@app.delete("/templates/{tid}")
async def delete_template(tid: int, admin: Annotated[dict, Depends(require_admin)]) -> dict:
    return {"deleted": tid}

@app.post("/messages")
async def send(body: str, bg: BackgroundTasks) -> dict:
    bg.add_task(SENT.append, body)
    return {"queued": True}

@app.websocket("/ws/echo")
async def echo(ws: WebSocket) -> None:
    await ws.accept()
    await ws.send_json({"echo": await ws.receive_text()})
    await ws.close()

@app.get("/boom")
async def boom() -> dict:
    raise RuntimeError("kaboom")

@app.exception_handler(RuntimeError)
async def runtime_handler(request, exc: RuntimeError) -> JSONResponse:
    return JSONResponse({"error": "internal_error"}, status_code=500)


@pytest.fixture
def client():
    with TestClient(app, raise_server_exceptions=False) as c:
        yield c
    app.dependency_overrides.clear()


def test_requires_auth(client: TestClient) -> None:
    assert client.delete("/templates/1").status_code == 401


@pytest.mark.parametrize(("role", "expected"), [("admin", 200), ("member", 403)])
def test_role_check(client: TestClient, role: str, expected: int) -> None:
    app.dependency_overrides[get_current_user] = lambda: {"id": 1, "role": role}
    assert client.delete("/templates/1").status_code == expected


def test_background_task_ran(client: TestClient) -> None:
    client.post("/messages", params={"body": "hi"})
    assert SENT[-1] == "hi"                      # already ran when the call returned


def test_websocket_echo(client: TestClient) -> None:
    with client.websocket_connect("/ws/echo") as ws:
        ws.send_text("ping")
        assert ws.receive_json() == {"echo": "ping"}


def test_handler_formats_500(client: TestClient) -> None:
    r = client.get("/boom")
    assert (r.status_code, r.json()) == (500, {"error": "internal_error"})
```
> Python: **`@pytest.mark.parametrize`** — runs the same test once per set of values given.

Testing the **real** JWT flow (one end-to-end test):
```python
# test_login_e2e.py — uses the auth router from 8.2
from fastapi.testclient import TestClient

from app.api.routes.auth import app


def test_login_then_refresh() -> None:
    client = TestClient(app, base_url="https://testserver")     # https so the secure cookie is sent
    r = client.post("/auth/token", data={"username": "ana@example.com", "password": "s3cret!"})
    assert r.status_code == 200 and r.json()["token_type"] == "bearer"
    assert client.post("/auth/refresh").status_code == 200       # uses the refresh cookie
    bad = client.post("/auth/token", data={"username": "ana@example.com", "password": "nope"})
    assert bad.status_code == 401
```

#### Under the hood
- Overriding `get_current_user` also affects `require_admin`, because overrides are looked up wherever the original callable appears in the graph.
- The ASGI response cycle includes running background tasks after sending the body, and `TestClient` waits for the whole cycle before returning.
- `websocket_connect` performs the WebSocket handshake through the same in-process transport; a rejected handshake raises `WebSocketDisconnect` in the test.

#### Pitfalls
❌ Only testing with auth overridden → the real token decoding is never tested. ✅ A few end-to-end login tests too.

❌ Overriding `require_admin` instead of `get_current_user` → the role logic itself isn't tested. ✅ Override the lowest dependency (identity) and test the real checks above it.

❌ Background tasks that call real email or SMS services in tests. ✅ Make those services dependencies and override them with fakes that record calls.

#### Best practices
- A table (`parametrize`) of role × endpoint × expected status for important permissions.
- One fake per external service, kept in `tests/fakes.py`.
- Test each exception handler once with a test-only route.

#### Interview questions
<details><summary>1. How do you test endpoints that need authentication?</summary>

Override `get_current_user` with a function returning a fake user for most tests, and keep a few end-to-end tests that log in and send a real token.
</details>

<details><summary>2. How do you test role-based access?</summary>

Parametrise a test over users with different roles (overriding the identity dependency) and assert the expected status (200/403) for each.
</details>

<details><summary>3. How do you test a WebSocket endpoint?</summary>

`with TestClient(app).websocket_connect("/ws/...") as ws:`, then `send_*`/`receive_*` and assert on the messages.
</details>

<details><summary>4. How do you check that a background task ran?</summary>

With `TestClient`, background tasks finish before the call returns, so assert on their side effects (or on a fake service that recorded the call) right after the request.
</details>

<details><summary>5. How do you test a 500 handler?</summary>

Create the client with `raise_server_exceptions=False`, call a route that raises, and assert on the status and body.
</details>

---

<a id="s11-5"></a>
### 11.5 (Intermediate) Fixtures and factories for clean tests

#### Concept
- **Fixtures** (in `tests/conftest.py`, shared by all tests in the folder): app, client, DB session, logged-in users, fake services. Use `yield` fixtures for setup and teardown, and choose a **scope** (`function` by default; `module`/`session` for expensive things).
- **Factories**: functions that create valid test objects with sensible defaults, so each test only states what matters (`await make_user(role="admin")`). Libraries: `polyfactory` (builds from Pydantic models), `factory_boy`.

#### Code
```python
# tests/conftest.py (continues the fixtures from 11.3; uses db.py from 7.1)
from collections.abc import Awaitable, Callable
from itertools import count
from typing import Any

import pytest
from sqlalchemy.ext.asyncio import AsyncSession

from db import Message, User

_ids = count(1)

UserFactory = Callable[..., Awaitable[User]]
MessageFactory = Callable[..., Awaitable[Message]]


@pytest.fixture
def make_user(db_session: AsyncSession) -> UserFactory:
    async def _make(**overrides: Any) -> User:
        n = next(_ids)
        data = {"email": f"user{n}@example.com", "display_name": f"User {n}",
                "role": "member", "is_active": True} | overrides
        user = User(**data)
        db_session.add(user)
        await db_session.flush()                 # get the ID without committing
        return user
    return _make


@pytest.fixture
def make_message(db_session: AsyncSession, make_user: UserFactory) -> MessageFactory:
    async def _make(sender: User | None = None, **overrides: Any) -> Message:
        sender = sender or await make_user()
        msg = Message(**({"conversation_id": 1, "body": "hello", "sender_id": sender.id} | overrides))
        db_session.add(msg)
        await db_session.flush()
        return msg
    return _make
```
> Python: **`itertools.count(start)`** — an endless counter; `next()` on it gives 1, 2, 3, …
>
> Python: **dict merge** (`a | b`) — a new dict with the keys of both; values from `b` win.
>
> Python: **`Awaitable[T]`** — the type of something you can `await` to get a `T`.
>
> Python: **`conftest.py`** — a file pytest loads automatically; fixtures defined there are available to every test in that folder.

```python
# tests/test_with_factories.py
from httpx import AsyncClient


async def test_patch_only_changes_sent_fields(client: AsyncClient, make_message) -> None:
    msg = await make_message(body="original")
    r = await client.patch(f"/messages/{msg.id}", json={})
    assert r.json()["body"] == "original"
    r = await client.patch(f"/messages/{msg.id}", json={"body": "edited"})
    assert r.json()["body"] == "edited" and r.json()["edited_at"] is not None


async def test_delete_then_404(client: AsyncClient, make_message) -> None:
    msg = await make_message()
    assert (await client.delete(f"/messages/{msg.id}")).status_code == 204
    assert (await client.get(f"/messages/{msg.id}")).status_code == 404
```

#### Under the hood
pytest resolves fixtures by **parameter name**, much like FastAPI resolves dependencies: a fixture can depend on other fixtures, each is created once per scope, and `yield` fixtures run their teardown in reverse order. Factories are just fixtures that return a function.

#### Pitfalls
❌ Big shared "seed" data that every test depends on → changing it breaks unrelated tests. ✅ Each test creates what it needs with factories.

❌ Factories that `commit()` → data escapes the per-test transaction if the session isn't the rolled-back one. ✅ `flush()` in factories.

❌ Session-scoped fixtures holding mutable state (a list of sent emails) → tests leak into each other. ✅ Function scope for anything mutable.

#### Best practices
- `conftest.py` layers: `tests/conftest.py` (app, DB, client), `tests/api/conftest.py` (auth helpers like `auth_headers(user)`).
- Factories with valid defaults; override only what the test is about.
- Keep tests fast: fixtures shared across the session only for immutable or expensive things (engine, schema).

#### Interview questions
<details><summary>1. How do you structure fixtures for a FastAPI test suite?</summary>

In `conftest.py`: an engine/schema fixture (session scope), a per-test transactional `db_session`, a `client` fixture that overrides `get_db` (and other external dependencies) and clears overrides afterwards, plus factories and auth helpers.
</details>

<details><summary>2. What is a factory fixture and why use it?</summary>

A fixture that returns a function creating valid objects with defaults (`make_user(role="admin")`). Tests stay short, state only what matters, and don't depend on shared seed data.
</details>

<details><summary>3. Why `flush()` instead of `commit()` in factories?</summary>

`flush()` sends the INSERT and gives you IDs inside the test transaction, which is rolled back after the test; a real commit could leak data.
</details>

<details><summary>4. How are pytest fixtures similar to FastAPI dependencies?</summary>

Both are resolved by name or declaration, can depend on each other, are cached per scope, and support `yield` for setup and teardown.
</details>

---

### ✅ You can now…
- [ ] Test endpoints with `TestClient`, including lifespan and 500 handling.
- [ ] Write async tests with `httpx.AsyncClient`, `ASGITransport` and `LifespanManager`.
- [ ] Isolate each test in a rolled-back transaction while the app commits normally.
- [ ] Test auth, roles, WebSockets, background tasks and exception handlers.
- [ ] Organise fixtures and factories in `conftest.py`.

---

<a id="part-12"></a>
## Part 12 — Advanced FastAPI

The features in this Part separate a working FastAPI app from a polished, production-ready one: custom route classes, sub-applications, a carefully shaped OpenAPI schema, generated clients, performance tuning and deployment.

<a id="s12-1"></a>
### 12.1 (Advanced) Custom `APIRoute` classes (e.g. logging or timing request bodies)

#### Concept
An `APIRoute` subclass can wrap the handler of **every route that uses it**, with the parsed `Request` and the final `Response` both available. Unlike middleware, it:
- applies to one router (`APIRouter(route_class=TimedRoute)`), not the whole app;
- runs **after** routing, so it knows which route matched;
- can read the body safely (FastAPI caches it, so the endpoint can still read it), or even replace the `Request` with a custom subclass (e.g. to decompress gzip bodies).

Typical uses: log request and response bodies for one sensitive router (webhooks), time handlers, catch and enrich errors for a group of routes.

#### Code
```python
import json
import logging
import time
from collections.abc import Callable, Coroutine
from typing import Any

from fastapi import APIRouter, FastAPI, Request, Response
from fastapi.routing import APIRoute

log = logging.getLogger("app.webhooks")
Handler = Callable[[Request], Coroutine[Any, Any, Response]]


class LoggedTimedRoute(APIRoute):
    def get_route_handler(self) -> Handler:
        original = super().get_route_handler()

        async def handler(request: Request) -> Response:
            body = await request.body()                     # cached: endpoint can read it too
            start = time.perf_counter()
            response = await original(request)
            ms = (time.perf_counter() - start) * 1000
            response.headers["X-Handler-Time"] = f"{ms:.1f}ms"
            log.warning("%s %s route=%s body=%s status=%s %.1fms", request.method,
                        request.url.path, self.path, body[:200], response.status_code, ms)
            return response

        return handler


webhooks = APIRouter(prefix="/webhooks", route_class=LoggedTimedRoute, tags=["webhooks"])


@webhooks.post("/sms-delivery")
async def sms_delivery(event: dict) -> dict:
    return {"ok": True, "status": event.get("status")}


app = FastAPI()
app.include_router(webhooks)


@app.get("/health")                                         # normal route: not logged
async def health() -> dict:
    return {"ok": True, "example": json.dumps({"a": 1})}
```
> Python: **`json`** — the standard library for JSON; `json.dumps(obj)` turns Python data into a JSON string.

#### Under the hood
- `APIRoute.__init__` calls `self.get_route_handler()` once and wraps the result in Starlette's `request_response`, so your wrapper runs for every request to that route.
- `original(request)` does the whole FastAPI pipeline for the route (dependencies, validation, the endpoint, serialisation) and returns the final `Response`. Exceptions raised there (`HTTPException`, validation errors) pass through your wrapper, so you can catch them too.
- `request.body()` stores the bytes on the request; FastAPI's body parsing reads the same cached value.

#### Pitfalls
❌ Setting `route_class` on a router **after** adding routes → routes already created keep the old class. ✅ Pass `route_class=` when creating the router.

❌ Logging full bodies of auth or payment routes → secrets in logs. ✅ Truncate and redact, and use it only where needed.

❌ Using a custom route for app-wide concerns (CORS, request IDs). ✅ That's middleware.

#### Best practices
- Custom route classes for per-router concerns that need the matched route or the body.
- Keep wrappers small and exception-safe.
- Prefer dependencies when you only need to read inputs (no need to see the response).

#### Interview questions
<details><summary>1. What is a custom `APIRoute` class and when would you use it?</summary>

A subclass overriding `get_route_handler()` to wrap the route's handler. Use it for router-specific behaviour that needs the request body or the final response: body logging, timing, error enrichment, custom `Request` subclasses (e.g. gzip-decoding).
</details>

<details><summary>2. Middleware vs custom `APIRoute`?</summary>

Middleware runs for the whole app before routing and works with raw ASGI or `Request`. A custom route runs after routing, only for its router's routes, knows which route matched, and can safely read the cached body.
</details>

<details><summary>3. Can a custom route read the body without breaking the endpoint?</summary>

Yes. `await request.body()` caches the bytes on the request and FastAPI's body parsing reuses them.
</details>

<details><summary>4. How do you apply it?</summary>

`APIRouter(route_class=MyRoute)` (or `app.router.route_class = MyRoute` before adding routes).
</details>

---

<a id="s12-2"></a>
### 12.2 (Intermediate) Sub-applications and `app.mount` (static files, other ASGI apps)

#### Concept
`app.mount(path, asgi_app)` sends **everything under a path prefix** to another ASGI app. FastAPI doesn't look inside it: no dependencies, no OpenAPI merging.

| Mount | Use |
|---|---|
| `StaticFiles(directory=...)` | Serve CSS, JS, images (small apps; use a CDN or nginx at scale) |
| Another `FastAPI()` | A separate API with its own docs, middleware and exception handlers (e.g. `/admin`, `/v1-legacy`) |
| Any ASGI app | Socket.IO, GraphQL (Strawberry), metrics apps, Starlette apps |
| WSGI apps (Flask, Django) | Via `a2wsgi`'s `WSGIMiddleware`, for gradual migrations |

`include_router` vs `mount`: `include_router` **merges** routes into one app (shared docs, middleware, handlers); `mount` **isolates** a whole app under a prefix.

#### Code
```python
from pathlib import Path

from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

Path("static").mkdir(exist_ok=True)
Path("static/hello.txt").write_text("hello from static files")

app = FastAPI(title="Messaging API")
admin = FastAPI(title="Messaging Admin", docs_url="/docs")   # own docs at /admin/docs


@admin.get("/stats")
async def stats() -> dict:
    return {"users": 42, "messages_today": 1337}


@admin.exception_handler(ValueError)                        # only applies inside /admin
async def admin_value_error(request, exc):
    from fastapi.responses import JSONResponse
    return JSONResponse({"admin_error": str(exc)}, status_code=400)


@app.get("/conversations")
async def conversations() -> list[dict]:
    return []


app.mount("/static", StaticFiles(directory="static"), name="static")  # GET /static/hello.txt
app.mount("/admin", admin)                                            # GET /admin/stats
```
> Python: **`Path.write_text(s)`** — writes a string to a file, creating or replacing it.

#### Under the hood
- A `Mount` route matches the prefix, then calls the sub-app with `scope["root_path"]` extended by the prefix and `scope["path"]` unchanged. Starlette's routing uses `root_path` to work out the remaining path. The sub-app's docs use `root_path` to find its own `openapi.json`.
- Only the **main** app's middleware wraps a mounted app, and only the main app's lifespan runs (sub-app lifespans don't run automatically; manage them from the main lifespan).
- `StaticFiles` handles `ETag`/`Last-Modified`, `304 Not Modified` and Range requests.

#### Pitfalls
❌ Mounting at `/` before your routes → the mount swallows every path. ✅ Mount at a specific prefix, or add catch-all mounts last.

❌ Expecting the main app's exception handlers or dependencies to apply inside a mounted FastAPI sub-app. ✅ Configure the sub-app separately.

❌ Serving user uploads with `StaticFiles` from a public folder → no auth. ✅ An authorised endpoint (`FileResponse`) or signed URLs.

#### Best practices
- Use `include_router` for parts of the same API; use `mount` for separate apps.
- Serve static files from a CDN or reverse proxy in production.
- When behind a proxy that adds a path prefix, set `root_path` (see 12.6).

#### Interview questions
<details><summary>1. `include_router` vs `mount`?</summary>

`include_router` copies routes into the same app (shared OpenAPI, middleware, dependencies, handlers). `mount` hands a path prefix to a separate ASGI app that FastAPI treats as a black box.
</details>

<details><summary>2. How do you serve static files?</summary>

`app.mount("/static", StaticFiles(directory="static"), name="static")`. In production, usually let nginx or a CDN serve them.
</details>

<details><summary>3. Does a mounted sub-app appear in the main `/docs`?</summary>

No. It has its own docs at `<prefix>/docs`, if it's a FastAPI app.
</details>

<details><summary>4. How would you migrate a Flask app to FastAPI gradually?</summary>

Mount the Flask app under a prefix (or at `/` after the new routes) through a WSGI-to-ASGI adapter such as `a2wsgi.WSGIMiddleware`, then move endpoints to FastAPI one by one.
</details>

---

<a id="s12-3"></a>
### 12.3 (Intermediate) OpenAPI customisation: metadata, tags, examples, `openapi_extra`, hiding routes, custom `openapi()`, auth in Swagger

#### Concept
The OpenAPI schema is a public contract, and tools (client generators, API gateways, docs portals) read it. The levers you have:

| Lever | Where |
|---|---|
| Title, version, description, contact, license, servers | `FastAPI(title=..., description=..., contact=..., license_info=..., servers=[...])` |
| Tag descriptions and order | `FastAPI(openapi_tags=[{"name": "messages", "description": "..."}])` |
| Field examples | `Field(examples=[...])`, `model_config = {"json_schema_extra": {"examples": [...]}}` |
| Named request examples in Swagger | `Body(openapi_examples={"short": {...}, "long": {...}})` |
| Extra raw OpenAPI for one route | `@app.post(..., openapi_extra={...})` |
| Hide a route / parameter | `include_in_schema=False` |
| Stable operation IDs (for client generators) | `generate_unique_id_function=` |
| Change the whole schema | Override `app.openapi` |
| Swagger UI behaviour | `swagger_ui_parameters={"persistAuthorization": True}`, `swagger_ui_init_oauth={...}` |

#### Code
```python
from typing import Annotated

from fastapi import Body, FastAPI
from fastapi.openapi.utils import get_openapi
from fastapi.routing import APIRoute
from pydantic import BaseModel, Field


def tag_and_name(route: APIRoute) -> str:               # e.g. "messages-send_message"
    return f"{route.tags[0]}-{route.name}" if route.tags else route.name


app = FastAPI(
    title="Messaging API", version="1.4.0",
    description="Send and receive messages. **Markdown** supported.",
    contact={"name": "API team", "email": "api@example.com"},
    license_info={"name": "Proprietary"},
    servers=[{"url": "https://api.example.com", "description": "Production"}],
    openapi_tags=[{"name": "messages", "description": "Send, edit and delete messages"},
                  {"name": "internal", "description": "Not for public use"}],
    generate_unique_id_function=tag_and_name,
    swagger_ui_parameters={"persistAuthorization": True, "docExpansion": "none"},
)


class MessageIn(BaseModel):
    conversation_id: int = Field(examples=[10])
    body: str = Field(min_length=1, examples=["See you at 5?"])


@app.post("/messages", tags=["messages"], summary="Send a message",
          openapi_extra={"x-rate-limit": "20/minute"})
async def send_message(payload: Annotated[MessageIn, Body(openapi_examples={
        "short": {"summary": "Short text", "value": {"conversation_id": 10, "body": "Hi"}},
        "excited": {"summary": "Excited", "value": {"conversation_id": 10, "body": "Hooray!"}}})]) -> dict:
    return {"sent": True}


@app.get("/internal/debug", include_in_schema=False)    # works, but not documented
async def debug() -> dict:
    return {"debug": True}


def custom_openapi() -> dict:
    if app.openapi_schema:                              # cache: build once
        return app.openapi_schema
    schema = get_openapi(title=app.title, version=app.version, description=app.description,
                         routes=app.routes, tags=app.openapi_tags, servers=app.servers)
    schema["info"]["x-logo"] = {"url": "https://example.com/logo.png"}   # ReDoc logo
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi                            # replace the method
```

Protecting the docs in production (one simple pattern):
```python
import secrets
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from fastapi.openapi.docs import get_swagger_ui_html
from fastapi.security import HTTPBasic, HTTPBasicCredentials

app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)   # turn off public docs
basic = HTTPBasic()


def docs_auth(creds: Annotated[HTTPBasicCredentials, Depends(basic)]) -> None:
    if not secrets.compare_digest(creds.password, "docs-password-from-settings"):
        raise HTTPException(401, headers={"WWW-Authenticate": "Basic"})


@app.get("/docs", include_in_schema=False, dependencies=[Depends(docs_auth)])
async def docs() -> object:
    return get_swagger_ui_html(openapi_url="/openapi.json", title="Messaging API docs")


@app.get("/openapi.json", include_in_schema=False, dependencies=[Depends(docs_auth)])
async def openapi_json() -> dict:
    from fastapi.openapi.utils import get_openapi
    return get_openapi(title="Messaging API", version="1.0.0", routes=app.routes)
```

#### Under the hood
- `app.openapi()` is a method; assigning `app.openapi = fn` replaces it on the instance. The `/openapi.json` route calls `app.openapi()`, so it serves your version. Caching in `app.openapi_schema` avoids rebuilding it on every call.
- `openapi_examples` are put on the request body's media type (Swagger shows a dropdown); `Field(examples=[...])` goes into the JSON Schema of the model.
- **Auth in Swagger** comes from your security dependencies (Part 8): any `OAuth2PasswordBearer`/`HTTPBearer`/`APIKeyHeader` in a route's dependency tree adds the Authorize button and lock icons. `persistAuthorization` keeps the token across page reloads.

#### Pitfalls
❌ Changing the schema in `custom_openapi` **without** caching → rebuilt on every docs load. ✅ Store in `app.openapi_schema`.

❌ Default operation IDs (`send_message_messages_post`) → ugly generated client method names. ✅ `generate_unique_id_function`.

❌ Thinking `include_in_schema=False` protects a route. It only hides it. ✅ Protect it with auth.

#### Best practices
- Add a description, examples and tags everywhere; treat the docs as part of the product.
- Stable operation IDs from tag + function name.
- In CI, commit `openapi.json` and diff it to catch accidental breaking changes.

#### Interview questions
<details><summary>1. How do you customise the generated OpenAPI schema?</summary>

Use the `FastAPI(...)` metadata params, route params (`tags`, `summary`, `description`, `responses`, `openapi_extra`, `include_in_schema`), model examples, and for global changes override `app.openapi` with a function that calls `get_openapi(...)`, changes the dict and caches it in `app.openapi_schema`.
</details>

<details><summary>2. How do you hide an endpoint from the docs?</summary>

`include_in_schema=False` on the route (or router). It still works; it's just not documented.
</details>

<details><summary>3. How do you get the Authorize button in Swagger?</summary>

Use a `fastapi.security` scheme (`OAuth2PasswordBearer`, `HTTPBearer`, `APIKeyHeader`) as a dependency; FastAPI adds the security scheme to the schema and Swagger shows the button.
</details>

<details><summary>4. Why customise operation IDs?</summary>

Client generators use them as method names. `generate_unique_id_function` lets you make short, stable names like `messages-send_message`.
</details>

<details><summary>5. How do you add multiple request examples in Swagger?</summary>

`Body(openapi_examples={"name": {"summary": ..., "value": {...}}, ...})`. Swagger shows a dropdown.
</details>

---

<a id="s12-4"></a>
### 12.4 (Intermediate) Generating API clients from the OpenAPI schema

#### Concept
Since FastAPI produces an accurate OpenAPI schema, you can **generate typed clients** for your frontend or other services instead of writing them by hand. The generated client changes whenever the API changes, so type errors show up in the frontend at build time.

| Target | Tool |
|---|---|
| TypeScript (fetch/axios) | `@hey-api/openapi-ts`, `openapi-typescript` + `openapi-fetch`, `orval` |
| Python | `openapi-python-client` |
| Many languages | `openapi-generator` |

#### Code
Make operation IDs short (see 12.3), then export the schema without running a server:
```python
# scripts/export_openapi.py — run: python scripts/export_openapi.py > openapi.json
import json

from fastapi import FastAPI
from fastapi.routing import APIRoute
from pydantic import BaseModel


def tag_and_name(route: APIRoute) -> str:
    return f"{route.tags[0]}-{route.name}" if route.tags else route.name


app = FastAPI(title="Messaging API", generate_unique_id_function=tag_and_name)


class MessageOut(BaseModel):
    id: int
    body: str


@app.get("/messages/{message_id}", tags=["messages"])
async def get_message(message_id: int) -> MessageOut:
    return MessageOut(id=message_id, body="hi")


if __name__ == "__main__":
    print(json.dumps(app.openapi(), indent=2))
```
> Python: **`if __name__ == "__main__":`** — runs the block only when the file is executed directly, not when it's imported.

Generate clients:
```bash
# TypeScript (frontend)
npx @hey-api/openapi-ts -i openapi.json -o src/client
# Python (another service)
pipx run openapi-python-client generate --path openapi.json
```
The generated TypeScript gives you something like `MessagesService.getMessage({ messageId: 1 })` returning a typed `MessageOut`.

#### Under the hood
Generators read `paths` (operations, parameters, request bodies, responses) and `components.schemas` (your Pydantic models) and write typed models plus one function per `operationId`. Good discriminated unions (3.3) and documented error responses (4.4) become proper types too.

#### Pitfalls
❌ Default operation IDs → names like `getMessageMessagesMessageIdGet`. ✅ A `generate_unique_id_function`.

❌ Undocumented error responses → the client has no types for them. ✅ `responses=` on routes and routers.

❌ Generating from a running dev server → schema drifts between environments. ✅ Export from code in CI and commit or publish it.

#### Best practices
- Regenerate clients in CI whenever `openapi.json` changes.
- Add a CI check that fails on breaking schema changes (e.g. `oasdiff`).
- Keep `separate_input_output_schemas` (default True) so clients get accurate input vs output types.

#### Interview questions
<details><summary>1. How do you keep a frontend in sync with a FastAPI backend?</summary>

Export the OpenAPI schema from the app in CI, generate a typed client (e.g. `@hey-api/openapi-ts`), and have the frontend use it; API changes then show up as type errors.
</details>

<details><summary>2. What makes generated clients nicer?</summary>

Short, stable operation IDs (`generate_unique_id_function`), tags, documented error responses, examples, and discriminated unions with clear model names.
</details>

<details><summary>3. How do you get the schema without starting a server?</summary>

Import the app and call `app.openapi()`, then write it out as JSON.
</details>

<details><summary>4. What does `separate_input_output_schemas` affect?</summary>

Whether a model that differs on input vs output (defaults, computed fields) gets two schemas (`Model-Input`/`Model-Output`). Keeping them separate gives clients accurate types.
</details>

---

<a id="s12-5"></a>
### 12.5 (Advanced) Performance tuning specific to FastAPI

#### Concept
Most FastAPI performance problems are self-inflicted. In order of impact:

| # | Fix | Why |
|---|---|---|
| 1 | **Async correctness**: no blocking calls in `async def` (sync DB, `requests`, `time.sleep`, CPU loops, password hashing) | One blocking call stalls every request in the worker (1.2) |
| 2 | **Reuse connections**: one DB engine/pool and one `httpx.AsyncClient` per process | Connecting and TLS handshakes cost more than most queries |
| 3 | **Declare return types / `response_model`** | Current FastAPI then has Pydantic serialise straight to JSON bytes in Rust; without them it goes through `jsonable_encoder` + `json.dumps`. (`ORJSONResponse`, the old trick, is deprecated) |
| 4 | **Avoid double work**: don't build a Pydantic model just to return it as a dict, and don't `model_dump` then let FastAPI validate again; return ORM objects or models directly | Each extra validation and serialisation pass costs time on large lists |
| 5 | **Efficient queries**: eager loading (no N+1), pagination limits, indexes | The DB is usually the bottleneck |
| 6 | **Workers**: about one Uvicorn worker per CPU core (`--workers N`), `uvloop` + `httptools` (in `uvicorn[standard]`) | Python runs one thread of bytecode per process; workers use all cores |
| 7 | **Cheap dependencies**: cache settings (`lru_cache`), lifespan-scoped resources, no heavy work in dependencies used everywhere | Dependencies run on every request |
| 8 | **Offload**: GZip and static files at the proxy; heavy work to a task queue | Keep Python workers on API work |

#### Code
```python
import asyncio
from functools import lru_cache
from typing import Annotated

from fastapi import Depends, FastAPI
from fastapi.concurrency import run_in_threadpool
from pydantic import BaseModel
from pydantic_settings import BaseSettings

app = FastAPI()


class Settings(BaseSettings):
    page_size: int = 50

@lru_cache                                         # ✅ built once per process
def get_settings() -> Settings:
    return Settings()


class MessageOut(BaseModel):
    id: int
    body: str


def cpu_heavy_render(n: int) -> str:              # e.g. markdown → HTML for a big message
    return "".join(str(i) for i in range(n))


@app.get("/messages")                              # ✅ return type → fast Pydantic JSON
async def list_messages(settings: Annotated[Settings, Depends(get_settings)]) -> list[MessageOut]:
    await asyncio.sleep(0)                         # stand-in for an async DB query
    return [MessageOut(id=i, body="hi") for i in range(settings.page_size)]


@app.get("/messages/{mid}/rendered")
async def rendered(mid: int) -> dict:
    html = await run_in_threadpool(cpu_heavy_render, 10_000)   # ✅ keep the loop free
    return {"id": mid, "length": len(html)}
```

Run it for real throughput:
```bash
fastapi run main.py --workers 4                  # or:
uvicorn main:app --workers 4 --loop uvloop --http httptools --no-access-log
```

#### Under the hood
- With a declared response type, FastAPI uses a Pydantic `TypeAdapter` for the response field and serialises to JSON bytes in `pydantic-core`, skipping the Python-level `jsonable_encoder` walk.
- `--no-access-log` saves a measurable amount at high request rates (log at the proxy, or with your own sampled middleware instead).
- Each worker is a separate process with its own event loop, pools and lifespan; total DB connections = workers × pool size.

#### Pitfalls
❌ Optimising JSON speed while a sync DB driver blocks the loop. ✅ Fix async correctness first; measure with a profiler (`py-spy`, `pyinstrument`) and load tests (`locust`, `k6`, `oha`).

❌ `--workers 32` on a 4-core machine → context switching and 8× the DB connections. ✅ Start at one per core; measure.

❌ N+1 queries from lazy loading in a sync app (in async you get an error instead). ✅ `selectinload`/`joinedload`.

#### Best practices
- Measure before and after; know your p50/p95/p99 latency.
- Return types on every endpoint (docs + speed).
- Watch event-loop lag and thread-pool saturation in production.

#### Interview questions
<details><summary>1. A FastAPI app is slow under load. What do you check first?</summary>

Blocking calls in `async def` endpoints or dependencies (sync DB drivers, `requests`, CPU work, hashing); then connection reuse (DB pool, shared HTTP client); then the queries (N+1, missing limits or indexes); then the worker count.
</details>

<details><summary>2. Is `ORJSONResponse` still the way to make JSON faster?</summary>

No. In current FastAPI it's deprecated: declaring a return type or `response_model` lets Pydantic serialise straight to JSON bytes in Rust, which is as fast or faster.
</details>

<details><summary>3. How many Uvicorn workers should you run?</summary>

Roughly one per CPU core per container (or one per container and scale containers), tuned by measurement and limited by DB connection counts.
</details>

<details><summary>4. How do you handle CPU-heavy work in an endpoint?</summary>

Short work: `run_in_threadpool` (frees the loop, but still limited by the GIL). Heavy work: a process pool or a task queue with separate workers.
</details>

<details><summary>5. What does `uvloop` give you?</summary>

A faster drop-in event loop (built on libuv) used by Uvicorn when installed. Together with `httptools` it speeds up I/O handling and HTTP parsing.
</details>

---

<a id="s12-6"></a>
### 12.6 (Intermediate) Running in production: `fastapi run`, Uvicorn/Gunicorn settings, a minimal Dockerfile

#### Concept
| Command | Use |
|---|---|
| `fastapi dev app/main.py` | Development: auto-reload, binds to 127.0.0.1 |
| `fastapi run app/main.py --workers 4` | Production: no reload, binds to 0.0.0.0, Uvicorn under the hood |
| `uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4 --proxy-headers --forwarded-allow-ips="*"` | Production with full control over Uvicorn flags |
| `gunicorn app.main:app -k uvicorn_worker.UvicornWorker -w 4` | When you want Gunicorn's process management (the worker class now lives in the `uvicorn-worker` package) |

Important settings:
- `--proxy-headers` + `--forwarded-allow-ips`: trust `X-Forwarded-For`/`-Proto` from your load balancer so `request.client.host` and `request.url.scheme` are correct.
- `--root-path /api` (or `FastAPI(root_path=...)`): when a proxy serves the app under a path prefix.
- `--timeout-graceful-shutdown 30`: give in-flight requests time to finish on SIGTERM.
- `--limit-concurrency`, `--backlog`, `--timeout-keep-alive`: protection under heavy load.

**In Kubernetes or ECS**, run **one Uvicorn process per container** (no `--workers`) and scale replicas; the orchestrator restarts and balances. On a single VM, use `--workers`.

#### Code
```dockerfile
# Dockerfile — minimal, production-ready FastAPI image
FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

RUN adduser --disabled-password --gecos "" appuser
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt     # fastapi[standard], sqlalchemy, ...

COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .
USER appuser

EXPOSE 8000
# exec form so SIGTERM reaches Uvicorn → graceful shutdown + lifespan teardown
CMD ["fastapi", "run", "app/main.py", "--port", "8000", "--proxy-headers"]
```
Health endpoints for the orchestrator:
```python
from fastapi import FastAPI, Response, status
from sqlalchemy import text

from db import engine          # from 7.1

app = FastAPI()


@app.get("/healthz", include_in_schema=False)            # liveness: process is up
async def healthz() -> dict:
    return {"ok": True}


@app.get("/readyz", include_in_schema=False)             # readiness: dependencies reachable
async def readyz(response: Response) -> dict:
    try:
        async with engine.connect() as conn:
            await conn.execute(text("SELECT 1"))
    except Exception:
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
        return {"ok": False}
    return {"ok": True}
```

#### Under the hood
- `fastapi run` is a CLI (from `fastapi-cli`) that finds the `app` object in the given file and starts Uvicorn with production defaults.
- On SIGTERM, Uvicorn stops accepting connections, waits for in-flight requests (up to the graceful timeout), then runs lifespan shutdown. With the shell form of `CMD` (`CMD fastapi run ...`), a shell is PID 1 and may not pass on the signal, so the app gets killed instead.
- Multiple workers: Uvicorn's supervisor forks N processes sharing the listening socket; each one runs its own lifespan.

#### Pitfalls
❌ `--reload` in production → file watching overhead and surprise restarts. ✅ `fastapi run` / no reload.

❌ Running migrations in `CMD` before the server with many replicas → concurrent migrations. ✅ A separate migration job before rollout.

❌ Missing `--proxy-headers` behind a load balancer → wrong client IPs (rate limiting breaks) and `http` URLs in redirects. ✅ Turn it on with the right `forwarded-allow-ips`.

❌ Running as root in the container. ✅ A non-root user.

#### Best practices
- One process per container in orchestrators; workers = cores on VMs.
- Separate liveness (`/healthz`, cheap) from readiness (`/readyz`, checks the DB).
- Settings only from environment variables; no `.env` files baked into images.

#### Interview questions
<details><summary>1. How do you run FastAPI in production?</summary>

`fastapi run` or `uvicorn app.main:app --host 0.0.0.0` without reload, behind a reverse proxy or load balancer, with `--proxy-headers`, a graceful shutdown timeout, and either several workers (VM) or one process per container scaled by the orchestrator.
</details>

<details><summary>2. Do you still need Gunicorn?</summary>

Not usually: Uvicorn has `--workers` with a supervisor, and orchestrators handle restarts. Gunicorn with `uvicorn_worker.UvicornWorker` is still an option if you want its process management.
</details>

<details><summary>3. What does `--proxy-headers` do?</summary>

It makes Uvicorn trust `X-Forwarded-For`/`X-Forwarded-Proto` from allowed proxy IPs, so the client IP and scheme in `request` are the real ones.
</details>

<details><summary>4. Why use the exec form of `CMD` in the Dockerfile?</summary>

So Uvicorn is PID 1 and receives SIGTERM directly, allowing graceful shutdown and lifespan cleanup.
</details>

<details><summary>5. What is `root_path` for?</summary>

When a proxy serves the app under a prefix (e.g. `/api`), `root_path` tells FastAPI about it so generated URLs and the docs' `openapi.json` link include the prefix.
</details>

---

<a id="s12-7"></a>
### 12.7 (Advanced) FastAPI on AWS Lambda with Mangum (just the FastAPI side)

#### Concept
**Mangum** is an adapter that turns Lambda events (API Gateway REST/HTTP API, Function URLs, ALB) into ASGI calls to your app, and the response back into a Lambda result. Your FastAPI code stays the same; you export `handler = Mangum(app)`.

What changes on Lambda:
| Feature | On Lambda |
|---|---|
| Lifespan | Supported (`lifespan="auto"`); runs on cold start; shutdown isn't guaranteed |
| `BackgroundTasks` | Run **before** Mangum returns (Lambda freezes afterwards), so they add to the response time. Use SQS for real background work |
| WebSockets / SSE | Not through Mangum (use API Gateway WebSocket APIs or response streaming elsewhere) |
| Connection pools | Keep tiny (`pool_size=1`) or use RDS Proxy; each concurrent Lambda is its own process |
| Path prefix (stage like `/prod`) | Set `root_path`/`api_gateway_base_path` so routing and docs work |

#### Code
```python
# app/lambda_handler.py   (pip install mangum)
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import FastAPI
from mangum import Mangum


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    print("cold start: create clients here (reused while the container stays warm)")
    yield


app = FastAPI(title="Messaging API", lifespan=lifespan, root_path="/prod")


@app.get("/conversations/{cid}")
async def get_conversation(cid: int) -> dict:
    return {"id": cid, "title": "Team"}


handler = Mangum(app, lifespan="auto")      # Lambda entry point: "app.lambda_handler.handler"
```

#### Under the hood
For each invocation, Mangum builds an ASGI HTTP scope from the event (method, path, headers, query, base64 body), runs your app on an event loop it keeps between warm invocations, collects the response messages and returns `{"statusCode", "headers", "body", "isBase64Encoded"}`. Module-level objects (and lifespan resources) survive between warm invocations of the same container.

#### Pitfalls
❌ A normal DB pool (`pool_size=5`, many concurrent Lambdas) → exhausts DB connections. ✅ `NullPool`/tiny pools plus RDS Proxy.

❌ Relying on `BackgroundTasks` to run "after" the response → it delays the response (or is cut off on timeout). ✅ Send work to SQS.

❌ Large dependencies → slow cold starts. ✅ Keep the package small; lazy-import heavy libraries; consider provisioned concurrency.

#### Best practices
- Keep the app importable without side effects; do setup in lifespan.
- Test locally with `fastapi dev` exactly as usual; Mangum is only the entry point.
- Choose Lambda for spiky, low-to-medium traffic APIs; use containers for steady high traffic, WebSockets or long requests.

#### Interview questions
<details><summary>1. How do you run FastAPI on AWS Lambda?</summary>

Wrap the app with Mangum (`handler = Mangum(app)`) and point the Lambda handler at it, behind API Gateway, a Function URL or an ALB. The FastAPI code doesn't change.
</details>

<details><summary>2. What FastAPI features behave differently on Lambda?</summary>

Background tasks run before the invocation returns, WebSockets and SSE aren't supported through Mangum, lifespan shutdown isn't reliable, and DB pools must be tiny because each concurrent invocation is its own process.
</details>

<details><summary>3. Why might routes 404 behind API Gateway stages?</summary>

The stage prefix (`/prod`) is part of the path. Set `root_path` (or Mangum's `api_gateway_base_path`) so FastAPI strips it when routing and generating URLs.
</details>

<details><summary>4. Where do you create DB engines and HTTP clients on Lambda?</summary>

At module level or in lifespan, so they're created on cold start and reused across warm invocations, with very small connection pools.
</details>

---

### ✅ You can now…
- [ ] Wrap routes with custom `APIRoute` classes.
- [ ] Mount static files, sub-apps and other ASGI apps, and know when to mount vs include.
- [ ] Shape the OpenAPI schema, protect the docs and set up Swagger auth.
- [ ] Generate typed clients from your schema.
- [ ] Find and fix FastAPI performance problems.
- [ ] Deploy with `fastapi run`/Uvicorn, a Dockerfile and health checks.
- [ ] Run FastAPI on Lambda with Mangum and know its limits.

---

<a id="part-13"></a>
## Part 13 — Capstone: the messaging API end to end

This Part puts everything together in one project: settings, lifespan, routers, schemas, async DB, JWT auth with roles, a single error format, cursor pagination, a WebSocket for live messages, background tasks, tests and a Dockerfile. Every file is shown in full. Copy them into the paths given and run `fastapi dev app/main.py`.

### Folder tree
```text
messaging-api/
├── app/
│   ├── __init__.py
│   ├── main.py                    # create_app(): lifespan, middleware, handlers, routers
│   ├── realtime.py                # WebSocket connection manager
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py              # Settings (pydantic-settings)
│   │   ├── security.py            # Argon2 hashing + JWT
│   │   └── errors.py              # domain errors + handlers (one error format)
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py             # engine, SessionLocal, get_db
│   │   └── models.py              # User, Conversation, ConversationMember, Message, Template
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── common.py              # CursorPage[T]
│   │   ├── user.py
│   │   ├── conversation.py
│   │   ├── message.py
│   │   └── template.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── users.py
│   │   ├── conversations.py
│   │   └── messages.py
│   └── api/
│       ├── __init__.py
│       ├── deps.py                # DbSession, CurrentUser, AdminUser, Pagination, MemberConversation
│       └── routes/
│           ├── __init__.py
│           ├── auth.py
│           ├── users.py
│           ├── conversations.py
│           ├── messages.py
│           ├── templates.py
│           └── ws.py
├── tests/
│   ├── conftest.py
│   └── test_messaging.py
├── alembic/                       # alembic init -t async alembic (7.8)
├── .env.example
├── pyproject.toml
└── Dockerfile
```

### How a request flows through the capstone
```mermaid
flowchart LR
    C[Client] --> MW[CORS → RequestContext → GZip]
    MW --> R[/api/v1 routers/]
    R --> D[deps: get_db → get_current_user → MemberConversation]
    D --> S[services: send_message ...]
    S --> DB[(SQLAlchemy async)]
    R --> WS[realtime.manager.broadcast]
    R --> BG[BackgroundTasks: audit log]
    S -. DomainError .-> EH[exception handlers → error envelope]
```

---

### `pyproject.toml` and `.env.example`
```toml
[project]
name = "messaging-api"
version = "1.0.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi[standard]",
    "sqlalchemy[asyncio]>=2.0",
    "aiosqlite",            # swap for asyncpg with Postgres
    "pydantic-settings",
    "pyjwt",
    "pwdlib[argon2]",
    "alembic",
]

[dependency-groups]
dev = ["pytest", "pytest-asyncio", "httpx"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```
```bash
# .env.example — copy to .env for local development
MSG_ENVIRONMENT=dev
MSG_DATABASE_URL=sqlite+aiosqlite:///./messaging.db
MSG_JWT_SECRET=replace-with-at-least-32-random-bytes
MSG_CORS_ORIGINS=["http://localhost:3000"]
```

---

### `app/core/config.py`
```python
from functools import lru_cache
from typing import Literal

from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="MSG_", extra="ignore")

    environment: Literal["dev", "test", "prod"] = "dev"
    database_url: str = "sqlite+aiosqlite:///./messaging.db"
    jwt_secret: SecretStr
    jwt_algorithm: str = "HS256"
    access_token_minutes: int = 15
    refresh_token_days: int = 7
    cors_origins: list[str] = ["http://localhost:3000"]
    max_body_size: int = 1_048_576          # 1 MB for every route by default
    max_message_length: int = 2000


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### `app/core/security.py`
```python
from datetime import datetime, timedelta, timezone
from typing import Any, Literal
from uuid import uuid4

import jwt
from fastapi.concurrency import run_in_threadpool
from pwdlib import PasswordHash

from app.core.config import get_settings

TokenKind = Literal["access", "refresh"]
_hasher = PasswordHash.recommended()                       # Argon2id


async def hash_password(plain: str) -> str:
    return await run_in_threadpool(_hasher.hash, plain)    # CPU-heavy: keep the loop free


async def verify_password(plain: str, hashed: str) -> bool:
    return await run_in_threadpool(_hasher.verify, plain, hashed)


def create_token(user_id: int, kind: TokenKind, role: str = "member") -> str:
    s = get_settings()
    now = datetime.now(timezone.utc)
    ttl = (timedelta(minutes=s.access_token_minutes) if kind == "access"
           else timedelta(days=s.refresh_token_days))
    payload: dict[str, Any] = {"sub": str(user_id), "type": kind, "role": role,
                               "iat": now, "exp": now + ttl, "jti": uuid4().hex}
    return jwt.encode(payload, s.jwt_secret.get_secret_value(), algorithm=s.jwt_algorithm)


def decode_token(token: str, expected: TokenKind) -> dict[str, Any]:
    s = get_settings()
    payload = jwt.decode(token, s.jwt_secret.get_secret_value(), algorithms=[s.jwt_algorithm])
    if payload.get("type") != expected:
        raise jwt.InvalidTokenError("wrong token type")
    return payload
```

### `app/core/errors.py`
```python
import logging
from typing import Any, ClassVar

from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

log = logging.getLogger("app.errors")


class DomainError(Exception):
    status_code: ClassVar[int] = 400
    code: ClassVar[str] = "bad_request"

    def __init__(self, message: str, **details: Any) -> None:
        super().__init__(message)
        self.message, self.details = message, details

class NotFound(DomainError):
    status_code, code = 404, "not_found"

class Conflict(DomainError):
    status_code, code = 409, "conflict"

class PermissionDenied(DomainError):
    status_code, code = 403, "permission_denied"


def envelope(status: int, code: str, message: str, details: Any = None,
             headers: dict[str, str] | None = None) -> JSONResponse:
    body = {"error": {"code": code, "message": message, "details": details or {}}}
    return JSONResponse(body, status_code=status, headers=headers)


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(DomainError)
    async def domain(_: Request, exc: DomainError) -> JSONResponse:
        return envelope(exc.status_code, exc.code, exc.message, exc.details)

    @app.exception_handler(RequestValidationError)
    async def validation(_: Request, exc: RequestValidationError) -> JSONResponse:
        fields = [{"field": ".".join(map(str, e["loc"])), "message": e["msg"]} for e in exc.errors()]
        return envelope(422, "validation_error", "Invalid request", {"fields": fields})

    @app.exception_handler(StarletteHTTPException)
    async def http(_: Request, exc: StarletteHTTPException) -> JSONResponse:
        message = exc.detail if isinstance(exc.detail, str) else "Request failed"
        return envelope(exc.status_code, f"http_{exc.status_code}", message, headers=exc.headers)

    @app.exception_handler(Exception)
    async def unhandled(request: Request, exc: Exception) -> JSONResponse:
        log.exception("Unhandled error on %s %s", request.method, request.url.path)
        return envelope(500, "internal_error", "Something went wrong")
```
> Python: **`map(fn, iterable)`** — applies `fn` to every item, lazily (`map(str, loc)` turns each part into a string).

---

### `app/db/session.py`
```python
from collections.abc import AsyncIterator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.pool import NullPool

from app.core.config import get_settings

_settings = get_settings()
engine = create_async_engine(
    _settings.database_url,
    pool_pre_ping=True,
    poolclass=NullPool if _settings.environment == "test" else None,  # no pooled conns in tests
)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)


async def get_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session
```

### `app/db/models.py`
```python
from datetime import datetime, timezone

from sqlalchemy import ForeignKey, String, Text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


def utcnow() -> datetime:
    return datetime.now(timezone.utc)


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    display_name: Mapped[str] = mapped_column(String(40))
    password_hash: Mapped[str] = mapped_column(String(255))
    role: Mapped[str] = mapped_column(String(20), default="member")
    is_active: Mapped[bool] = mapped_column(default=True)
    created_at: Mapped[datetime] = mapped_column(default=utcnow)


class Conversation(Base):
    __tablename__ = "conversations"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    created_at: Mapped[datetime] = mapped_column(default=utcnow)


class ConversationMember(Base):
    __tablename__ = "conversation_members"
    conversation_id: Mapped[int] = mapped_column(ForeignKey("conversations.id"), primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), primary_key=True)


class Message(Base):
    __tablename__ = "messages"
    id: Mapped[int] = mapped_column(primary_key=True)
    conversation_id: Mapped[int] = mapped_column(ForeignKey("conversations.id"), index=True)
    sender_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    body: Mapped[str] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(default=utcnow)
    edited_at: Mapped[datetime | None] = mapped_column(default=None)


class Template(Base):
    __tablename__ = "templates"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)
    content: Mapped[str] = mapped_column(Text)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
```

---

### `app/schemas/common.py` and `app/schemas/user.py`
```python
# app/schemas/common.py
from typing import Generic, TypeVar

from pydantic import BaseModel

T = TypeVar("T")


class CursorPage(BaseModel, Generic[T]):
    items: list[T]
    next_cursor: int | None = None
```
```python
# app/schemas/user.py
from pydantic import BaseModel, ConfigDict, EmailStr, Field


class UserCreate(BaseModel):
    model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
    email: EmailStr
    display_name: str = Field(min_length=2, max_length=40)
    password: str = Field(min_length=8, max_length=128)


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    email: EmailStr
    display_name: str
    role: str


class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"
```

### `app/schemas/conversation.py` and `app/schemas/message.py`
```python
# app/schemas/conversation.py
from datetime import datetime

from pydantic import BaseModel, ConfigDict, Field


class ConversationCreate(BaseModel):
    model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
    title: str = Field(min_length=1, max_length=100)
    member_ids: list[int] = Field(min_length=1, max_length=50)   # besides the creator


class ConversationOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    created_at: datetime
```
```python
# app/schemas/message.py
from datetime import datetime

from pydantic import BaseModel, ConfigDict, Field


class MessageCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    body: str = Field(min_length=1, max_length=2000)


class MessageUpdate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    body: str | None = Field(default=None, min_length=1, max_length=2000)


class MessageOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    conversation_id: int
    sender_id: int
    body: str
    created_at: datetime
    edited_at: datetime | None
```

### `app/schemas/template.py`
```python
import re
from typing import Self

from pydantic import BaseModel, ConfigDict, Field, model_validator

VAR = re.compile(r"\{(\w+)\}")


class TemplateCreate(BaseModel):
    model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
    name: str = Field(min_length=2, max_length=50, pattern=r"^[a-z0-9_]+$")
    content: str = Field(min_length=1, max_length=2000)

    @model_validator(mode="after")
    def has_valid_placeholders(self) -> Self:
        if "{" in self.content and not VAR.search(self.content):
            raise ValueError("placeholders must look like {name}")
        return self


class TemplateOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
    content: str


class TemplateRender(BaseModel):
    variables: dict[str, str] = {}

    def apply(self, content: str) -> str:
        # Plain replacement on purpose: str.format() on user content could read attributes.
        return VAR.sub(lambda m: self.variables.get(m.group(1), m.group(0)), content)
```
> Python: **`re`** — the standard regular-expression library; `re.compile` builds a pattern, `.search` finds a match, `.sub` replaces matches (here with a function).

---

### `app/services/users.py`
```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.errors import Conflict
from app.core.security import hash_password, verify_password
from app.db.models import User
from app.schemas.user import UserCreate


async def register(db: AsyncSession, data: UserCreate) -> User:
    if await db.scalar(select(User.id).where(User.email == data.email)):
        raise Conflict("Email already registered")
    user = User(email=data.email, display_name=data.display_name,
                password_hash=await hash_password(data.password))
    db.add(user)
    await db.commit()
    return user


async def authenticate(db: AsyncSession, email: str, password: str) -> User | None:
    user = await db.scalar(select(User).where(User.email == email))
    if user is None or not user.is_active or not await verify_password(password, user.password_hash):
        return None
    return user
```

### `app/services/conversations.py`
```python
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.errors import NotFound
from app.db.models import Conversation, ConversationMember, User
from app.schemas.conversation import ConversationCreate


async def create(db: AsyncSession, creator: User, data: ConversationCreate) -> Conversation:
    member_ids = set(data.member_ids) | {creator.id}
    found = await db.scalar(select(func.count()).select_from(User).where(User.id.in_(member_ids)))
    if found != len(member_ids):
        raise NotFound("One or more users not found")
    conv = Conversation(title=data.title)
    db.add(conv)
    await db.flush()                                        # get conv.id
    db.add_all(ConversationMember(conversation_id=conv.id, user_id=uid) for uid in member_ids)
    await db.commit()                                       # one transaction for both
    return conv


async def list_for_user(db: AsyncSession, user: User) -> list[Conversation]:
    stmt = (select(Conversation).join(ConversationMember)
            .where(ConversationMember.user_id == user.id).order_by(Conversation.id.desc()))
    return list(await db.scalars(stmt))


async def get_if_member(db: AsyncSession, conversation_id: int, user_id: int) -> Conversation:
    stmt = (select(Conversation).join(ConversationMember)
            .where(Conversation.id == conversation_id, ConversationMember.user_id == user_id))
    conv = await db.scalar(stmt)
    if conv is None:
        raise NotFound("Conversation not found")            # same error for "not a member"
    return conv
```

### `app/services/messages.py`
```python
from datetime import datetime, timezone

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.errors import NotFound, PermissionDenied
from app.db.models import Conversation, Message, User
from app.schemas.message import MessageUpdate


async def send(db: AsyncSession, conv: Conversation, sender: User, body: str) -> Message:
    msg = Message(conversation_id=conv.id, sender_id=sender.id, body=body)
    db.add(msg)
    await db.commit()
    return msg


async def list_page(db: AsyncSession, conv_id: int, limit: int,
                    before_id: int | None) -> tuple[list[Message], int | None]:
    stmt = (select(Message).where(Message.conversation_id == conv_id)
            .order_by(Message.id.desc()).limit(limit + 1))
    if before_id is not None:
        stmt = stmt.where(Message.id < before_id)
    rows = list(await db.scalars(stmt))
    has_more = len(rows) > limit
    rows = rows[:limit]
    return rows, (rows[-1].id if has_more else None)


async def edit(db: AsyncSession, message_id: int, user: User, data: MessageUpdate) -> Message:
    msg = await db.get(Message, message_id)
    if msg is None:
        raise NotFound("Message not found")
    if msg.sender_id != user.id:
        raise PermissionDenied("Only the sender can edit this message")
    for field, value in data.model_dump(exclude_unset=True).items():
        setattr(msg, field, value)
    msg.edited_at = datetime.now(timezone.utc)
    await db.commit()
    return msg


async def delete(db: AsyncSession, message_id: int, user: User) -> int:
    msg = await db.get(Message, message_id)
    if msg is None:
        raise NotFound("Message not found")
    if msg.sender_id != user.id and user.role != "admin":
        raise PermissionDenied("Not allowed to delete this message")
    conv_id = msg.conversation_id
    await db.delete(msg)
    await db.commit()
    return conv_id
```
> Python: **`tuple[A, B]`** — the type of a fixed-size tuple whose first item is `A` and second is `B`.

---

### `app/api/deps.py`
```python
from dataclasses import dataclass
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, Path, Query, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.config import Settings, get_settings
from app.core.security import decode_token
from app.db.models import Conversation, User
from app.db.session import get_db
from app.services import conversations as conv_service

DbSession = Annotated[AsyncSession, Depends(get_db)]
SettingsDep = Annotated[Settings, Depends(get_settings)]
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/token")


async def get_current_user(token: Annotated[str, Depends(oauth2_scheme)], db: DbSession) -> User:
    unauthorized = HTTPException(status.HTTP_401_UNAUTHORIZED, "Could not validate credentials",
                                 headers={"WWW-Authenticate": "Bearer"})
    try:
        user_id = int(decode_token(token, "access")["sub"])
    except (jwt.InvalidTokenError, KeyError, ValueError):
        raise unauthorized
    user = await db.get(User, user_id)
    if user is None or not user.is_active:
        raise unauthorized
    return user

CurrentUser = Annotated[User, Depends(get_current_user)]


def require_role(*roles: str):
    async def checker(user: CurrentUser) -> User:
        if user.role not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient role")
        return user
    return checker

AdminUser = Annotated[User, Depends(require_role("admin"))]


@dataclass
class CursorParams:
    limit: Annotated[int, Query(ge=1, le=100)] = 50
    before_id: Annotated[int | None, Query(gt=0)] = None

Pagination = Annotated[CursorParams, Depends()]


async def get_member_conversation(conversation_id: Annotated[int, Path(gt=0)],
                                  user: CurrentUser, db: DbSession) -> Conversation:
    return await conv_service.get_if_member(db, conversation_id, user.id)

MemberConversation = Annotated[Conversation, Depends(get_member_conversation)]
```

### `app/realtime.py`
```python
import asyncio
from collections import defaultdict
from typing import Any

from fastapi import WebSocket


class ConnectionManager:
    """Live sockets per conversation, in THIS process. Use Redis pub/sub for many workers."""

    def __init__(self) -> None:
        self.rooms: defaultdict[int, set[WebSocket]] = defaultdict(set)

    async def connect(self, cid: int, ws: WebSocket) -> None:
        await ws.accept()
        self.rooms[cid].add(ws)

    def disconnect(self, cid: int, ws: WebSocket) -> None:
        self.rooms[cid].discard(ws)

    async def broadcast(self, cid: int, event: dict[str, Any]) -> None:
        sockets = list(self.rooms[cid])
        results = await asyncio.gather(*(ws.send_json(event) for ws in sockets),
                                       return_exceptions=True)
        for ws, result in zip(sockets, results):
            if isinstance(result, Exception):
                self.disconnect(cid, ws)


manager = ConnectionManager()
```

---

### `app/api/routes/auth.py`
```python
from typing import Annotated

import jwt
from fastapi import APIRouter, Cookie, Depends, HTTPException, Response, status
from fastapi.security import OAuth2PasswordRequestForm

from app.api.deps import DbSession, SettingsDep
from app.core.security import create_token, decode_token
from app.db.models import User
from app.schemas.user import Token, UserCreate, UserOut
from app.services import users as user_service

router = APIRouter(prefix="/auth", tags=["auth"])
BAD_CREDENTIALS = HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid credentials",
                                headers={"WWW-Authenticate": "Bearer"})


def _issue(response: Response, user: User, secure: bool) -> Token:
    response.set_cookie("refresh_token", create_token(user.id, "refresh", user.role),
                        httponly=True, secure=secure, samesite="strict", path="/api/v1/auth")
    return Token(access_token=create_token(user.id, "access", user.role))


@router.post("/register", status_code=status.HTTP_201_CREATED)
async def register(data: UserCreate, db: DbSession) -> UserOut:
    return UserOut.model_validate(await user_service.register(db, data))


@router.post("/token")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()], response: Response,
                db: DbSession, settings: SettingsDep) -> Token:
    user = await user_service.authenticate(db, form.username, form.password)
    if user is None:
        raise BAD_CREDENTIALS
    return _issue(response, user, secure=settings.environment == "prod")


@router.post("/refresh")
async def refresh(response: Response, db: DbSession, settings: SettingsDep,
                  refresh_token: Annotated[str | None, Cookie()] = None) -> Token:
    try:
        user = await db.get(User, int(decode_token(refresh_token or "", "refresh")["sub"]))
    except (jwt.InvalidTokenError, KeyError, ValueError):
        raise BAD_CREDENTIALS
    if user is None or not user.is_active:
        raise BAD_CREDENTIALS
    return _issue(response, user, secure=settings.environment == "prod")
```

### `app/api/routes/users.py` and `app/api/routes/conversations.py`
```python
# app/api/routes/users.py
from fastapi import APIRouter

from app.api.deps import CurrentUser
from app.schemas.user import UserOut

router = APIRouter(prefix="/users", tags=["users"])


@router.get("/me")
async def read_me(user: CurrentUser) -> UserOut:
    return UserOut.model_validate(user)
```
```python
# app/api/routes/conversations.py
from fastapi import APIRouter, status

from app.api.deps import CurrentUser, DbSession, MemberConversation
from app.schemas.conversation import ConversationCreate, ConversationOut
from app.services import conversations as service

router = APIRouter(prefix="/conversations", tags=["conversations"])


@router.post("", status_code=status.HTTP_201_CREATED)
async def create_conversation(data: ConversationCreate, user: CurrentUser,
                              db: DbSession) -> ConversationOut:
    return ConversationOut.model_validate(await service.create(db, user, data))


@router.get("")
async def my_conversations(user: CurrentUser, db: DbSession) -> list[ConversationOut]:
    return [ConversationOut.model_validate(c) for c in await service.list_for_user(db, user)]


@router.get("/{conversation_id}")
async def get_conversation(conv: MemberConversation) -> ConversationOut:
    return ConversationOut.model_validate(conv)
```

### `app/api/routes/messages.py`
```python
import logging

from fastapi import APIRouter, BackgroundTasks, status

from app.api.deps import CurrentUser, DbSession, MemberConversation, Pagination
from app.realtime import manager
from app.schemas.common import CursorPage
from app.schemas.message import MessageCreate, MessageOut, MessageUpdate
from app.services import messages as service

router = APIRouter(tags=["messages"])
audit = logging.getLogger("app.audit")


def write_audit(action: str, user_id: int, message_id: int) -> None:     # runs after response
    audit.info("%s user=%s message=%s", action, user_id, message_id)


@router.get("/conversations/{conversation_id}/messages")
async def list_messages(conv: MemberConversation, page: Pagination,
                        db: DbSession) -> CursorPage[MessageOut]:
    rows, cursor = await service.list_page(db, conv.id, page.limit, page.before_id)
    return CursorPage(items=[MessageOut.model_validate(r) for r in rows], next_cursor=cursor)


@router.post("/conversations/{conversation_id}/messages", status_code=status.HTTP_201_CREATED)
async def send_message(data: MessageCreate, conv: MemberConversation, user: CurrentUser,
                       db: DbSession, background: BackgroundTasks) -> MessageOut:
    out = MessageOut.model_validate(await service.send(db, conv, user, data.body))
    await manager.broadcast(conv.id, {"type": "message.created", "message": out.model_dump(mode="json")})
    background.add_task(write_audit, "message.created", user.id, out.id)
    return out


@router.patch("/messages/{message_id}")
async def edit_message(message_id: int, data: MessageUpdate, user: CurrentUser,
                       db: DbSession) -> MessageOut:
    out = MessageOut.model_validate(await service.edit(db, message_id, user, data))
    await manager.broadcast(out.conversation_id, {"type": "message.edited", "message": out.model_dump(mode="json")})
    return out


@router.delete("/messages/{message_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_message(message_id: int, user: CurrentUser, db: DbSession) -> None:
    conv_id = await service.delete(db, message_id, user)
    await manager.broadcast(conv_id, {"type": "message.deleted", "id": message_id})
```

### `app/api/routes/templates.py`
```python
from fastapi import APIRouter, status
from sqlalchemy import select

from app.api.deps import AdminUser, CurrentUser, DbSession
from app.core.errors import Conflict, NotFound
from app.db.models import Template
from app.schemas.template import TemplateCreate, TemplateOut, TemplateRender

router = APIRouter(prefix="/templates", tags=["templates"])


@router.get("")
async def list_templates(_: CurrentUser, db: DbSession) -> list[TemplateOut]:
    return [TemplateOut.model_validate(t) for t in await db.scalars(select(Template).order_by(Template.name))]


@router.post("", status_code=status.HTTP_201_CREATED)
async def create_template(data: TemplateCreate, admin: AdminUser, db: DbSession) -> TemplateOut:
    if await db.scalar(select(Template.id).where(Template.name == data.name)):
        raise Conflict("Template name already used", name=data.name)
    tpl = Template(**data.model_dump(), owner_id=admin.id)
    db.add(tpl)
    await db.commit()
    return TemplateOut.model_validate(tpl)


@router.post("/{template_id}/render")
async def render_template(template_id: int, data: TemplateRender, _: CurrentUser,
                          db: DbSession) -> dict[str, str]:
    tpl = await db.get(Template, template_id)
    if tpl is None:
        raise NotFound("Template not found")
    return {"text": data.apply(tpl.content)}
```

### `app/api/routes/ws.py`
```python
from typing import Annotated

import jwt
from fastapi import APIRouter, Query, WebSocket, WebSocketDisconnect, WebSocketException, status

from app.core.errors import NotFound
from app.core.security import decode_token
from app.db.session import SessionLocal
from app.realtime import manager
from app.services import conversations as conv_service

router = APIRouter()


async def ws_member(conversation_id: int, token: Annotated[str, Query()]) -> int:
    """Check the token and membership with a SHORT session; don't hold a DB connection
    for the whole life of the socket."""
    try:
        user_id = int(decode_token(token, "access")["sub"])
        async with SessionLocal() as db:
            await conv_service.get_if_member(db, conversation_id, user_id)
    except (jwt.InvalidTokenError, KeyError, ValueError, NotFound):
        raise WebSocketException(code=status.WS_1008_POLICY_VIOLATION)
    return user_id


@router.websocket("/ws/conversations/{conversation_id}")
async def conversation_socket(websocket: WebSocket, conversation_id: int, token: str) -> None:
    user_id = await ws_member(conversation_id, token)
    await manager.connect(conversation_id, websocket)
    try:
        while True:                                   # clients may send typing indicators
            event = await websocket.receive_json()
            if event.get("type") == "typing":
                await manager.broadcast(conversation_id, {"type": "typing", "user_id": user_id})
    except WebSocketDisconnect:
        manager.disconnect(conversation_id, websocket)
```

---

### `app/main.py`
```python
import logging
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import APIRouter, FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware

from app.api.routes import auth, conversations, messages, templates, users, ws
from app.core.config import get_settings
from app.core.errors import register_exception_handlers
from app.db.models import Base
from app.db.session import engine

logging.basicConfig(level=logging.INFO)


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()                          # fail fast on bad config
    if settings.environment != "prod":                 # prod uses Alembic migrations
        async with engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()


def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(title="Messaging API", version="1.0.0", lifespan=lifespan,
                  max_body_size=settings.max_body_size,
                  docs_url=None if settings.environment == "prod" else "/docs")
    register_exception_handlers(app)

    api = APIRouter(prefix="/api/v1")
    for module in (auth, users, conversations, messages, templates):
        api.include_router(module.router)
    app.include_router(api)
    app.include_router(ws.router)                      # /ws/... outside the versioned prefix

    app.add_middleware(GZipMiddleware, minimum_size=1000)          # innermost
    app.add_middleware(CORSMiddleware, allow_origins=settings.cors_origins,
                       allow_credentials=True, allow_methods=["*"],
                       allow_headers=["Authorization", "Content-Type"])  # outermost

    @app.get("/healthz", include_in_schema=False)
    async def healthz() -> dict[str, bool]:
        return {"ok": True}

    return app


app = create_app()
```
(Add the request-ID middleware from 9.4 as `app/core/middleware.py` and register it between CORS and GZip if you want request IDs in the logs.)

---

### `tests/conftest.py`
```python
import os
from collections.abc import Callable, Iterator
from pathlib import Path

# Settings must be set BEFORE the app (and its engine) is imported.
os.environ.update(MSG_ENVIRONMENT="test", MSG_JWT_SECRET="test-secret-" + "x" * 32,
                  MSG_DATABASE_URL="sqlite+aiosqlite:///./test_messaging.db")

import pytest
from fastapi.testclient import TestClient

from app.main import app

TEST_DB = Path("test_messaging.db")


@pytest.fixture
def client() -> Iterator[TestClient]:
    TEST_DB.unlink(missing_ok=True)                    # fresh DB per test (NullPool in tests)
    with TestClient(app) as c:                         # runs lifespan → create_all
        yield c
    TEST_DB.unlink(missing_ok=True)


@pytest.fixture
def signup(client: TestClient) -> Callable[[str], dict]:
    """Register + log in a user; return {"id", "headers", "token"}."""
    def _signup(name: str) -> dict:
        email, password = f"{name}@example.com", "correct-horse"
        r = client.post("/api/v1/auth/register",
                        json={"email": email, "display_name": name.title(), "password": password})
        assert r.status_code == 201, r.text
        token = client.post("/api/v1/auth/token",
                            data={"username": email, "password": password}).json()["access_token"]
        return {"id": r.json()["id"], "token": token,
                "headers": {"Authorization": f"Bearer {token}"}}
    return _signup
```
> Python: **`os.environ`** — a dict-like view of the process's environment variables; changing it affects code that reads settings afterwards.
>
> Python: **`Path.unlink(missing_ok=True)`** — deletes a file, without error if it doesn't exist.

### `tests/test_messaging.py`
```python
from fastapi.testclient import TestClient

API = "/api/v1"


def test_full_conversation_flow(client: TestClient, signup) -> None:
    ana, bo = signup("ana"), signup("bo")
    conv = client.post(f"{API}/conversations", headers=ana["headers"],
                       json={"title": "Lunch", "member_ids": [bo["id"]]})
    assert conv.status_code == 201
    cid = conv.json()["id"]

    with client.websocket_connect(f"/ws/conversations/{cid}?token={bo['token']}") as ws:
        sent = client.post(f"{API}/conversations/{cid}/messages", headers=ana["headers"],
                           json={"body": "Pizza at 12?"})
        assert sent.status_code == 201
        event = ws.receive_json()                       # Bo gets it live
        assert event["type"] == "message.created"
        assert event["message"]["body"] == "Pizza at 12?"

    page = client.get(f"{API}/conversations/{cid}/messages", headers=bo["headers"]).json()
    assert [m["body"] for m in page["items"]] == ["Pizza at 12?"]
    assert page["next_cursor"] is None


def test_non_member_gets_404(client: TestClient, signup) -> None:
    ana, bo, eve = signup("ana"), signup("bo"), signup("eve")
    cid = client.post(f"{API}/conversations", headers=ana["headers"],
                      json={"title": "Private", "member_ids": [bo["id"]]}).json()["id"]
    r = client.get(f"{API}/conversations/{cid}/messages", headers=eve["headers"])
    assert r.status_code == 404
    assert r.json()["error"]["code"] == "not_found"


def test_only_sender_can_edit(client: TestClient, signup) -> None:
    ana, bo = signup("ana"), signup("bo")
    cid = client.post(f"{API}/conversations", headers=ana["headers"],
                      json={"title": "T", "member_ids": [bo["id"]]}).json()["id"]
    mid = client.post(f"{API}/conversations/{cid}/messages", headers=ana["headers"],
                      json={"body": "hi"}).json()["id"]
    assert client.patch(f"{API}/messages/{mid}", headers=bo["headers"],
                        json={"body": "hacked"}).status_code == 403
    assert client.patch(f"{API}/messages/{mid}", headers=ana["headers"],
                        json={"body": "hello"}).json()["body"] == "hello"


def test_errors_use_one_format(client: TestClient, signup) -> None:
    ana = signup("ana")
    bad = client.post(f"{API}/conversations", headers=ana["headers"], json={"title": ""})
    assert bad.status_code == 422 and bad.json()["error"]["code"] == "validation_error"
    assert client.get(f"{API}/users/me").status_code == 401
    assert client.post(f"{API}/templates", headers=ana["headers"],
                       json={"name": "welcome", "content": "Hi {name}"}).status_code == 403
```
Run: `pytest -q`.

### `Dockerfile`
```dockerfile
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
RUN adduser --disabled-password --gecos "" appuser
COPY pyproject.toml .
RUN pip install --no-cache-dir .
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .
USER appuser
EXPOSE 8000
CMD ["fastapi", "run", "app/main.py", "--port", "8000", "--proxy-headers"]
```
Deploy steps: build the image → run `alembic upgrade head` as a one-off job with `MSG_ENVIRONMENT=prod` → start containers with `MSG_DATABASE_URL` (asyncpg) and `MSG_JWT_SECRET` from your secret store.

### What each Part contributed

| Feature in the capstone | Where it was taught |
|---|---|
| `Settings` + `get_settings` | 3.7 |
| `lifespan`, `create_app()` | 9.1, 2.8 |
| Versioned routers | 2.7 |
| In / Out schemas, `from_attributes`, `extra="forbid"` | 3.x, 4.1 |
| `get_db`, services, transactions | 7.1–7.4 |
| Argon2 + JWT access/refresh, `CurrentUser`, `AdminUser` | 8.2–8.4, 5.9 |
| `MemberConversation` (load + authorise) | 5.2 |
| One error envelope, domain errors | 6.3, 6.5 |
| Cursor pagination, `CursorPage[T]` | 7.6, 3.6 |
| WebSocket broadcast | 10.2 |
| `BackgroundTasks` audit log | 10.1 |
| `max_body_size`, CORS, GZip, order | 10.5, 8.5, 9.5 |
| Tests with `TestClient` and WebSockets | 11.1, 11.4 |
| Dockerfile, `fastapi run` | 12.6 |

### ✅ You can now…
- [ ] Lay out a complete FastAPI project and explain why each file exists.
- [ ] Wire settings, lifespan, middleware, handlers and versioned routers in an app factory.
- [ ] Build authenticated, authorised CRUD with async SQLAlchemy and services.
- [ ] Push live updates over WebSockets and run follow-up work in background tasks.
- [ ] Test the whole flow (HTTP + WebSocket) and ship it in a container.

---

<a id="part-14"></a>
## Part 14 — Interview prep

<a id="s14-1"></a>
### 14.1 Top 60 FastAPI interview questions with model answers

#### Part 1 — How FastAPI works
<details><summary>1. What is FastAPI built on?</summary>

Starlette (ASGI web layer: routing, requests, middleware, WebSockets), Pydantic (validation and serialisation), and FastAPI's own layer that reads type hints to build dependency injection, validation and OpenAPI. It runs on an ASGI server such as Uvicorn.
</details>

<details><summary>2. How are `def` and `async def` endpoints executed differently?</summary>

`async def` runs on the event loop; `def` runs in AnyIO's thread pool (40 threads by default). Blocking code in `async def` freezes the whole worker.
</details>

<details><summary>3. Describe the request lifecycle.</summary>

Uvicorn → ServerErrorMiddleware → user middleware → ExceptionMiddleware → router → dependency resolution + parameter validation (422 on failure) → endpoint → response-model validation and serialisation → response out through middleware → background tasks → yield-dependency teardown (default scope).
</details>

<details><summary>4. How are the docs generated?</summary>

`app.openapi()` walks the routes and their dependency trees, asks Pydantic for JSON Schemas and builds an OpenAPI 3.1 document, cached on the app. `/docs` (Swagger UI) and `/redoc` render it.
</details>

<details><summary>5. What is ASGI?</summary>

The async Python standard interface between servers and apps: `async def app(scope, receive, send)`. It supports concurrency, WebSockets, streaming and lifespan events; WSGI is the older synchronous standard.
</details>

#### Part 2 — Routing & parameters
<details><summary>6. How does FastAPI decide whether a parameter is path, query or body?</summary>

In the path template → path. Simple types → query. Pydantic models → body. Explicit `Query/Path/Body/Header/Cookie/Form/File` markers override this.
</details>

<details><summary>7. Why does route order matter?</summary>

The first matching route wins, so `/users/me` must be declared before `/users/{user_id}`.
</details>

<details><summary>8. How do you accept a list in the query string?</summary>

`tags: Annotated[list[str], Query()] = []` for `?tags=a&tags=b`.
</details>

<details><summary>9. What does `Body(embed=True)` do?</summary>

It expects the model under a key named after the parameter: `{"message": {...}}`.
</details>

<details><summary>10. Why use `Annotated`?</summary>

Real defaults, type-checker friendly, reusable aliases (`CurrentUser`), no ordering problems. It's the officially recommended style.
</details>

<details><summary>11. What is `APIRouter` for, and how do you version an API?</summary>

Grouping routes with a shared prefix, tags, dependencies and responses; versioning via parent routers like `/api/v1` and `/api/v2`.
</details>

#### Part 3 — Pydantic v2
<details><summary>12. `x: int | None` vs `x: int | None = None`?</summary>

The first is required (but may be null); the second is optional.
</details>

<details><summary>13. `field_validator` modes?</summary>

`before` gets raw input (normalise); `after` (default) gets the parsed value (rules); `wrap` controls the default validation. Cross-field checks: `model_validator(mode="after")`.
</details>

<details><summary>14. What is a discriminated union?</summary>

A union of models with a `Literal` tag field and `Field(discriminator="type")`; Pydantic validates only the tagged member: faster, clearer errors, proper OpenAPI.
</details>

<details><summary>15. `model_dump()` vs `model_dump(mode="json")` vs `model_dump_json()`?</summary>

Python objects; JSON-safe Python values; a JSON string made in Rust.
</details>

<details><summary>16. What is `from_attributes`?</summary>

It lets a model read data from object attributes (ORM objects). It was `orm_mode` in v1.
</details>

<details><summary>17. How do you load config?</summary>

`pydantic-settings` `BaseSettings` with env vars and `.env`, an `@lru_cache` `get_settings()`, injected via `Depends`.
</details>

<details><summary>18. Name key v1 → v2 changes.</summary>

`model_config`, `from_attributes`, `model_dump`/`model_validate`, `field_validator`/`model_validator`, `RootModel`, `TypeAdapter`, `pydantic-settings` as a separate package, `Optional` no longer implies a default, Rust core.
</details>

#### Part 4 — Responses
<details><summary>19. What does `response_model` do?</summary>

It validates, filters and documents the output. Fields not in the model are dropped, which stops internal fields from leaking.
</details>

<details><summary>20. Return annotation vs `response_model`?</summary>

The return annotation works as the response model; `response_model` wins if both are given. Use `response_model` when you return an internal type.
</details>

<details><summary>21. When do you need `response_model=None`?</summary>

When the return annotation isn't a valid Pydantic type (e.g. `Model | RedirectResponse`) or you want no validation.
</details>

<details><summary>22. How do you stream large responses?</summary>

`StreamingResponse` with a generator for raw bytes or text; in recent FastAPI, a `yield` path operation typed `AsyncIterator[Item]` streams validated JSON Lines; `EventSourceResponse` for SSE.
</details>

<details><summary>23. What is `jsonable_encoder`?</summary>

It converts models, datetimes, UUIDs etc. into JSON-compatible Python data; needed when you build `JSONResponse`s or store data yourself.
</details>

#### Part 5 — Dependency injection
<details><summary>24. How does FastAPI resolve dependencies?</summary>

It builds a dependency graph from signatures at startup; for each request it solves it depth-first, caching each dependency's result for that request.
</details>

<details><summary>25. What does `use_cache=False` do?</summary>

It forces a fresh call even if the dependency already ran in this request.
</details>

<details><summary>26. How do `yield` dependencies work?</summary>

Setup before `yield`, the value is injected, teardown after (LIFO). Endpoint exceptions are raised at the `yield`; catch, roll back and re-raise.
</details>

<details><summary>27. What do the dependency `scope` values mean?</summary>

`"request"` (default): teardown after the response is sent. `"function"`: teardown right after the endpoint returns. `"lifespan"`: run once at startup, shared, teardown at shutdown.
</details>

<details><summary>28. How do you write a parameterised dependency?</summary>

A class with `__init__(config)` and `__call__(request params)`, or a factory returning a closure, e.g. `require_role("admin")`.
</details>

<details><summary>29. `Security` vs `Depends`?</summary>

`Security` adds OAuth2 scopes that add up along the graph into `SecurityScopes` and into the OpenAPI security requirements.
</details>

<details><summary>30. How do you replace dependencies in tests?</summary>

`app.dependency_overrides[original] = fake`, cleared after each test.
</details>

#### Part 6 — Errors
<details><summary>31. Why `raise HTTPException` and not `return`?</summary>

Raising stops execution anywhere (including in dependencies) and the handler turns it into a response.
</details>

<details><summary>32. How do you return a consistent error format?</summary>

Handlers for `RequestValidationError`, `starlette.exceptions.HTTPException`, your `DomainError` base class and `Exception`, all producing one envelope.
</details>

<details><summary>33. Starlette vs FastAPI `HTTPException`?</summary>

FastAPI's subclasses Starlette's and allows any `detail`. Routing 404/405 raise Starlette's, so register handlers on Starlette's class.
</details>

<details><summary>34. Where should domain → HTTP mapping live?</summary>

In exception handlers. Services raise domain errors with `status_code`/`code` class attributes.
</details>

#### Part 7 — Databases
<details><summary>35. How do you manage sessions?</summary>

One engine and sessionmaker per process; one `AsyncSession` per request via a `yield` dependency (`async with SessionLocal() as s: yield s`).
</details>

<details><summary>36. Why `expire_on_commit=False` with async?</summary>

So attributes don't expire after commit, which would trigger implicit lazy I/O and `MissingGreenlet`.
</details>

<details><summary>37. How do you implement PATCH?</summary>

An all-optional Update schema plus `model_dump(exclude_unset=True)`, `setattr` on the ORM object, then commit.
</details>

<details><summary>38. Sync SQLAlchemy in FastAPI?</summary>

Fine with `def` endpoints and dependencies (thread pool); never from `async def`.
</details>

<details><summary>39. Offset vs cursor pagination?</summary>

Offset is simple but slow when deep and unstable; cursor/keyset is fast and stable at any depth. Use cursors for messages and feeds.
</details>

<details><summary>40. How do you handle schema migrations?</summary>

Alembic (`revision --autogenerate`, review, `upgrade head` as a deploy step); never `create_all` in production.
</details>

#### Part 8 — Security
<details><summary>41. What does `OAuth2PasswordBearer` do?</summary>

It extracts the bearer token (401 if missing) and documents the scheme. It doesn't validate the token.
</details>

<details><summary>42. Describe a JWT login flow.</summary>

The form login checks the Argon2 hash and returns a short access JWT plus a refresh token (httponly cookie). `get_current_user` decodes it (signature, `exp`, `type`) and loads the user. `/refresh` issues new tokens.
</details>

<details><summary>43. How do you restrict a route to admins?</summary>

A `require_role("admin")` dependency depending on the current user and raising 403.
</details>

<details><summary>44. CORS with credentials?</summary>

Explicit `allow_origins` (never `*`) with `allow_credentials=True`; `CORSMiddleware` added last (outermost).
</details>

<details><summary>45. How do you verify webhook signatures?</summary>

A dependency reads `await request.body()`, computes the HMAC with the shared secret, compares with `hmac.compare_digest`, and checks a timestamp against replays.
</details>

#### Part 9 — Middleware, lifespan, state
<details><summary>46. Why `lifespan` over `on_event`?</summary>

Setup and teardown in one scope, works with `async with`, matches the ASGI spec. `on_event` is deprecated and ignored when `lifespan` is set.
</details>

<details><summary>47. `app.state` vs `request.state`?</summary>

Process-wide vs per-request. Neither is shared across workers.
</details>

<details><summary>48. Pure ASGI vs `BaseHTTPMiddleware`?</summary>

Pure ASGI is faster, handles WebSockets and streaming, and has no extra task per request; `BaseHTTPMiddleware` is simpler to write.
</details>

<details><summary>49. How do you put request IDs in logs?</summary>

Pure ASGI middleware sets a `ContextVar`; a `logging.Filter` adds it to every record; it's echoed in an `X-Request-ID` header.
</details>

<details><summary>50. Middleware order?</summary>

The last added is outermost. CORS goes last (outermost), GZip near the app.
</details>

#### Part 10 — Async features
<details><summary>51. `BackgroundTasks` limits?</summary>

Same process, after the response; no persistence, retries or scheduling; lost on crash. Use a task queue for anything that matters.
</details>

<details><summary>52. How do you scale WebSocket broadcasts across workers?</summary>

Redis pub/sub (or another broker): each process subscribes in lifespan and forwards to its local sockets.
</details>

<details><summary>53. SSE in FastAPI?</summary>

`response_class=EventSourceResponse` on a path operation that yields models or `ServerSentEvent`s (recent FastAPI), or `StreamingResponse` with `text/event-stream` in older versions.
</details>

<details><summary>54. How should you call external APIs?</summary>

One shared `httpx.AsyncClient` (lifespan or `scope="lifespan"` dependency) with timeouts; map failures to 502/504; mock it with `MockTransport` in tests.
</details>

<details><summary>55. How do you limit upload sizes?</summary>

`max_body_size` on the app, router or route (413), a proxy limit, chunked reads with per-file checks.
</details>

#### Part 11 — Testing
<details><summary>56. `TestClient` vs `httpx.AsyncClient`?</summary>

`TestClient`: sync tests, own loop in a thread, lifespan with `with`, WebSockets supported. `AsyncClient` + `ASGITransport`: async tests on the same loop as async fixtures, no lifespan (use `LifespanManager`).
</details>

<details><summary>57. How do you isolate DB state per test?</summary>

An outer transaction per test, the session bound with `join_transaction_mode="create_savepoint"`, `get_db` overridden, rollback at the end.
</details>

#### Part 12 — Advanced
<details><summary>58. When would you write a custom `APIRoute`?</summary>

For per-router behaviour that needs the body or the final response (body logging, timing, custom `Request` classes).
</details>

<details><summary>59. `include_router` vs `mount`?</summary>

`include_router` merges routes into one app; `mount` delegates a prefix to a separate ASGI app (static files, sub-apps).
</details>

<details><summary>60. How do you run FastAPI in production?</summary>

`fastapi run` or Uvicorn without reload behind a proxy, with `--proxy-headers`, graceful shutdown, one process per container (or workers = cores on a VM), health checks, migrations as a separate step.
</details>

---

<a id="s14-2"></a>
### 14.2 Twelve "spot the bug" snippets

Each snippet has one main bug. Try to find it before opening the answer.

**Bug 1**
```python
import requests
from fastapi import FastAPI

app = FastAPI()

@app.get("/link-preview")
async def preview(url: str) -> dict:
    r = requests.get(url, timeout=5)
    return {"status": r.status_code}
```
<details><summary>Answer</summary>

`requests` is blocking and runs on the event loop inside `async def`, which freezes every request in the worker. Use a shared `httpx.AsyncClient` with `await`, or make the endpoint `def`.
</details>

**Bug 2**
```python
from fastapi import FastAPI

app = FastAPI()

def add_tag(tag: str, tags: list[str] = []) -> list[str]:
    tags.append(tag)
    return tags

@app.post("/messages/{mid}/tags")
async def tag_message(mid: int, tag: str) -> list[str]:
    return add_tag(tag)
```
<details><summary>Answer</summary>

Mutable default argument: the `[]` is created once when the function is defined and shared by every call, so tags from different requests (and users) pile up. Use `tags: list[str] | None = None` and `tags = tags or []`. (FastAPI's own `Query()` defaults are safe; plain Python functions aren't.)
</details>

**Bug 3**
```python
from fastapi import FastAPI
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

@app.get("/users")
async def list_users(db: AsyncSession) -> list[str]:
    result = db.execute(select(User.email))
    return list(result.scalars())
```
<details><summary>Answer</summary>

Two bugs. Missing `await` (`db.execute` returns a coroutine, so `.scalars()` fails). And `db: AsyncSession` has no `Depends(get_db)`, so FastAPI can't inject it (it errors at startup because `AsyncSession` isn't a valid field type). Fix: `db: Annotated[AsyncSession, Depends(get_db)]` and `result = await db.execute(...)`.
</details>

**Bug 4**
```python
from fastapi import FastAPI
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

app = FastAPI()

async def get_db():
    engine = create_async_engine("postgresql+asyncpg://app@db/messaging")
    session = async_sessionmaker(engine)()
    return session
```
<details><summary>Answer</summary>

A new engine (connection pool) per request, and the session is never closed: leaked connections, then "too many connections". Create the engine once per process and use a `yield` dependency: `async with SessionLocal() as s: yield s`.
</details>

**Bug 5**
```python
from fastapi import FastAPI
from pydantic import BaseModel

class User(BaseModel):
    id: int
    email: str
    password_hash: str

app = FastAPI()

@app.get("/users/{uid}", response_model=User)
async def get_user(uid: int) -> User:
    return load_user(uid)
```
<details><summary>Answer</summary>

The response model includes `password_hash`, so it's sent to every client. Use a separate `UserOut` without internal fields as the response model.
</details>

**Bug 6**
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def get_settings():
    return Settings()           # pydantic-settings

@app.get("/config")
async def config(settings: Annotated[Settings, Depends(get_settings())]) -> dict:
    return {"env": settings.environment}
```
<details><summary>Answer</summary>

`Depends(get_settings())` **calls** the function at import time and passes a `Settings` *instance* as the dependency, so FastAPI tries to call that instance (or uses its fields as params). Pass the function: `Depends(get_settings)`. Also add `@lru_cache` so settings aren't re-read on every request.
</details>

**Bug 7**
```python
from collections.abc import AsyncIterator

async def get_db() -> AsyncIterator[AsyncSession]:
    session = SessionLocal()
    try:
        yield session
        await session.commit()
    except Exception:
        await session.rollback()
```
<details><summary>Answer</summary>

The exception is swallowed (no `raise`) and the session is never closed (no `finally: await session.close()`). The client gets a 500 with no traceback in the logs, and connections leak. Re-raise after rollback and close in `finally` (or use `async with SessionLocal() as session`).
</details>

**Bug 8**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
async def read_user(user_id: int) -> dict:
    return {"id": user_id}

@app.get("/users/me")
async def read_me() -> dict:
    return {"id": "current"}
```
<details><summary>Answer</summary>

Route order: `/users/me` matches `/users/{user_id}` first, and `"me"` fails int validation → 422. Declare `/users/me` first.
</details>

**Bug 9**
```python
from fastapi import BackgroundTasks, Depends, FastAPI

app = FastAPI()

@app.post("/messages")
async def send(body: str, bg: BackgroundTasks, db: AsyncSession = Depends(get_db)) -> dict:
    msg = Message(body=body)
    db.add(msg)
    await db.commit()
    bg.add_task(index_message_for_search, db, msg)
    return {"id": msg.id}
```
<details><summary>Answer</summary>

The request's session and ORM object are passed into a background task. Whether the session is still open depends on the FastAPI version and dependency scope, and it carries the request's transaction state. Pass `msg.id` and open a fresh session inside the task (or use a task queue).
</details>

**Bug 10**
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True,
                   allow_methods=["*"], allow_headers=["*"])
```
<details><summary>Answer</summary>

A wildcard origin with credentials: Starlette echoes the caller's origin, so **any** website can make authenticated requests in a logged-in user's browser. List explicit origins from settings.
</details>

**Bug 11**
```python
from fastapi import FastAPI
from pydantic import BaseModel

class MessageUpdate(BaseModel):
    body: str | None = None
    pinned: bool | None = None

app = FastAPI()

@app.patch("/messages/{mid}")
async def update(mid: int, data: MessageUpdate) -> dict:
    msg = await load(mid)
    for k, v in data.model_dump().items():
        setattr(msg, k, v)
    return await save(msg)
```
<details><summary>Answer</summary>

`model_dump()` includes fields the client didn't send (as `None`), so sending `{"pinned": true}` wipes `body`. Use `model_dump(exclude_unset=True)`.
</details>

**Bug 12**
```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI(lifespan=lifespan)        # lifespan yields {"http": httpx.AsyncClient()}

def test_preview() -> None:
    client = TestClient(app)
    r = client.get("/link-preview", params={"url": "https://example.com"})
    assert r.status_code == 200
```
<details><summary>Answer</summary>

`TestClient` only runs the lifespan when used as a context manager. Without `with TestClient(app) as client:`, `request.state.http` doesn't exist and the endpoint fails. (It also calls the real network; override the client dependency with a `MockTransport`.)
</details>

---

<a id="s14-3"></a>
### 14.3 Comparison tables

**FastAPI vs Flask vs Django REST Framework**

| | FastAPI | Flask | Django REST Framework |
|---|---|---|---|
| Interface | ASGI (async first) | WSGI (async views possible, still WSGI) | WSGI (Django ASGI support is partial for DRF) |
| Validation | Type hints + Pydantic, automatic | Extensions (marshmallow, pydantic) | Serializers |
| Docs | Automatic OpenAPI + Swagger/ReDoc | Extensions | Extensions (drf-spectacular) |
| Dependency injection | Built in (`Depends`) | None (globals, `g`) | None (class-based views) |
| ORM / admin / auth | Bring your own (SQLAlchemy, etc.) | Bring your own | Built in (Django ORM, admin, auth) |
| WebSockets | Built in | Extensions | Django Channels |
| Performance (I/O-bound) | High | Medium | Medium |
| Best for | APIs, microservices, async I/O, ML serving | Small apps, flexible stacks | Large data-heavy apps that want Django's batteries |

**`def` vs `async def`**

| | `def` | `async def` |
|---|---|---|
| Runs on | Thread pool (40 threads by default) | Event loop |
| Blocking calls | ✅ Safe | ❌ Freeze the worker |
| Must use | Sync libraries | Async libraries with `await` |
| Overhead | Thread hand-off per call | Lowest |
| Concurrency limit | Thread pool size | Effectively unlimited for I/O waits |
| Also applies to | Dependencies, background tasks | Dependencies, background tasks |

**`Depends` vs `Security`**

| | `Depends` | `Security` |
|---|---|---|
| Runs a dependency | ✅ | ✅ |
| `scopes=` argument | ❌ | ✅ |
| Fills `SecurityScopes` | Passes along callers' scopes | Adds its own scopes |
| OpenAPI security requirement | Only through security schemes | Scheme + scopes |
| Cache key | callable | callable + scopes |
| Use for | Everything | OAuth2 scope checks |

**`BackgroundTasks` vs a task queue**

| | `BackgroundTasks` | Celery / ARQ / Dramatiq / Taskiq |
|---|---|---|
| Infrastructure | None | Broker + workers |
| Where it runs | API worker, after the response | Separate workers |
| Survives crashes / deploys | ❌ | ✅ |
| Retries, scheduling, results | ❌ | ✅ |
| Heavy CPU work | ❌ | ✅ |
| Typical use | Audit log, cache invalidation, quick notifications | Emails in bulk, media processing, reports, webhooks out |

**Pydantic v1 vs v2**

| v1 | v2 |
|---|---|
| `class Config: orm_mode = True` | `model_config = ConfigDict(from_attributes=True)` |
| `.dict()` / `.json()` | `.model_dump()` / `.model_dump_json()` |
| `parse_obj` / `parse_raw` / `from_orm` | `model_validate` / `model_validate_json` |
| `@validator` / `@root_validator` | `@field_validator` / `@model_validator` |
| `__root__` | `RootModel[T]` |
| `parse_obj_as(T, x)` | `TypeAdapter(T).validate_python(x)` |
| `from pydantic import BaseSettings` | `from pydantic_settings import BaseSettings` |
| `Optional[X]` means default `None` | `Optional[X]` is required unless a default is given |
| `regex=` | `pattern=` |
| Pure Python | Rust core (`pydantic-core`), much faster |

---

<a id="s14-4"></a>
### 14.4 One-page cheat sheet

**Imports**
```python
from typing import Annotated
from fastapi import (FastAPI, APIRouter, Depends, Security, Query, Path, Body, Form, File,
                     UploadFile, Header, Cookie, Request, Response, BackgroundTasks,
                     HTTPException, WebSocket, WebSocketDisconnect, WebSocketException, status)
from fastapi.responses import (JSONResponse, HTMLResponse, PlainTextResponse, RedirectResponse,
                               FileResponse, StreamingResponse, EventSourceResponse)
from fastapi.security import (OAuth2PasswordBearer, OAuth2PasswordRequestForm, HTTPBearer,
                              HTTPBasic, APIKeyHeader, SecurityScopes)
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import RequestValidationError
from fastapi.concurrency import run_in_threadpool
from fastapi.testclient import TestClient
from pydantic import BaseModel, ConfigDict, Field, field_validator, model_validator, computed_field
from pydantic_settings import BaseSettings, SettingsConfigDict
```

**Decorators**

| Decorator | Purpose |
|---|---|
| `@app.get/post/put/patch/delete(path, status_code=, response_model=, tags=, dependencies=, responses=, include_in_schema=, max_body_size=)` | Path operation |
| `@router.get(...)` + `app.include_router(router, prefix=)` | Grouped routes |
| `@app.websocket(path)` | WebSocket endpoint |
| `@app.exception_handler(Exc)` | Error → response |
| `@app.middleware("http")` | Simple middleware |
| `@field_validator("f")` + `@classmethod` / `@model_validator(mode="after")` | Pydantic validation |
| `@computed_field` + `@property` | Derived output field |
| `@asynccontextmanager` (for `lifespan=`) | Startup/shutdown |
| `@lru_cache` (for `get_settings`) | Settings once per process |

**Parameter functions**

| Function | Source | Common args |
|---|---|---|
| `Path()` | URL path | `gt, ge, lt, le, pattern` |
| `Query()` | Query string | `min_length, max_length, pattern, alias, deprecated, ge, le` |
| `Body()` | JSON body | `embed=True, openapi_examples=` |
| `Form()` / `File()` | Form / multipart | `min_length`, `max_length` |
| `Header()` | Headers (`_` → `-`) | `alias, convert_underscores` |
| `Cookie()` | Cookies | `alias` |
| `Depends(fn, use_cache=, scope=, max_concurrency=)` | Dependency | `scope="function" \| "request" \| "lifespan"` |
| `Security(fn, scopes=[...])` | Dependency + scopes | |

**Response classes**: `JSONResponse` (default) · `HTMLResponse` · `PlainTextResponse` · `RedirectResponse` (307 default; 303 after POST) · `FileResponse` · `StreamingResponse` · `EventSourceResponse` (SSE) · `Response` · *(`ORJSONResponse` deprecated)*.

**DI patterns**
```python
DbSession   = Annotated[AsyncSession, Depends(get_db)]                 # yield: session per request
SettingsDep = Annotated[Settings, Depends(get_settings)]               # @lru_cache
CurrentUser = Annotated[User, Depends(get_current_user)]               # token → user or 401
AdminUser   = Annotated[User, Depends(require_role("admin"))]          # factory → 403
Pagination  = Annotated[PageParams, Depends()]                         # class/dataclass params
Http        = Annotated[httpx.AsyncClient, Depends(get_http, scope="lifespan")]  # shared client
MemberConv  = Annotated[Conversation, Depends(get_member_conversation)]  # load + authorise
```

**Status codes to know**: 200 OK · 201 Created · 202 Accepted · 204 No Content · 301/307/308 redirects · 303 See Other · 400 Bad Request · 401 Unauthorized · 403 Forbidden · 404 Not Found · 405 Method Not Allowed · 409 Conflict · 413 Content Too Large · 415 Unsupported Media Type · 422 Unprocessable Content · 429 Too Many Requests · 500 · 502 Bad Gateway · 503 Service Unavailable · 504 Gateway Timeout.

**Commands**: `fastapi dev app/main.py` · `fastapi run app/main.py --workers 4` · `uvicorn app.main:app --proxy-headers` · `alembic revision --autogenerate -m "..."` · `alembic upgrade head` · `pytest -q`.

---

<a id="appendix-a"></a>
## Appendix A — Glossary

| Term | Meaning |
|---|---|
| **Alembic** | SQLAlchemy's database migration tool. |
| **APIRoute** | FastAPI's route class; subclass it to wrap every handler of a router. |
| **APIRouter** | A group of path operations with a shared prefix, tags and dependencies. |
| **ASGI** | Async Server Gateway Interface: `async def app(scope, receive, send)`. |
| **ASGITransport** | httpx transport that calls an ASGI app in process (async tests). |
| **Background task** | A function run after the response is sent, in the same process. |
| **Cursor (keyset) pagination** | Paging with "items before ID X" instead of an offset. |
| **Dependant** | FastAPI's internal tree describing a function's parameters and dependencies. |
| **Dependency** | A callable FastAPI resolves and injects for each request (`Depends`). |
| **Dependency override** | Replacing a dependency via `app.dependency_overrides` (tests). |
| **Discriminated union** | A union of models chosen by a `Literal` tag field. |
| **Domain error** | An exception describing a business rule failure, mapped to HTTP by a handler. |
| **Event loop** | The asyncio scheduler that runs coroutines on one thread. |
| **EventSourceResponse** | FastAPI's response class for Server-Sent Events. |
| **Exception handler** | A function that turns an exception type into a response. |
| **`from_attributes`** | Pydantic option to read data from object attributes (ORM objects). |
| **JWT** | JSON Web Token: a signed, base64-encoded set of claims. |
| **Lifespan** | Startup/shutdown code for the app, as an async context manager. |
| **Lifespan state** | Dict yielded from lifespan, available as `request.state.<key>`. |
| **Mangum** | Adapter that runs ASGI apps on AWS Lambda. |
| **Middleware** | Code wrapping every request/response at the ASGI level. |
| **MissingGreenlet** | SQLAlchemy async error raised by implicit (lazy) I/O. |
| **Mount** | Delegating a path prefix to another ASGI app. |
| **OpenAPI** | A machine-readable description of an HTTP API (FastAPI produces 3.1). |
| **Path operation** | A path + HTTP method + the function that handles it. |
| **Preflight** | The browser's CORS `OPTIONS` check before a non-simple request. |
| **pydantic-core** | Pydantic v2's validation and serialisation engine, written in Rust. |
| **pydantic-settings** | Package with `BaseSettings` for typed configuration from env vars. |
| **Response model** | The schema used to validate, filter and document output. |
| **`root_path`** | Path prefix added by a proxy; tells FastAPI where it's mounted. |
| **Savepoint** | A nested transaction (`begin_nested`) that can roll back alone. |
| **Scope (ASGI)** | The dict describing a connection (type, path, headers, state…). |
| **Scope (dependency)** | When a yield dependency starts and ends: `function`, `request`, `lifespan`. |
| **Security scheme** | A `fastapi.security` class that extracts credentials and documents auth. |
| **SecurityScopes** | Object holding the OAuth2 scopes required along a dependency path. |
| **SSE** | Server-Sent Events: one-way server → client stream over HTTP. |
| **Starlette** | The ASGI toolkit FastAPI is built on. |
| **Swagger UI** | Interactive docs page at `/docs`. |
| **TestClient** | Starlette/httpx client that calls the app in process for sync tests. |
| **Thread pool** | AnyIO worker threads that run `def` endpoints and dependencies. |
| **TypeAdapter** | Pydantic v2 tool to validate or serialise any type, not just models. |
| **Uvicorn** | The ASGI server that runs FastAPI apps. |
| **WebSocket** | A long-lived, two-way connection over a single TCP socket. |
| **`yield` dependency** | A dependency with setup before `yield` and teardown after it. |

---

<a id="appendix-b"></a>
## Appendix B — Alphabetical index of Python one-liners

| Python feature | First explained in |
|---|---|
| `%` log formatting | 9.4 |
| `%r` | 10.1 |
| `*(generator)` unpacking in a call | 10.2 |
| `*args` (`*roles`) | 5.5 |
| `**dict` unpacking | 1.4 |
| `**kwargs` (`**extra`) | 6.5 |
| `+=` | 5.3 |
| `_` (unused variable) | 5.2 |
| `__call__` | 5.5 |
| `__init__` | 3.5 |
| `__tablename__` / dunder names | 7.1 |
| `{{` `}}` in f-strings | 10.3 |
| `abs()` | 8.6 |
| `Annotated` | 2.2 |
| `any()` | 3.2 |
| `Any` | 5.9 |
| `anyio` | 10.5 |
| `assert` | 1.1 |
| `async def` | 1.1 |
| `async for` | 10.5 |
| async generator | 4.3 |
| `async with` | 7.1 |
| `@asynccontextmanager` | 7.1 |
| `asyncio` | 1.2 |
| `asyncio.gather` | 10.6 |
| `asyncio.Semaphore` | 10.6 |
| `asyncio.sleep` | 1.2 |
| `asyncio.TaskGroup` | 10.6 |
| `asyncio.timeout` | 10.6 |
| `AsyncIterator[T]` | 4.3 |
| `Awaitable[T]` | 11.5 |
| `await` | 1.1 |
| bare `raise` | 5.4 |
| `bool()` | 3.7 |
| bytes literal `b"..."` | 8.6 |
| `bytes.decode()` | 9.4 |
| `bytes.startswith()` | 10.5 |
| `Callable[..., R]` | 5.9 |
| class inheritance | 1.4 |
| `class X(Exception)` | 2.8 |
| `class X(str, Enum)` | 2.2 |
| `@classmethod` | 3.2 |
| `ClassVar` | 6.5 |
| closure | 5.5 |
| conditional expression (`a if c else b`) | 3.3 |
| `conftest.py` | 11.5 |
| `contextvars.ContextVar` | 9.4 |
| `Coroutine[Any, Any, R]` | 5.9 |
| `@dataclass` | 5.5 |
| `datetime` | 3.1 |
| `Decimal` | 3.4 |
| decorator (`@`) | 1.1 |
| `defaultdict` | 10.2 |
| dict merge (`a \| b`) | 11.5 |
| `dict.get()` | 5.2 |
| `dict.items()` | 4.4 |
| `dict.pop()` | 2.1 |
| `dict.setdefault()` | 9.3 |
| `dict.values()` | 6.5 |
| `dict[str, str]` | 3.3 |
| docstring | 1.4 |
| `Enum` | 2.2 |
| `except (A, B)` | 8.3 |
| `except E as exc` | 3.1 |
| `except*` | 10.6 |
| `Exception` | 5.4 |
| f-string | 1.2 |
| `finally` | 5.4 |
| `for` loop | 4.3 |
| format spec (`:.2f`) | 3.4 |
| `Generic[T]` | 3.6 |
| `hash()` | 4.4 |
| `hashlib` | 8.6 |
| `hmac` | 8.6 |
| `httpx` | 9.1 |
| `if __name__ == "__main__":` | 12.4 |
| `int()` | 8.3 |
| `is` | 2.2 |
| `isinstance()` | 3.2 |
| `itertools.count` | 11.5 |
| `Iterator[T]` | 7.5 |
| `json` | 12.1 |
| `jwt` (PyJWT) | 8.2 |
| `KeyError` | 8.3 |
| `lambda` | 3.1 |
| `len()` | 2.4 |
| list comprehension / generator expression | 3.2 |
| `list()` | 7.5 |
| `list[str]` | 2.3 |
| `Literal` | 2.3 |
| `logging` | 6.5 |
| `logging.Filter` | 9.4 |
| `@lru_cache` | 3.7 |
| `map()` | 13 |
| `max(..., default=)` | 2.1 |
| method overriding | 5.8 |
| nested `async with` | 7.4 |
| nested function | 9.3 |
| `next()` | 8.2 |
| `nonlocal` | 9.4 |
| number underscores (`1_000_000`) | 2.4 |
| `os.environ` | 13 |
| `OSError` | 10.6 |
| `pass` | 2.8 |
| `Path.unlink(missing_ok=True)` | 13 |
| `Path.write_text()` | 12.2 |
| `pathlib.Path` | 10.5 |
| `print()` | 1.3 |
| `@property` | 3.4 |
| pytest | 11.1 |
| `@pytest.fixture` | 11.2 |
| `@pytest.mark.parametrize` | 11.4 |
| `raise` | 2.1 |
| `range()` | 3.6 |
| `re` | 13 |
| `round()` | 9.2 |
| `RuntimeError` | 5.8 |
| `secrets.compare_digest` | 8.1 |
| `Self` | 3.2 |
| set literal | 3.2 |
| `set.discard()` | 10.2 |
| `set[str]` | 4.5 |
| `setattr()` | 7.3 |
| slicing (`s[:20]`) | 3.4 |
| `sorted()` | 5.5 |
| `str()` | 4.5 |
| `str.encode()` | 8.6 |
| `str.format()` | 9.1 |
| `str.join()` | 6.3 |
| `str.partition()` | 5.2 |
| `str.replace()` | 2.4 |
| `str.startswith()` | 11.2 |
| `str.strip()` | 3.8 |
| string repetition (`"x" * 100`) | 9.5 |
| `super().__init__()` | 6.2 |
| `time.perf_counter()` | 1.3 |
| `time.sleep()` | 1.2 |
| `time.time()` | 8.6 |
| `timedelta` | 8.2 |
| `try` / `except` | 2.8 |
| tuple unpacking | 3.5 |
| `tuple[A, B]` | 13 |
| type alias | 2.6 |
| type hints | 1.1 |
| `type(x).__name__` | 3.1 |
| `TypedDict` | 9.1 |
| `TypeVar` | 3.6 |
| `UUID` / `uuid4()` | 3.1 |
| `uuid4().hex` | 5.3 |
| `ValueError` | 3.2 |
| walrus operator (`:=`) | 10.5 |
| `while True` | 10.2 |
| `with` | 7.5 |
| `x or default` | 6.3 |
| `X \| None` | 2.3 |
| `yield` | 1.3 |
| `zip()` | 10.2 |

---

<a id="appendix-c"></a>
## Appendix C — Useful FastAPI-ecosystem libraries

| Library | Purpose |
|---|---|
| `uvicorn[standard]` | ASGI server with uvloop and httptools. |
| `fastapi-cli` | The `fastapi dev` / `fastapi run` commands (included in `fastapi[standard]`). |
| `pydantic-settings` | Typed settings from env vars and `.env` files. |
| `sqlalchemy[asyncio]` | ORM and SQL toolkit with async support. |
| `asyncpg` / `aiosqlite` / `psycopg[binary]` | Async database drivers for Postgres / SQLite / Postgres (v3). |
| `sqlmodel` | One class as both SQLAlchemy table and Pydantic model. |
| `alembic` | Database migrations. |
| `httpx` | Sync/async HTTP client; also powers `TestClient`. |
| `pyjwt` | Encode and decode JWTs. |
| `pwdlib[argon2]` | Password hashing with Argon2 (used in the FastAPI tutorial). |
| `python-multipart` | Form and file parsing (needed for `Form`/`File`). |
| `email-validator` | Needed for Pydantic's `EmailStr`. |
| `slowapi` | Rate limiting with decorators. |
| `fastapi-pagination` | Ready-made pagination helpers and `Page` types. |
| `fastapi-users` | Complete user registration/auth system. |
| `authlib` | OAuth2/OpenID Connect clients and providers (social login). |
| `asgi-lifespan` | Run an app's lifespan in async tests. |
| `pytest-asyncio` / `anyio` | Async test support. |
| `polyfactory` | Build test data from Pydantic models. |
| `respx` | Mock `httpx` requests in tests. |
| `arq` / `taskiq` / `celery` / `dramatiq` | Background task queues. |
| `redis` (`redis.asyncio`) | Async Redis client for caches, rate limits, pub/sub. |
| `strawberry-graphql` | GraphQL with a FastAPI router integration. |
| `mangum` | Run FastAPI on AWS Lambda. |
| `a2wsgi` | Mount WSGI apps (Flask/Django) inside an ASGI app. |
| `prometheus-fastapi-instrumentator` | Prometheus metrics endpoint. |
| `opentelemetry-instrumentation-fastapi` | Tracing (recent FastAPI also has built-in telemetry options). |
| `sentry-sdk` | Error reporting with FastAPI integration. |
| `structlog` | Structured (JSON) logging. |
| `@hey-api/openapi-ts`, `openapi-python-client` | Generate clients from the OpenAPI schema. |

---

<a id="appendix-d"></a>
## Appendix D — Official documentation

**FastAPI**
- Home and tutorial: https://fastapi.tiangolo.com/
- Tutorial – User Guide: https://fastapi.tiangolo.com/tutorial/
- Advanced User Guide: https://fastapi.tiangolo.com/advanced/
- Dependencies: https://fastapi.tiangolo.com/tutorial/dependencies/
- Dependencies with yield (scopes): https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/
- Security: https://fastapi.tiangolo.com/tutorial/security/
- Lifespan events: https://fastapi.tiangolo.com/advanced/events/
- Testing: https://fastapi.tiangolo.com/tutorial/testing/
- Deployment: https://fastapi.tiangolo.com/deployment/
- Release notes (check new features and deprecations here): https://fastapi.tiangolo.com/release-notes/

**Starlette**
- Docs: https://www.starlette.io/
- Middleware: https://www.starlette.io/middleware/
- Requests / Responses: https://www.starlette.io/requests/ · https://www.starlette.io/responses/
- WebSockets: https://www.starlette.io/websockets/
- Lifespan: https://www.starlette.io/lifespan/

**Pydantic**
- Docs: https://docs.pydantic.dev/latest/
- Models: https://docs.pydantic.dev/latest/concepts/models/
- Validators: https://docs.pydantic.dev/latest/concepts/validators/
- Serialization: https://docs.pydantic.dev/latest/concepts/serialization/
- Migration guide (v1 → v2): https://docs.pydantic.dev/latest/migration/
- Settings: https://docs.pydantic.dev/latest/concepts/pydantic_settings/

**Related**
- Uvicorn: https://www.uvicorn.org/
- SQLAlchemy 2.0 asyncio: https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- Alembic: https://alembic.sqlalchemy.org/
- HTTPX: https://www.python-httpx.org/
- ASGI specification: https://asgi.readthedocs.io/

---

*End of the FastAPI Mastery Playbook. Build the capstone, break it on purpose, fix it, and you'll be ready for any FastAPI interview.*
