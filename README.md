# 📘 Pre ASP.NET Core — Study Notes

> Personal study reference covering the foundations every ASP.NET Core developer needs: the Web & HTTP, Kestrel, environments, configuration, MVC vs Web API, the middleware pipeline, static files, routing, controllers, model binding, validation, and action results.
<br>
**📗 Session 01** — Web/HTTP foundations, Kestrel, environments, configuration, MVC vs Web API<br>
**📘 Session 02** — Middleware pipeline, static files, routing<br>
**📙 Session 03** — Controllers & actions, model binding, validation, action results

<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" />
  <img src="https://img.shields.io/badge/HTTP-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

---

## 📑 Table of Contents

**📗 Session 01 — Infrastructure Foundations**
1. [🌐 Foundations — Web, HTTP & ASP.NET Core](#-foundations--web-http--aspnet-core)
2. [📡 Section 01 — HTTP Fundamentals](#-section-01--http-fundamentals)
3. [🛡️ Section 02 — Kestrel & Reverse Proxy](#️-section-02--kestrel--reverse-proxy)
4. [⚙️ Section 03 — Dev Settings & Environments](#️-section-03--dev-settings--environments)
5. [⛓️ Section 04 — Configuration](#️-section-04--configuration)
6. [🛤️ Section 05 — MVC vs Web API](#️-section-05--mvc-vs-web-api)
7. [🎯 The Big Picture](#-the-big-picture)
8. [🧠 Quick Recall Cheat Sheet](#-quick-recall-cheat-sheet)

**📘 Session 02 — Pipeline, Static Files & Routing**<br>
9. [🔧 Section 06 — Middleware](#-section-06--middleware)<br>
10. [📁 Section 07 — Static Files](#-section-07--static-files)<br>
11. [🗺️ Section 08 — Routing](#️-section-08--routing)<br>
12. [🧠 Session 02 Cheat Sheet](#-session-02-cheat-sheet)<br>

**📙 Session 03 — Controllers, Binding, Validation & Results**<br>
13. [🎮 Section 09 — Controllers & Action Methods](#-section-09--controllers--action-methods)<br>
14. [🔄 Section 10 — Model Binding](#-section-10--model-binding)<br>
15. [✅ Section 11 — Validation & ModelState](#-section-11--validation--modelstate)<br>
16. [📤 Section 12 — Action Results](#-section-12--action-results)<br>
17. [🧠 Session 03 Cheat Sheet](#-session-03-cheat-sheet)

---

## 🌐 Foundations — Web, HTTP & ASP.NET Core

<details>
<summary><b>🌍 What is the Web? (click to expand)</b></summary>

The **World Wide Web (WWW)** is a system of interconnected documents/resources linked by URLs and accessed via a browser. Typing `google.com` → browser sends a request across the internet → receives an HTML page back. That exchange **is** the web.

### Internet vs Web — Not the Same Thing

| | Internet 🌍 | Web (WWW) 🌐 | Email 📧 |
|---|---|---|---|
| **What it is** | Global physical network of computers/cables/routers | A *service* running on the internet | Another separate service on the internet |
| **Analogy** | 🛣️ The roads & highways | 🚗 The cars on the roads | ✉️ Postal service, same roads |

> 💡 The Web is just one conversation — **browser ↔ server**.

</details>

<details>
<summary><b>⚙️ How the Web Works (click to expand)</b></summary>

### ① The Three Core Technologies

| Tech | Full Name | Role | Analogy |
|---|---|---|---|
| 📄 **HTML** | HyperText Markup Language | Structure & content | The skeleton |
| 🎨 **CSS** | Cascading Style Sheets | Appearance & layout | The skin & clothes |
| ⚡ **JavaScript** | — | Interactivity & logic | The muscles |

### ② How a Page Reaches Your Browser

```mermaid
sequenceDiagram
    participant B as 👤 Browser
    participant D as 📒 DNS
    participant S as ⚙️ Server
    B->>D: 1. Resolve www.mygym.com
    D-->>B: 2. Return server IP
    B->>S: 3. HTTP Request
    S-->>B: 4. HTML/CSS/JS Response
    B->>B: 5. Render page 🖼️
```

> 💡 **Where ASP.NET Core fits:** steps 3–4 are pure HTTP. ASP.NET Core's job is step 4 — receive the request, run your code, produce HTML/JSON for the browser.

</details>

<details>
<summary><b>🔐 HTTP — Static, Dynamic & Secure (click to expand)</b></summary>

| Type | Description | Flow | Examples |
|---|---|---|---|
| 📄 **Static** | Pre-built HTML served as-is, no DB/logic, same content for everyone | `Request → File → Send` | Landing pages, docs, portfolios |
| ⚡ **Dynamic** | HTML generated per request, reads DB, personalized | `Code → DB → HTML → Send` | Social, e-commerce, banking — **ASP.NET Core lives here** |
| 🔒 **Secure (HTTPS)** | HTTP + TLS encryption, verifies server identity | `HTTP + TLS = 🔒 HTTPS` | Required for **all** production sites |

> ⚠️ Without HTTPS, anyone on the network can read passwords in plain text.

</details>

<details>
<summary><b>🔷 What is ASP.NET Core? (click to expand)</b></summary>

A **free, open-source, cross-platform** web framework by Microsoft for building web apps, APIs, and real-time services in C#.

### Evolution Timeline

```mermaid
timeline
    title From Classic ASP to ASP.NET Core
    1996 : Classic ASP — VBScript in HTML
    2002 : WebForms — C# event-driven, Windows-only
    2009 : ASP.NET MVC — MVC pattern, testable
    2016 : Core 1.0 ⭐ REWRITE — Cross-platform, open source
    2025 : Core 10 (LTS) 📍 YOU ARE HERE — OpenAPI 3.1, validation, passkeys
```

### Key Features

| Feature | Detail |
|---|---|
| 🌍 Cross-Platform | Windows / Linux / macOS |
| ⚡ High Performance | Among the fastest web frameworks globally |
| 🔌 Built-in DI | No third-party container needed |
| 🔧 Middleware Pipeline | Composable request flow |
| 🏗️ Unified Framework | MVC + API + Razor + Blazor |
| 📦 NuGet Ecosystem | Thousands of libraries |
| 🔒 Built-in Security | Identity, HTTPS, anti-forgery |
| ☁️ Cloud-Ready | Azure, AWS, Docker |

</details>

---

## 📡 Section 01 — HTTP Fundamentals

> The protocol every web app speaks. Stateless request-response — the server has no memory of previous requests unless you explicitly pass state (cookies, tokens, sessions).

### 🧩 Anatomy of Every HTTP Message

```mermaid
graph LR
    subgraph REQUEST["📨 REQUEST (client → server)"]
        A1["Request Line<br/>METHOD url HTTP/1.1"] --> A2["Headers<br/>key-value metadata"] --> A3["Body (optional)"]
    end
    subgraph RESPONSE["📩 RESPONSE (server → client)"]
        B1["Status Line<br/>HTTP/1.1 code text"] --> B2["Headers<br/>key-value metadata"] --> B3["Body (optional)"]
    end
    REQUEST --> RESPONSE
```

### 📨 Raw HTTP Request

```http
POST /api/products HTTP/1.1
Host:          api.mystore.com
Content-Type:  application/json
Accept:        application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Length: 48

{
  "name": "Laptop",
  "price": 1299.99
}
```

### 📩 Raw HTTP Response

```http
HTTP/1.1 201 Created
Content-Type:  application/json; charset=utf-8
Location:      https://api.mystore.com/api/products/42
Date:          Sat, 18 Apr 2026 10:30:00 GMT
Content-Length: 60
Cache-Control: no-cache

{
  "id": 42,
  "name": "Laptop",
  "price": 1299.99
}
```

```csharp
// Producing a 201 response in ASP.NET Core
[HttpPost]
public ActionResult<Product> Create(Product product)
{
    // 201 Created + Location header + JSON body — all from one line
    return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}
```

> ⚠️ **Watch Out:** A `204 No Content` response must have no body. Use `NoContent()` in ASP.NET Core, never `Ok(null)`.

### 🔤 HTTP Methods — The Restaurant Analogy

| Method | Action | Attribute | "Waiter" analogy | Safe? | Idempotent? | Body? |
|---|---|---|---|:---:|:---:|:---:|
| 📖 **GET** | Read a resource | `[HttpGet]` | "Can I see the menu?" | ✅ | ✅ | ❌ |
| 📝 **POST** | Create a resource | `[HttpPost]` | "I'd like to order a burger." | ❌ | ❌ | ✅ |
| 🔄 **PUT** | Replace entire resource | `[HttpPut]` | "Cancel that, give me a pizza instead." | ❌ | ✅ | ✅ |
| 🗑️ **DELETE** | Remove a resource | `[HttpDelete]` | "Forget it — cancel my order." | ❌ | ✅ | ❌ |

> 💡 **Key distinction:** GET never changes server state — that's why browsers safely retry GETs but warn before resubmitting POSTs.

### 🚦 HTTP Status Codes — 5 Classes at a Glance

```mermaid
graph TD
    A["Status Code"] --> B["1xx INFO<br/>'Hold on...'"]
    A --> C["2xx SUCCESS ✅<br/>200 · 201 · 204"]
    A --> D["3xx REDIRECT 🔀<br/>301 · 302 · 304"]
    A --> E["4xx CLIENT ERROR ⚠️<br/>Your fault"]
    A --> F["5xx SERVER ERROR 💥<br/>Our fault"]
```

| Code | Name | When to Use | ASP.NET Core Helper |
|---|---|---|---|
| 200 | OK | Successful GET / PUT | `Ok(data)` |
| 201 | Created | Resource created (POST) | `CreatedAtAction(...)` |
| 204 | No Content | Success, no body (DELETE/PUT) | `NoContent()` |
| 400 | Bad Request | Invalid input / validation failed | `BadRequest(ModelState)` |
| 401 | Unauthorized | Not authenticated | `Unauthorized()` |
| 403 | Forbidden | Authenticated but not allowed | `Forbid()` |
| 404 | Not Found | Resource doesn't exist | `NotFound()` |
| 409 | Conflict | Duplicate resource / state conflict | `Conflict()` |
| 500 | Internal Server Error | Unhandled exception | `StatusCode(500)` |

> 🎯 **Memory trick:** 4xx = "For you" (your fault). 5xx = "Server" (our fault).
> ⚠️ **401 vs 403:** 401 = "I don't know who you are." 403 = "I know who you are — you can't do this."

### 🏷️ HTTP Headers

**Request headers** (client → server): `Content-Type`, `Accept`, `Authorization`, `Accept-Language`, `User-Agent`
**Response headers** (server → client): `Content-Type`, `Location`, `Cache-Control`, `WWW-Authenticate`, `Access-Control-Allow-Origin`

```csharp
// Reading a request header
var userAgent  = Request.Headers["User-Agent"].ToString();
var authHeader = Request.Headers["Authorization"].ToString();

// Adding a custom response header
Response.Headers.Append("X-Request-Id", Guid.NewGuid().ToString());
Response.Headers.Append("X-Api-Version", "2.0");
```

> 💡 Custom headers are conventionally prefixed with `X-` (e.g. `X-Request-Id`) — great for tracing across microservices.

### 🤝 Content Negotiation

```csharp
// Client A wants JSON → Accept: application/json
// Client B wants XML  → Accept: application/xml
// Client C weights it → Accept: application/json;q=1.0, application/xml;q=0.8

builder.Services.AddControllers(options =>
{
    options.RespectBrowserAcceptHeader = true;
    options.ReturnHttpNotAcceptable    = true;   // 406 if format unsupported
})
.AddXmlSerializerFormatters();
```

> ⚠️ Without `ReturnHttpNotAcceptable = true`, an unsupported `Accept` header silently falls back to JSON — a hard-to-debug format bug.

<details>
<summary>🤔 <b>Quick Think — HTTP Fundamentals</b></summary>

**Q1:** A successful DELETE request should return…
<details><summary>Show Answer</summary>✅ <b>204 No Content</b> — nothing left to return. 200 OK is acceptable too if confirming with a body.</details>

**Q2:** Which method is safe (never changes server state)?
<details><summary>Show Answer</summary>✅ <b>GET</b> — only GET (and HEAD/OPTIONS) is safe.</details>

**Q3:** A user gets 500 Internal Server Error — whose fault is it?
<details><summary>Show Answer</summary>✅ <b>The server</b> — 5xx always means the server failed. Check the logs.</details>

</details>

---

## 🛡️ Section 02 — Kestrel & Reverse Proxy

> Kestrel is the built-in, cross-platform, in-process web server that ships with every ASP.NET Core app.

### 🚀 Two Ways to Run Kestrel

```mermaid
graph LR
    subgraph M1["Mode 1 — Edge Server (dev / simple deploys)"]
        I1["🌍 Internet"] --> K1["⚙️ Kestrel"] --> A1["📦 App"]
    end
    subgraph M2["Mode 2 — Behind a Proxy ⭐ Production"]
        I2["🌍 Internet"] --> P2["🛎️ Reverse Proxy"] --> K2["⚙️ Kestrel"] --> A2["📦 App"]
    end
```

> 💡 Kestrel handles HTTP brilliantly but isn't hardened for direct internet exposure — no rate limiting, no large-scale SSL termination, weaker static file serving.

### ⚙️ Kestrel Basics

```csharp
var builder = WebApplication.CreateBuilder(args);
// ↑ Kestrel is already configured here — no extra setup needed

var app = builder.Build();
app.MapGet("/", () => "Hello from Kestrel!");
app.Run();
// Default dev ports (from launchSettings.json):
//   HTTP  → random in 5000-5300
//   HTTPS → random in 7000-7300
```

**Supports:** HTTP/1.1 & HTTP/2 (default), HTTP/3 (opt-in, needs TLS + MsQuic), TLS/HTTPS, Unix Sockets, Named Pipes.

> 📜 History: pre-.NET 5 used the `libuv` C library; managed sockets have been default since 2.1 (2018), `libuv` fully removed in .NET 7.

### 🔧 Configuring Kestrel

```json
{
  "Kestrel": {
    "Endpoints": {
      "Http":  { "Url": "http://0.0.0.0:5000" },
      "Https": {
        "Url": "https://0.0.0.0:5001",
        "Certificate": { "Path": "certs/myapp.pfx", "Password": "s3cr3t" }
      }
    },
    "Limits": {
      "MaxRequestBodySize":      10485760,
      "MaxConcurrentConnections": 100,
      "KeepAliveTimeout":        "00:02:00"
    }
  }
}
```

> ⚠️ Behind a reverse proxy, expose Kestrel only on a loopback port (e.g. `http://localhost:5000`) — never bind `0.0.0.0` without a firewall.

### 🏨 The Hotel Reception Analogy

| Guest 🧳 (Internet client) | → | Reception 🛎️ (Reverse Proxy) | → | Kitchen 🍳 (Kestrel + App) |
|---|---|---|---|---|
| Arrives at the hotel | | Checks ID → **SSL termination** | | Cooks the meals → **business logic** |
| | | Sends to the right floor → **Load balancing** | | Custom orders → **Controllers, EF Core** |
| | | Blocks troublemakers → **Rate limiting / WAF** | | Never sees the public street |
| | | Hands out brochures → **Static files** | | |

### 🔀 What the Reverse Proxy Adds

| Capability | Benefit |
|---|---|
| 🔒 SSL Termination | Handles HTTPS cert renewal — Kestrel sees plain HTTP internally |
| ⚖️ Load Balancing | Distributes traffic across multiple Kestrel instances |
| 🛡️ Security Hardening | Rate limiting, IP filtering, WAF rules at the edge |
| 📁 Static Files | Nginx serves CSS/JS/images faster than Kestrel |
| 🔁 Request Buffering | Absorbs slow clients so Kestrel threads aren't blocked |

<details>
<summary>🤔 <b>Quick Think — Kestrel & Hosting</b></summary>

**Q1:** In development, do you need a reverse proxy?
<details><summary>Show Answer</summary>✅ <b>No</b> — hit Kestrel directly at <code>https://localhost:7001</code>. The proxy is a production concern.</details>

**Q2:** On Linux, why shouldn't you run Kestrel as root just to bind port 80?
<details><summary>Show Answer</summary>✅ <b>Security risk</b> — if the app is compromised, the attacker gets root access to the whole server. Run as a low-privilege user behind Nginx/Apache.</details>

</details>

---

## ⚙️ Section 03 — Dev Settings & Environments

> `launchSettings.json` is dev-only tooling config — read by Visual Studio / `dotnet run`, **never** by your app at runtime, and **never** deployed.

### 📁 File Location

```
MyApp/
├── Properties/
│   └── launchSettings.json    ← lives here, dev only
├── Controllers/
├── appsettings.json           ← runtime config, deployed
├── appsettings.Development.json
└── Program.cs
```

### 👤 Launch Profiles

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": { "applicationUrl": "http://localhost:52345", "sslPort": 44321 }
  },
  "profiles": {
    "http":  { "commandName": "Project" },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "openapi/v1.json",
      "applicationUrl": "https://localhost:7234;http://localhost:5147",
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    },
    "IIS Express": { "commandName": "IISExpress" }
  }
}
```

| Property | Meaning |
|---|---|
| `commandName` | How the app launches — `Project`, `IISExpress`, `Docker` |
| `applicationUrl` | URLs Kestrel listens on (HTTP 5000-5300, HTTPS 7000-7300, semicolon-separated) |
| `launchBrowser` | Auto-open browser on start |
| `launchUrl` | Path appended to URL — `openapi/v1.json` in .NET 9+ (was `swagger`) |
| `environmentVariables` | Injected before process startup |
| `ASPNETCORE_ENVIRONMENT` | ⭐ Most important — drives env-specific config, error pages, OpenAPI |

> 💡 `IIS Express` profile is auto-added by Visual Studio on **Windows only** — never appears on macOS/Linux/VS Code/Rider.

### 🌍 ASPNETCORE_ENVIRONMENT — The Three Built-In Environments

```mermaid
graph LR
    A["ASPNETCORE_ENVIRONMENT"] --> D["🛠️ Development<br/>Full stack traces<br/>OpenAPI exposed<br/>Verbose logging"]
    A --> S["🧪 Staging<br/>Mirrors production<br/>Generic error page<br/>Prod-like logging"]
    A --> P["🌐 Production<br/>⚠️ DEFAULT if unset<br/>Max security<br/>Optimized perf"]
```

```csharp
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.MapOpenApi();                   // .NET 9+: expose /openapi/v1.json
}
else
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

// Check environment anywhere
app.Environment.IsDevelopment();
app.Environment.IsStaging();
app.Environment.IsProduction();
app.Environment.IsEnvironment("QA");   // works for custom environments too
```

> ⚠️ **Critical:** if `ASPNETCORE_ENVIRONMENT` is unset on a server, ASP.NET Core defaults to **Production** — never Development. This is a deliberate safety default.

### 🧪 Branching Service Registration by Environment

```csharp
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddScoped<IEmailService, FakeEmailService>();
    builder.Services.AddScoped<IPaymentService, SandboxPaymentService>();
}
else
{
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();
    builder.Services.AddScoped<IPaymentService, StripePaymentService>();
}
```

<details>
<summary>🤔 <b>Quick Think — Dev Settings & Environments</b></summary>

**Q1:** Is `launchSettings.json` deployed to production?
<details><summary>Show Answer</summary>✅ <b>No, dev-only</b> — read by tooling before the app starts, never by the app itself.</details>

**Q2:** On a server where `ASPNETCORE_ENVIRONMENT` isn't set, what's the default?
<details><summary>Show Answer</summary>✅ <b>Production</b> — a deliberate safety net.</details>

**Q3:** You set `ASPNETCORE_ENVIRONMENT=Staging`. Which file loads on top of `appsettings.json`?
<details><summary>Show Answer</summary>✅ <code>appsettings.Staging.json</code> — env-specific file overrides the base.</details>

</details>

---

## ⛓️ Section 04 — Configuration

> Not a single file — a **layered chain of providers**. Higher layers override lower layers for the same key. `WebApplication.CreateBuilder()` wires the whole chain automatically.

### 🏗️ Provider Stack — Who Wins?

```mermaid
graph BT
    L1["1️⃣ appsettings.json<br/>LOWEST — base config"] --> L2["2️⃣ appsettings.{Environment}.json<br/>Per-env overrides"]
    L2 --> L3["3️⃣ Environment Variables<br/>Production secrets"]
    L3 --> L4["4️⃣ Command-Line Arguments"]
    L4 --> L5["5️⃣ In-Memory (programmatic)<br/>HIGHEST 🏆"]
```

> 💡 **Real example:** `Jwt:Secret` in `appsettings.json` = `"dev-secret"`, but env var `Jwt__Secret=prod-secret` → the **env var wins** at runtime.

### 📄 appsettings.json — The Base Config

```json
{
  "Logging": {
    "LogLevel": { "Default": "Warning", "Microsoft.AspNetCore": "Warning" }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": { "DefaultConnection": "Server=prod-db;Database=MyApp;..." },
  "Jwt": { "Issuer": "https://myapp.com", "Audience": "https://myapp.com", "ExpiryMinutes": 60 },
  "FeatureFlags": { "NewCheckout": false, "DarkMode": true }
}
```

**Key flattening:** `{ "Jwt": { "ExpiryMinutes": 60 } }` → flat key `"Jwt:ExpiryMinutes"`

| ✅ Belongs here | ❌ Never here |
|---|---|
| Non-secret structural config, defaults, log levels | Passwords, API keys, prod connection strings |

> ⚠️ `appsettings.json` is committed to source control — treat everything in it as **publicly readable**. Real secrets belong in env vars or a secret manager (Azure Key Vault, AWS Secrets Manager).

### 🔍 Reading Config — IConfiguration

```csharp
// Pattern 1 — Direct key access
string? value = builder.Configuration["Jwt:ExpiryMinutes"];
int expiry    = builder.Configuration.GetValue<int>("Jwt:ExpiryMinutes", defaultValue: 60);
string? conn  = builder.Configuration.GetConnectionString("DefaultConnection");

// Pattern 2 — Section access
IConfigurationSection jwtSection = builder.Configuration.GetSection("Jwt");
string? issuer = jwtSection["Issuer"];
bool exists    = builder.Configuration.GetSection("Jwt").Exists();
```

> 💡 **Best practice:** prefer **Options Binding** over raw string indexers in production — strong typing, IntelliSense, and `.ValidateDataAnnotations().ValidateOnStart()`.

<details>
<summary>🤔 <b>Quick Think — Configuration</b></summary>

**Q1:** How does ASP.NET Core load the default provider chain?
<details><summary>Show Answer</summary>✅ <code>WebApplication.CreateBuilder()</code> wires it up automatically.</details>

**Q2:** What does the key `"Logging:LogLevel:Default"` represent?
<details><summary>Show Answer</summary>✅ A nested path — colons flatten hierarchical JSON.</details>

**Q3:** `Jwt:Secret` is in both `appsettings.json` and an env var. Which wins?
<details><summary>Show Answer</summary>✅ The <b>environment variable</b> — higher in the provider stack.</details>

</details>

---

## 🛤️ Section 05 — MVC vs Web API

### 🖥️ MVC — Rendering Views

```csharp
public class ProductsController : Controller   // ← Controller (not ControllerBase)
{
    private readonly AppDbContext _context;
    public ProductsController(AppDbContext context) => _context = context;

    public async Task<IActionResult> Index()
    {
        var products = await _context.Products.ToListAsync();
        return View(products);   // renders Views/Products/Index.cshtml
    }
}
```

```razor
@model IEnumerable<Product>
<h1>All Products</h1>
<ul>
@foreach (var p in Model)
{
    <li>@p.Name — @p.Price.ToString("C")</li>
}
</ul>
```

### 📡 Web API — Returning JSON

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase  // ← ControllerBase (no View support)
{
    private readonly AppDbContext _context;
    public ProductsController(AppDbContext context) => _context = context;

    [HttpGet]
    public async Task<ActionResult<IEnumerable<Product>>> GetAll()
        => Ok(await _context.Products.ToListAsync());

    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product == null) return NotFound();
        return Ok(product);
    }
}
```

### 🧬 Controller vs ControllerBase

```mermaid
graph TD
    CB["ControllerBase<br/>Ok() · NotFound() · BadRequest()<br/>ModelState · HttpContext<br/>[FromBody] [FromQuery] [FromRoute]"]
    C["Controller : ControllerBase<br/>+ View() · PartialView()<br/>+ ViewBag · ViewData · TempData<br/>+ RedirectToAction()"]
    CB --> C
```

| | 📡 `ControllerBase` | 🖥️ `Controller` |
|---|---|---|
| Use for | Web API — lightweight | MVC — server-rendered HTML |
| HTTP helpers | ✅ `Ok()`, `NotFound()` | ✅ (inherited) |
| `View()` support | ❌ | ✅ |
| `ViewBag`/`TempData` | ❌ | ✅ |
| Overhead | Light | Heavier — loads Razor engine |

### 📊 Full Comparison

| | 🖥️ MVC | 📡 Web API |
|---|---|---|
| Base class | `Controller` | `ControllerBase` |
| Response format | HTML (Razor) | JSON / XML |
| Main consumer | Browser | Apps, SPAs, Services |
| Default routing | `{controller}/{action}` | `api/{controller}` |
| `[ApiController]` | ❌ Not used | ✅ Recommended |
| HTTP verbs | Mostly GET / POST | GET, POST, PUT, DELETE |
| Status codes | 200, 302 (redirect) | 200, 201, 204, 400, 404… |
| Auto validation | Manual check | ✅ Auto 400 |
| OpenAPI docs | ❌ N/A | ✅ `AddOpenApi()` |

### 🎯 Minimal APIs — The Third Way (.NET 6+)

```csharp
var app = builder.Build();

app.MapGet("/products", () => Results.Ok(_products));

app.MapGet("/products/{id:int}", (int id) =>
    _products.Find(p => p.Id == id) is { } p
        ? Results.Ok(p)
        : Results.NotFound());

app.MapPost("/products", (Product p) =>
{
    _products.Add(p);
    return Results.Created($"/products/{p.Id}", p);
});

app.Run();
```

```csharp
// NEW in .NET 10 — built-in DataAnnotations validation for Minimal APIs
builder.Services.AddValidation();

app.MapPost("/products", (CreateProductRequest req) =>
    TypedResults.Created($"/products/{Guid.NewGuid()}", req));

public record CreateProductRequest(
    [Required, StringLength(200)] string Name,
    [Range(0.01, 999_999)] decimal Price);
```

| Style | Best for |
|---|---|
| 🎯 Minimal APIs | Microservices, small focused services, fastest startup |
| 📡 Controller-based API | Large APIs (50+ endpoints), filters, conventions |
| 🖥️ MVC + Razor | Server-rendered pages, admin dashboards, SEO-critical pages |

<details>
<summary>🤔 <b>Quick Think — MVC vs Web API</b></summary>

**Q1:** Building a backend for a React mobile app — which fits best?
<details><summary>Show Answer</summary>✅ <b>Web API returning JSON</b> — React renders the UI client-side.</details>

**Q2:** Key difference between `Controller` and `ControllerBase`?
<details><summary>Show Answer</summary>✅ <code>Controller : ControllerBase</code> adds View support on top.</details>

**Q3:** What does `[ApiController]` give you?
<details><summary>Show Answer</summary>✅ Auto 400 on invalid model, <code>[FromBody]</code> inference, RFC 9457 Problem Details on errors.</details>

</details>

---

## 🎯 The Big Picture

```mermaid
graph TD
    A["🌐 1. Browser sends HTTP request<br/>Method + Headers + Body"] --> B["🛎️ 2. Reverse Proxy (production)<br/>Nginx/IIS terminates HTTPS, forwards to Kestrel"]
    B --> C["⚙️ 3. Kestrel hands off to your app<br/>Configured via appsettings.json / launchSettings.json"]
    C --> D["📋 4. App reads Configuration<br/>Provider chain resolves values for current environment"]
    D --> E["🎯 5. Controller / Endpoint runs<br/>MVC → View · Web API → JSON · Minimal API → endpoint"]
```

---

## 🧠 Quick Recall Cheat Sheet

- 🔵 **GET** — read only, no body, always safe to retry
- 🟢 **POST** — create, has body, calling twice creates two resources
- 🟡 **PUT** — full replace, idempotent, send the full object
- 🔴 **DELETE** — remove, no body, idempotent
- ✅ **2xx** success · ❌ **4xx** your fault · 💥 **5xx** our fault
- 🤝 `Accept` = what the client wants · `Content-Type` = what was actually sent
- 🛡️ Kestrel in production → **always** behind a reverse proxy
- 🌱 No `ASPNETCORE_ENVIRONMENT` set → defaults to **Production**
- ⛓️ Config precedence: `appsettings.json` < `appsettings.{Env}.json` < env vars < CLI args < in-memory
- 🖥️ `Controller` (Views) vs 📡 `ControllerBase` (JSON) — pick based on what you're returning

---

# 📘 Session 02 — From Pipeline to Routing

> With infrastructure foundations in place, this session covers the **runtime behavior** of your app — how requests flow through the pipeline, how assets are served, and how URLs are matched to the code that handles them.

---

## 🔧 Section 06 — Middleware

> The chain of components that handles every HTTP request and response. Every feature — auth, logging, routing, exception handling — is just middleware. Each component decides whether to pass the request to the next component or **short-circuit** the pipeline.

### 🔗 The Pipeline Model — Bidirectional Flow

The pipeline is a chain of nested delegates — a request travels **inward** through each component, hits the endpoint, then travels **outward** back through each middleware in reverse order as the response is built.

```mermaid
graph TD
    A["🛡️ 1. Exception Handler<br/>wraps everything below"] --> B["🔒 2. HTTPS Redirection"]
    B --> C["👤 3. Authentication<br/>who is the user?"]
    C --> D["🔑 4. Authorization<br/>what can they do?"]
    D --> E["🎯 5. Routing → Endpoint<br/>YOUR CODE"]
    E -.response flows back out.-> D
    D -.-> C
    C -.-> B
    B -.-> A
```

> 💡 Code **before** `await next()` runs on the request. Code **after** runs on the response. This is where timing, logging, and error wrapping all live.

```csharp
// Request timing — the classic example of bidirectional middleware
app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();      // ← before: request phase
    await next(context);                //   entire rest of pipeline runs here
    sw.Stop();                          // ← after: response phase
    context.Response.Headers.Append("X-Response-Time-Ms", sw.ElapsedMilliseconds.ToString());
});
```

### ⚙️ Use / Run / Map — The Three Registration Methods

```csharp
// Use — calls next() to continue the pipeline (most common)
app.Use(async (context, next) =>
{
    context.Response.Headers.Append("X-Request-Id", Guid.NewGuid().ToString());
    await next(context);   // ← MUST call this or pipeline stops here
});

// Run — terminal, no next() available. Anything registered AFTER is dead code!
app.Run(async context =>
{
    await context.Response.WriteAsync("Hello — pipeline ends here!");
});

// Map — branches into a SEPARATE sub-pipeline for a path prefix
app.Map("/health", healthApp =>
{
    healthApp.Run(async context => await context.Response.WriteAsync("Healthy ✅"));
});

// MapWhen — branch on any condition (not just path), terminal
app.MapWhen(
    ctx => ctx.Request.Query.ContainsKey("debug"),
    debugApp => debugApp.Run(async ctx => await ctx.Response.WriteAsync("Debug mode")));

// UseWhen — branch on any condition, but REJOINS the main pipeline afterward
app.UseWhen(
    ctx => ctx.Request.Path.StartsWithSegments("/api"),
    apiApp => apiApp.Use(async (ctx, next) => {
        ctx.Response.Headers.Append("X-Api", "true");
        await next(ctx);   // rejoins main pipeline
    }));
```

> ⚠️ `Map()` **removes** the matched path prefix from `HttpContext.Request.Path` inside the branch — `/health/live` becomes `/live`. `UseWhen()` does **not** remove the prefix.

| Method | Calls `next`? | Branches? | Rejoins? | Use for |
|---|:---:|:---:|:---:|---|
| `Use` | ✅ optional | ❌ | ✅ | Most middleware |
| `Run` | ❌ terminal | ❌ | ❌ | End of pipeline |
| `Map` | ❌ terminal | ✅ by path | ❌ | Path sub-pipelines |
| `MapWhen` | ❌ terminal | ✅ any condition | ❌ | Conditional pipelines |
| `UseWhen` | ✅ | ✅ any condition | ✅ | Conditional + rejoin |

### ⚠️ Ordering Rules — Where Most Pipeline Bugs Live

Middleware order is **not optional** — it's everything. ASP.NET Core can't warn you about ordering mistakes; it silently does what you tell it.

```csharp
// ── The correct production order ──────────────────────────────
app.UseForwardedHeaders();          // 1 — must be absolute first (proxy setup)

if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage(); // 2 — catch everything below (auto in Dev, .NET 6+)
else
    app.UseExceptionHandler("/error");

app.UseHsts();                      // 3 — HSTS header (prod only)
app.UseHttpsRedirection();          // 4 — http → https
app.MapStaticAssets();              // 5 — .NET 9+ (or UseStaticFiles for <.NET 9)
app.UseRouting();                   // 6 — match URL to endpoint
app.UseCors();                      // 7 — after routing, before auth
app.UseAuthentication();            // 8 — who is the user?
app.UseAuthorization();             // 9 — what can they do?
app.UseMiddleware<AuditMiddleware>(); // 10 — custom middleware last
app.MapControllers();               // 11 — endpoints at the end
app.Run();
```

#### ❌ Common Ordering Mistakes

```csharp
// MISTAKE 1 — Authorization before Authentication → User.Identity never populated
app.UseAuthorization();    // ← wrong order
app.UseAuthentication();

// MISTAKE 2 — Exception handler NOT first → exceptions elsewhere go unhandled
app.UseHttpsRedirection();
app.UseExceptionHandler("/error");  // ← too late

// MISTAKE 3 — CORS after Authorization → preflight OPTIONS rejected before headers added
app.UseAuthentication();
app.UseAuthorization();
app.UseCors();     // ← must come BEFORE auth

// MISTAKE 4 — Forwarded Headers after HTTPS Redirection → scheme still "http" when checked
app.UseHttpsRedirection();
app.UseForwardedHeaders();  // ← must be FIRST of all
```

> 🔑 **Golden Rule:** Exception Handler → HTTPS → Static Files → Routing → CORS → Authentication → Authorization → Endpoints.

### 📦 Built-in Middleware Reference

| Category | Middleware | Notes |
|---|---|---|
| 🛡️ Diagnostics | `UseExceptionHandler()` | Catches unhandled exceptions · must be first |
| 🛡️ Diagnostics | `UseDeveloperExceptionPage()` | Stack trace in browser · auto in Dev (.NET 6+) |
| 🔒 Security | `UseHsts()` | HSTS response header · prod only |
| 🔒 Security | `UseHttpsRedirection()` | Redirects HTTP → HTTPS |
| 🔒 Security | `UseAuthentication()` | Resolves user identity · before authz |
| 🔒 Security | `UseAuthorization()` | Enforces `[Authorize]` · after authn |
| ⚡ Performance | `MapStaticAssets()` | .NET 9+ · endpoint-based, build-time compression |
| ⚡ Performance | `UseStaticFiles()` | Serves wwwroot · short-circuits pipeline |
| ⚡ Performance | `UseResponseCaching()` | Server-side response cache · after auth |
| ⚡ Performance | `UseResponseCompression()` | Gzip / Brotli · early in pipeline |
| 🗺️ Routing | `UseRouting()` | URL → endpoint match · auto-added if omitted |
| 🗺️ Routing | `UseCors()` | CORS headers · after routing, before auth |
| 🗺️ Routing | `UseForwardedHeaders()` | Reads proxy headers · must be FIRST |
| 🗺️ Routing | `UseRateLimiter()` | Rate limiting policies · after routing |

> 💡 `UseStaticFiles()` short-circuits the pipeline — a request for `app.css` never reaches routing, authentication, or your controllers. You **cannot** protect static files with `[Authorize]` unless you add custom middleware before it.

### ✏️ Inline vs 🏗️ Class-Based Middleware

```csharp
// Inline — quick, simple cross-cutting concerns
app.Use(async (context, next) =>
{
    var ip = context.Connection.RemoteIpAddress?.ToString();
    if (new[] { "192.168.1.100", "10.0.0.5" }.Contains(ip))
    {
        context.Response.StatusCode = StatusCodes.Status403Forbidden;
        await context.Response.WriteAsync("Forbidden");
        return;   // ← short-circuits: next() is NOT called
    }
    await next(context);
});
```

```csharp
// Class-based — convention over interface: constructor + InvokeAsync(HttpContext, ...)
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    // Singleton-lifetime services → constructor injection
    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    // Scoped-lifetime services → InvokeAsync parameter injection (safe here!)
    public async Task InvokeAsync(HttpContext context, ICurrentUserService currentUser)
    {
        var sw = Stopwatch.StartNew();
        await _next(context);
        sw.Stop();
        _logger.LogInformation("{Method} {Path} → {Status} in {Ms}ms",
            context.Request.Method, context.Request.Path, context.Response.StatusCode, sw.ElapsedMilliseconds);
    }
}

// Register — better wrapped in an extension method
public static class RequestLoggingMiddlewareExtensions
{
    public static IApplicationBuilder UseRequestLogging(this IApplicationBuilder app)
        => app.UseMiddleware<RequestLoggingMiddleware>();
}
app.UseRequestLogging();   // ← reads just like built-in middleware
```

> ⚠️ Inline middleware captures variables from the enclosing scope — be careful capturing **Scoped** services in a closure. Use `context.RequestServices.GetRequiredService<T>()` or switch to class-based middleware.
> 💡 Inject **Singleton** services via the constructor, **Scoped** services via `InvokeAsync` parameters.

<details>
<summary>🤔 <b>Quick Think — Middleware</b></summary>

**Q1:** Why must `UseAuthentication()` come **before** `UseAuthorization()`?
<details><summary>Show Answer</summary>✅ Authentication populates <code>HttpContext.User</code> with identity/claims. Authorization reads that identity to decide access. Reversed order → <code>User.Identity</code> is empty → every <code>[Authorize]</code> silently fails.</details>

**Q2:** In one sentence each — when do you reach for `Use()`, `Run()`, and `Map()`?
<details><summary>Show Answer</summary>✅ <b>Use()</b> — work + pass control on (<code>await next()</code>). <b>Run()</b> — terminal endpoint, never calls next. <b>Map()</b> — branch by path prefix into a sub-pipeline.</details>

**Q3:** A teammate registers `app.UseMiddleware<Auditor>()` **after** `app.Run(...)`. Why isn't it logging anything?
<details><summary>Show Answer</summary>✅ <code>Run()</code> is terminal — the pipeline ends there. Anything registered after is dead code. Move it before <code>Run()</code>, or use <code>Use()</code> instead of <code>Run()</code>.</details>

</details>

---

## 📁 Section 07 — Static Files

> Assets served **as-is** — CSS, JS, images, fonts, PDFs — with no application code involved. `UseStaticFiles()` short-circuits the pipeline **before** routing, authentication, or any controller.

### 📂 wwwroot — The Web Root Convention

```
MyApp/
├── wwwroot/                    ← web root — publicly accessible
│   ├── css/site.css           → served at /css/site.css
│   ├── js/app.js              → served at /js/app.js
│   └── images/logo.png        → served at /images/logo.png
├── Controllers/                ← NOT publicly accessible
├── appsettings.json             ← NOT publicly accessible ✅
└── Program.cs                   ← NOT publicly accessible ✅
```

```csharp
var app = builder.Build();
app.UseStaticFiles();      // serves everything inside wwwroot — that's it!

// Must come BEFORE UseRouting() and UseAuthorization()
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();

// GET /css/site.css      → reads wwwroot/css/site.css ✅
// GET /appsettings.json  → 404 — NOT in wwwroot ✅
```

### ⚡ What UseStaticFiles Handles Automatically

- ✅ `Content-Type` resolved from extension (`.css` → `text/css`, `.png` → `image/png`)
- ✅ `ETag` and `Last-Modified` headers for browser caching
- ✅ Conditional requests → `304 Not Modified` when unchanged (no file transfer!)
- ✅ Range requests for large files → `206 Partial Content`
- ✅ `HEAD` requests — headers without body

> ⚠️ Registered **after** `UseStaticFiles()`? Skipped entirely for static file requests — auth and custom middleware included.

### 🚀 MapStaticAssets — The .NET 9+ Modern Default

```csharp
// .NET 8 and earlier
app.UseStaticFiles();              // ← old way

// .NET 9+ — endpoint-based, optimized, recommended default
app.MapStaticAssets();             // ← new default ✅
```

| MapStaticAssets adds | Detail |
|---|---|
| 🗜️ Build-time compression | gzip in dev, gzip + brotli in publish (~59% smaller transfers) |
| 🏷️ Content-based ETags | SHA-256 hash of file content — changes only when content changes |
| 🔖 Asset fingerprinting | `site.css` → `site.abc123.css` for cache-busting + long-lived caching |
| ⏭️ Optional short-circuit | `app.MapStaticAssets().ShortCircuit()` |

| Still need `UseStaticFiles()` for | `MapStaticAssets()` is best for |
|---|---|
| Custom `PhysicalFileProvider` folders | wwwroot files known at build time |
| Embedded resources / manifest streams | MVC, Razor Pages, Blazor apps |
| Files not known at build time (uploads) | .NET 9+, default for new projects |
| .NET 8 and earlier | — |

> 💡 `MapStaticAssets()` is an **endpoint**, not middleware — it plugs into routing rather than the request pipeline. Combining both (`MapStaticAssets()` for wwwroot + `UseStaticFiles()` for an uploads folder) is a valid hybrid pattern.

### 📁 Serving Outside wwwroot — Custom File Providers

```csharp
using Microsoft.Extensions.FileProviders;

// Serve files from a folder outside wwwroot at a custom URL path
app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider(
        Path.Combine(builder.Environment.ContentRootPath, "uploads")),
    RequestPath = "/uploads"
});
// GET /uploads/report.pdf → serves from {ContentRoot}/uploads/report.pdf ✅

// UseFileServer = UseStaticFiles + UseDefaultFiles + UseDirectoryBrowser in one call
app.UseFileServer(new FileServerOptions
{
    FileProvider            = new PhysicalFileProvider(Path.Combine(builder.Environment.ContentRootPath, "uploads")),
    RequestPath             = "/uploads",
    EnableDirectoryBrowsing = true
});
```

> ⚠️ **Security:** any folder passed to `PhysicalFileProvider` becomes **publicly accessible**, including subfolders. Never point it at your project root, ContentRoot, or anywhere containing `appsettings.json`, `.env`, or source code.

### 🔒 Static Files Bypass the Entire Auth Pipeline

```csharp
// UseStaticFiles short-circuits BEFORE all of these run:
// ✗ UseAuthentication()  ✗ UseAuthorization()  ✗ Controllers  ✗ Custom middleware

// ✅ For protected files, serve through a controller action instead:
[Authorize]
[HttpGet("files/{name}")]
public IActionResult Download(string name)
{
    var path = Path.Combine(_env.ContentRootPath, "secure-files", name);
    return PhysicalFile(path, "application/octet-stream", name);
    // Auth IS enforced — this goes through the full pipeline ✅
}
```

> 💡 Keep `wwwroot` for truly public, anonymous assets only. Anything needing a login, permission check, or audit trail → a controller action.

<details>
<summary>🤔 <b>Quick Think — Static Files</b></summary>

**Q1:** A teammate puts `secret-report.pdf` in `wwwroot/reports/` and adds `[Authorize]` to a `ReportsController`. The PDF is still publicly downloadable. Why?
<details><summary>Show Answer</summary>✅ <code>UseStaticFiles()</code> runs before auth and short-circuits as soon as it finds a matching file — the request never reaches the controller. Move the file out of <code>wwwroot</code> and serve via <code>PhysicalFile()</code> in an <code>[Authorize]</code>-protected action.</details>

**Q2:** When do you choose `MapStaticAssets()` over `UseStaticFiles()`, and when do you still need the latter?
<details><summary>Show Answer</summary>✅ <code>MapStaticAssets()</code> for typical build-time wwwroot assets on .NET 9+ (compression, ETags, fingerprinting for free). <code>UseStaticFiles()</code> for custom file providers, embedded resources, or files unknown at build time (e.g. uploads), or on .NET 8 and earlier.</details>

**Q3:** Visiting `/` shows a 404 instead of `wwwroot/index.html`, even though `UseStaticFiles()` is registered. What's missing?
<details><summary>Show Answer</summary>✅ <code>app.UseDefaultFiles()</code> registered **before** <code>UseStaticFiles()</code> — it rewrites <code>/</code> → <code>/index.html</code>, then StaticFiles serves it. (Or use <code>UseFileServer()</code>, which combines both.)</details>

</details>

---

## 🗺️ Section 08 — Routing

> Matches an incoming HTTP request URL to a specific endpoint — a controller action, Razor page, or minimal API handler. `UseRouting()` **matches** the endpoint; `MapControllers()` **registers** endpoints. Auth and CORS run *between* those two phases — exactly why pipeline order matters.

### 🏛️ Conventional Routing — Pattern-Based MVC

```csharp
app.MapControllerRoute(
    name:    "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

// {controller=Home} → HomeController by default
// {action=Index}    → Index() action by default
// {id?}             → optional route parameter
//
// GET /               → HomeController.Index()
// GET /Products/Edit/5 → ProductsController.Edit(id: 5)

// Shorthand
app.MapDefaultControllerRoute();
```

> ⚠️ **Never mix** conventional and attribute routing on the same controller — attribute routing takes full precedence and excludes the controller from conventional routes.

### 🏷️ Attribute Routing — Explicit & API-Heavy

```csharp
[ApiController]
[Route("api/[controller]")]         // [controller] → "products"
public class ProductsController : ControllerBase
{
    [HttpGet]                        // GET api/products
    public ActionResult<IEnumerable<Product>> GetAll() => Ok(_products);

    [HttpGet("{id:int}")]            // GET api/products/5
    public ActionResult<Product> GetById(int id) => Ok(_product);

    [HttpPost]                       // POST api/products
    public ActionResult<Product> Create(Product p) =>
        CreatedAtAction(nameof(GetById), new { id = p.Id }, p);

    [HttpPut("{id:int}")]            // PUT api/products/5
    public IActionResult Update(int id, Product p) => NoContent();

    [HttpDelete("{id:int}")]         // DELETE api/products/5
    public IActionResult Delete(int id) => NoContent();
}

// Absolute override — leading slash ignores the controller prefix
[HttpGet("/health")]
public IActionResult Health() => Ok("healthy");   // matches GET /health, not /api/products/health
```

> 💡 Prefer `api/[controller]` over hardcoding — the token auto-updates if the class is renamed. In stable public APIs, hardcode the segment to decouple the URL from the class name.

### 📐 Route Templates — Parameters, Defaults & Optional

```csharp
[HttpGet("api/products")]              // literal — matches only exactly
[HttpGet("api/products/{id}")]         // parameter — /api/products/5 → id="5"
"{controller=Home}/{action=Index}"     // default value — used when segment absent
[HttpGet("api/products/{id?}")]        // optional — id may be null
[HttpGet("files/{**path}")]            // catch-all — preserves slashes
[HttpGet("api/{version}/products/{id}")] // multiple — version="v2", id="42"
```

```csharp
// Route values bind to action parameters BY NAME automatically
[HttpGet("api/{version}/products/{id:int}")]
public IActionResult Get(string version, int id) { /* "42" → int 42 */ }

// Explicit [FromRoute] forces binding from route even if ambiguous
public IActionResult Get([FromRoute] int id, [FromQuery] string? filter) { }
```

> ⚠️ `{id?}` (optional — may be absent) and `{id=0}` (default — always present in matched values) look similar but differ. Never mix both on the same parameter.

### 🔒 Route Constraints — Enforcing Parameter Types

| Category | Constraint | Example | Matches | Rejects |
|---|---|---|---|---|
| Type | `int` | `{id:int}` | `42`, `-5` | `abc` |
| Type | `guid` | `{id:guid}` | `a1b2-...` | `42` |
| Type | `bool` | `{flag:bool}` | `true`, `false` | `1` |
| Type | `datetime` | `{date:datetime}` | `2026-04-18` | `tomorrow` |
| Range | `min(n)` | `{id:min(1)}` | `1`, `100` | `0`, `-1` |
| Range | `range(min,max)` | `{age:range(1,120)}` | `25` | `0`, `150` |
| Length | `minlength(n)` | `{slug:minlength(3)}` | `abc` | `ab` |
| Pattern | `alpha` | `{name:alpha}` | `John` | `John123` |
| Pattern | `regex(expr)` | custom | — | — |

```csharp
// Chain constraints with colons
[HttpGet("{id:int:min(1)}")]             // int AND >= 1

// Constraints disambiguate overlapping routes on the same controller
[HttpGet("{id:int}")]     // /products/42
[HttpGet("{slug:alpha}")] // /products/sale

// Custom constraint
public class EvenNumberConstraint : IRouteConstraint
{
    public bool Match(HttpContext? ctx, IRouter? route, string key,
        RouteValueDictionary values, RouteDirection direction)
        => int.TryParse(values[key]?.ToString(), out var n) && n % 2 == 0;
}
builder.Services.Configure<RouteOptions>(opts =>
    opts.ConstraintMap.Add("even", typeof(EvenNumberConstraint)));
```

> 💡 **Key insight:** route constraints are for **routing disambiguation**, not input validation. A rejected value falls through to the next route → potential **404**, not 400. Use DataAnnotations/FluentValidation for real validation rules.
> ⚠️ Regex escaping inside a route template: `\` → `\\`, `{ }` → `{{ }}`.

### ❓ Route vs Query Parameters — When to Use Each

```csharp
// Route parameters — identity of a resource
GET /api/customers/42/orders/7          // WHICH customer, WHICH order

[HttpGet("api/customers/{customerId:int}/orders/{orderId:int}")]
public ActionResult<Order> GetOrder(int customerId, int orderId) { }
```

```csharp
// Query parameters — filtering, sorting, paging (optional, with defaults)
GET /api/products?category=electronics&sort=price&page=2

[HttpGet]
public ActionResult<PagedResult<Product>> GetAll(
    string? category = null, string sort = "name", int page = 1, int pageSize = 20)
{ /* [ApiController]: simple types → [FromQuery], complex types → [FromBody] */ }
```

| | 🆔 Route Parameter | 🔧 Query Parameter |
|---|---|---|
| Example | `/api/customers/42` | `/api/products?sort=price` |
| Use when the value... | Identifies a specific resource, required, hierarchical | Filters/sorts/paginates, optional with a default |
| Removing it | Points to a **different resource** | Just changes how results are **presented** |

> 💡 **Rule of thumb:** if removing the value changes *which resource* the URL points to — route parameter. If it just changes *how results are presented* — query parameter.

### 📋 Template & Constraint Cheat Sheet

```
{id}                    — any value, string
{id:int}                — int only
{id:int:min(1)}         — int AND >= 1
{id?}                   — may be absent
{action=Index}          — "Index" when absent
{**path}                — catch-all, captures rest incl. slashes
[controller]             — class name sans "Controller"
/health                  — absolute override, ignores controller prefix
```

| | 🏛️ Conventional | 🏷️ Attribute |
|---|---|---|
| Defined | Centrally in `Program.cs` | On each controller/action |
| Best for | MVC / Razor views | REST APIs |
| URL flexibility | Follows a pattern | Full control |
| Never mix with | Attribute routing on same controller | Conventional routing on same controller |

<details>
<summary>🤔 <b>Quick Think — Routing</b></summary>

**Q1:** What does `{id:int:min(1)}` enforce, and what status does `/products/0` return?
<details><summary>Show Answer</summary>✅ Must be an int AND ≥ 1. <code>0</code> is a valid int but fails <code>min(1)</code> → router finds no matching route → <b>404</b>, not 400 (constraints are for disambiguation, not validation).</details>

**Q2:** Should `/api/products` use a route or query parameter to filter by category?
<details><summary>Show Answer</summary>✅ <b>Query parameter</b>: <code>/api/products?category=electronics</code> — it's a filter, not an identity; removing it should just return all products.</details>

**Q3:** `[Route("api/products")]` on the controller AND `[HttpGet("api/products/{id}")]` on the action — the action ends up at an unexpected URL. What happened, and how do you fix it?
<details><summary>Show Answer</summary>✅ Action templates combine with the controller prefix → the URL becomes <code>/api/products/api/products/{id}</code> (duplicated). Fix: use a relative template <code>[HttpGet("{id}")]</code>, or an absolute override starting with <code>/</code>.</details>

</details>

---

## 🧠 Session 02 Cheat Sheet

- 🔗 Code before `await next()` = request phase · after = response phase
- ⚠️ Pipeline order is everything — Exception Handler first, Endpoints last, always
- 🚫 Anything registered after `Run()` is dead code — never reached
- 🛡️ `UseAuthentication()` before `UseAuthorization()` — always, no exceptions
- 🌐 CORS after Routing, before Authentication — preflight must succeed before auth checks
- 📁 `UseStaticFiles()`/`MapStaticAssets()` **bypasses** auth entirely — never rely on `[Authorize]` for files in `wwwroot`
- 🚀 `.NET 9+` → prefer `MapStaticAssets()` over `UseStaticFiles()` for wwwroot content
- 🗺️ `UseRouting()` matches, `MapControllers()` executes — auth runs between them
- 🔒 Route constraints reject → **404**, not 400 (validation ≠ routing)
- 📐 Route params = resource identity · Query params = optional modifiers

---

# 📙 Session 03 — Controllers, Binding, Validation & Results

> The bridge between the pipeline and your application logic: how controllers are structured, how raw HTTP becomes typed C# parameters, how invalid input is rejected before your code runs, and how your return value becomes the exact HTTP response you intend.

---

## 🎮 Section 09 — Controllers & Action Methods

### 🧬 ControllerBase vs Controller — The Critical Split

`Controller` inherits from `ControllerBase` and adds Razor view support. If a controller never renders `.cshtml`, it's loading the entire Razor engine for nothing.

```csharp
// ✅ Web API — ControllerBase, returns JSON
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<Product>> GetAll() => Ok(_products);
}

// ✅ MVC — Controller, renders .cshtml
public class ProductsController : Controller
{
    public IActionResult Index() => View(_products);
}

// ❌ Wrong — API controller inheriting Controller (Razor loaded, never used)
public class ProductsController : Controller
{
    [HttpGet]
    public IActionResult GetAll() => Ok(_products);
}
```

> 💡 **Rule:** Building a REST API? → `ControllerBase`. Rendering HTML views? → `Controller`. Not sure? Look at your return statements — if you never call `View()`, use `ControllerBase`.

### 🏷️ [ApiController] — What It Silently Enables

| Behavior | Without `[ApiController]` | With `[ApiController]` |
|---|---|---|
| Invalid `ModelState` | Manual `if (!ModelState.IsValid) return BadRequest(ModelState);` on every action | Automatic 400 ProblemDetails **before** the action runs |
| Binding source | Explicit `[FromRoute]`/`[FromBody]`/`[FromQuery]` everywhere | Inferred from parameter type |
| File uploads | Explicit `[FromForm]` | `IFormFile`/`IFormFileCollection` inferred automatically |
| Error bodies | Empty body on 4xx | Structured `ProblemDetails` always |

```csharp
// Inference rules with [ApiController]:
// Complex type (class/record)      → [FromBody]
// Simple type matching route param → [FromRoute]
// Simple type NOT in route         → [FromQuery]
// IFormFile / IFormFileCollection  → [FromForm]
// CancellationToken / HttpContext  → special, not bound from request

public IActionResult Update(int id, UpdateProductDto dto, bool notify) { }
// id → FromRoute · dto → FromBody · notify → FromQuery
```

> 💡 Apply `[ApiController]` at the assembly level — `[assembly: ApiController]` — to enable it for every controller at once.

### ✍️ Action Signatures & 📤 Return Types

```csharp
[HttpPut("api/products/{id:int}")]
public async Task<IActionResult> Update(
    [FromRoute]  int              id,
    [FromBody]   UpdateProductDto dto,
    [FromQuery]  bool             notify,
    [FromHeader] string?          etag,
    CancellationToken             ct)
{
    var product = await _repo.FindAsync(id, ct);
    if (product is null) return NotFound();
    await _repo.UpdateAsync(product, dto, ct);
    return NoContent();
}
```

```csharp
// Three return type shapes:
// Shape 1 — concrete T: simplest, but can't return NotFound() etc.
public Product GetById(int id) => _product;

// Shape 2 — IActionResult: flexible, but Swagger can't infer success type
public IActionResult GetById(int id) => p is null ? NotFound() : Ok(p);

// Shape 3 — ActionResult<T>: BEST for APIs — flexible AND typed
public ActionResult<Product> GetById(int id) => p is null ? NotFound() : p;  // implicit cast
```

### ⚡ Sync vs Async — Why It Matters

```csharp
// ❌ Sync — blocks a thread for the entire DB round-trip
[HttpGet("{id}")]
public ActionResult<Product> GetById(int id)
{
    var product = _context.Products.Find(id);   // thread blocked
    return product is null ? NotFound() : product;
}

// ✅ Async — thread released while DB query runs
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = await _context.Products.FindAsync(id);
    return product is null ? NotFound() : product;
}
```

```csharp
// Parallel I/O — independent async calls run simultaneously
var (productsTask, ordersTask) = (_context.Products.CountAsync(ct), _context.Orders.CountAsync(ct));
await Task.WhenAll(productsTask, ordersTask);
```

> ⚠️ **Never** call `.Result` or `.Wait()` inside an async context — thread-pool starvation, deadlock risk. Always pass `CancellationToken` through every async call.
> ✅ Sync is still fine when there's genuinely **no I/O** (e.g. returning a version string, pure in-memory math).

### 🔧 Controller Conventions — Discovery, Naming & DI

```csharp
// Discovered as a controller when ANY of these are true:
// 1. Class name ends with "Controller"
// 2. Class inherits ControllerBase / Controller
// 3. Decorated with [Controller]

public class ProductsController : ControllerBase { }      // ✅ discovered
[ApiController] public class Products : ControllerBase { } // ✅ discovered (no suffix needed)
public abstract class BaseApiController : ControllerBase { } // ❌ abstract, excluded
[NonController] public class HelperController : ControllerBase { } // ❌ opts out
```

```csharp
// Base controller pattern — centralize shared attributes
[ApiController]
[Route("api/[controller]")]
[Authorize]
public abstract class ApiControllerBase : ControllerBase
{
    protected IActionResult OkOrNotFound<T>(T? value) => value is null ? NotFound() : Ok(value);
}

public class ProductsController : ApiControllerBase
{
    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id) => OkOrNotFound(await _repo.FindAsync(id));
}
```

```csharp
// Primary constructor DI (C# 12+) — services injected directly
[ApiController]
[Route("api/[controller]")]
public class OrdersController(
    IOrderService              orderService,
    ILogger<OrdersController>  logger) : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Order>>> GetAll()
        => Ok(await orderService.GetAllAsync());
}
```

> 💡 **Best practice:** keep controllers thin — HTTP concerns only (read input, call a service, return a result). An action longer than ~10 lines usually means logic belongs in a service.

<details>
<summary>🤔 <b>Quick Think — Controllers</b></summary>

**Q1:** When should a controller inherit `Controller` instead of `ControllerBase`, and what's the cost of getting it wrong?
<details><summary>Show Answer</summary>✅ Only when rendering Razor views (<code>View()</code>, <code>ViewBag</code>, etc.). Getting it wrong on an API controller drags in the Razor engine — extra startup time, memory, and signals architectural confusion.</details>

**Q2:** Name three things `[ApiController]` silently does for you.
<details><summary>Show Answer</summary>✅ Automatic 400 ProblemDetails on invalid ModelState · binding source inference (body/route/query/form) · structured ProblemDetails on all error responses.</details>

**Q3:** A teammate writes `_service.GetDataAsync().Result` in an action. Why dangerous, and the fix?
<details><summary>Show Answer</summary>✅ <code>.Result</code> blocks the thread, risking thread-pool starvation and deadlocks. Fix: make the action <code>async</code> and <code>await</code> the call, passing a <code>CancellationToken</code>.</details>

</details>

---

## 🔄 Section 10 — Model Binding

> Automatically maps route segments, query strings, body, headers, and form fields into typed C# action parameters — usually DTOs. Runs **before** your action body executes; if binding/validation fails with `[ApiController]`, your action is never called.

### 📌 [FromRoute] — Values from the URL Path

```csharp
[HttpGet("api/customers/{customerId:int}/orders/{orderId:int}")]
public ActionResult<Order> GetOrder([FromRoute] int customerId, [FromRoute] int orderId) { }
// GET /api/customers/42/orders/7 → customerId=42, orderId=7 (auto-converted)
```

> ⚠️ Route **constraint** rejection (`{id:int}` + `/products/abc`) → **404** (route not matched). Binding failure without a constraint (`{id}` + non-int parameter) → **400** (bad request). Prefer constraints — 404 is the more correct response when the URL shape is wrong.

### ❓ [FromQuery] — Values from the Query String

```csharp
// Complex query object — cleaner than many individual [FromQuery] params
public class ProductFilter
{
    public string?  Category { get; set; }
    public decimal? MinPrice { get; set; }
    public string   Sort     { get; set; } = "name";
    public int      Page     { get; set; } = 1;
}

[HttpGet]
public ActionResult<PagedResult<Product>> GetAll([FromQuery] ProductFilter filter) { }

// Array binding — repeated key
[HttpGet]
public IActionResult GetByIds([FromQuery] int[] ids) { }
// GET /api/products?ids=1&ids=2&ids=3 → ids = [1,2,3]
```

> ⚠️ Query keys are case-insensitive but **not trimmed** — always `.Trim()` string query values before using them in searches.

### 📦 [FromBody] — The Deserialized Request Body

```csharp
public class CreateProductDto
{
    [Required, MaxLength(200)] public string Name { get; set; } = "";
    [Range(0.01, 99999)] public decimal Price { get; set; }
}

[HttpPost]
public async Task<ActionResult<Product>> Create([FromBody] CreateProductDto dto) { }
```

```csharp
// ❌ Only ONE [FromBody] per action — throws InvalidOperationException at startup
public IActionResult Wrong([FromBody] ProductDto p, [FromBody] AddressDto a) { }

// ✅ Fix — wrap into a single DTO
public class CreateOrderDto { public ProductDto Product{get;set;} public AddressDto Address{get;set;} }
```

> 💡 The body stream is consumed once. For webhook signature verification needing raw bytes, call `Request.EnableBuffering()` in middleware **before** MVC runs, then reset `Request.Body.Position = 0`.

### 🏷️ [FromHeader] & 📋 [FromForm]

```csharp
public IActionResult Get(int id,
    [FromHeader(Name = "If-None-Match")] string? etag,
    [FromHeader(Name = "X-Correlation-Id")] string? correlationId) { }
// Header names contain hyphens — invalid in C# identifiers → always use Name = "..."

[HttpPost("upload")]
public async Task<IActionResult> Upload([FromForm] string title, [FromForm] IFormFile file) { }
```

### 📋 Binding Sources — Quick Reference

| Attribute | Source | Example | Use for |
|---|---|---|---|
| `[FromRoute]` | URL path segment | `/products/42` | Resource ID, slug |
| `[FromQuery]` | Query string | `?page=2&sort=name` | Filter, sort, page |
| `[FromBody]` | Request body | `{"name":"Laptop"}` | POST/PUT DTOs |
| `[FromHeader]` | HTTP header | `X-Correlation-Id: abc` | Auth, ETag, tracing |
| `[FromForm]` | Form / multipart | HTML form, file upload | File upload, MVC forms |

> ⚠️ **The #1 "my DTO is always null" bug:** without `[ApiController]`, a complex type binds from form/route/query — **not** the JSON body — silently. Always add `[ApiController]` or be explicit with `[FromBody]`.

<details>
<summary>🤔 <b>Quick Think — Model Binding</b></summary>

**Q1:** True or false — without `[ApiController]`, a complex DTO binds from the JSON body silently.
<details><summary>Show Answer</summary>✅ <b>False</b> — it binds from form/route/query and silently ignores the JSON body. This is the most common "DTO is always null" bug.</details>

**Q2:** When do you use `[FromHeader(Name = "X-Correlation-Id")]`, and what's the gotcha?
<details><summary>Show Answer</summary>✅ For out-of-band metadata (API keys, correlation IDs, ETags). Gotcha: header names contain hyphens, invalid in C# identifiers — always set <code>Name</code> explicitly, and declare the parameter nullable.</details>

**Q3:** Two `[FromBody]` params on one action — app fails to start. Why, and the fix?
<details><summary>Show Answer</summary>✅ The body is a single stream, readable once — only one <code>[FromBody]</code> allowed per action. Fix: combine both into one wrapper DTO.</details>

</details>

---

## ✅ Section 11 — Validation & ModelState

> Runs after model binding, before your action. With `[ApiController]`, failed validation never reaches your action — a 400 ProblemDetails is returned automatically.

### 🏷️ DataAnnotations — Declarative Rules

```csharp
public class CreateProductDto
{
    [Required(ErrorMessage = "Name is required.")]
    [MinLength(2)] [MaxLength(200)]
    public string Name { get; set; } = "";

    [Required] [Range(0.01, 99999.99)]
    public decimal Price { get; set; }

    [RegularExpression(@"^[A-Z]{2}\d{4}$", ErrorMessage = "SKU must be 2 letters + 4 digits.")]
    public string? Sku { get; set; }

    [EmailAddress] public string? SupplierEmail { get; set; }
}
```

| Category | Attributes |
|---|---|
| Required & length | `[Required]`, `[MinLength(n)]`, `[MaxLength(n)]`, `[StringLength]` |
| Numeric & pattern | `[Range(min,max)]`, `[RegularExpression]`, `[CreditCard]`, `[EnumDataType]` |
| Built-in formats | `[EmailAddress]`, `[Url]`, `[Phone]`, `[Compare]` |

> 💡 Always set a meaningful `ErrorMessage` — the default messages are technical, not client-friendly.

### 📋 ModelState — Reading Validation Results

```csharp
// Without [ApiController] — manual check
if (!ModelState.IsValid) return BadRequest(ModelState);

// Manual error — business rule failure
ModelState.AddModelError("Name", "A product with this name already exists.");
ModelState.AddModelError("", "Model-level error (empty key)");
```

```json
// HTTP 400 — what BadRequest(ModelState) returns
{
  "title":  "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name":  ["Name is required.", "Name must be at least 2 characters."],
    "Price": ["Price must be between 0.01 and 99999.99."]
  }
}
```

> 💡 **All** errors are reported at once — not just the first — so a client can display every problem in one round-trip.

### 🤖 Automatic 400 — What [ApiController] Does

```csharp
// ✅ With [ApiController] — the manual check is GONE
[HttpPost]
public async Task<IActionResult> Create(CreateProductDto dto)
{
    // Guaranteed valid here — 400 already sent if not
    var product = await _service.CreateAsync(dto);
    return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}
```

```csharp
// Customize the automatic 400 response globally
builder.Services.Configure<ApiBehaviorOptions>(options =>
{
    options.InvalidModelStateResponseFactory = context =>
    {
        var problem = new ValidationProblemDetails(context.ModelState)
        {
            Title = "Validation failed.",
            Status = StatusCodes.Status400BadRequest
        };
        return new BadRequestObjectResult(problem);
    };
});
```

### ✏️ Custom Validation Attributes

```csharp
public class FutureDateAttribute : ValidationAttribute
{
    public FutureDateAttribute() : base("The date must be in the future.") { }

    protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
        => value is DateTime date && date > DateTime.UtcNow
            ? ValidationResult.Success
            : new ValidationResult(ErrorMessage, new[] { ctx.MemberName! });
}

public class CreateEventDto
{
    [Required] public string Title { get; set; } = "";
    [Required, FutureDate] public DateTime StartsAt { get; set; }
}
```

> ⚠️ Custom `ValidationAttribute.IsValid()` is **synchronous only** — cannot do async DB checks (e.g. "is this username taken?"). Use `IValidatableObject` for cross-property rules, or a service-layer check for async/business rules.

### 🧱 Three-Layer Validation Model

| Layer | Handles | Tool |
|---|---|---|
| 🏗️ Structural | Required, length, range, format, regex | DataAnnotations / custom `ValidationAttribute` |
| 🔗 Cross-property | `EndDate > StartDate`, conditional requirements | `IValidatableObject` |
| 🚀 Async / Business | Uniqueness in DB, existence checks, policies | Service layer + `ModelState.AddModelError` |

<details>
<summary>🤔 <b>Quick Think — Validation</b></summary>

**Q1:** 3 fields fail validation — does the API return all 3 errors or just the first? Why does it matter?
<details><summary>Show Answer</summary>✅ <b>All 3 at once</b> — lets a form show every problem in a single round-trip instead of a frustrating fix-one-resubmit cycle.</details>

**Q2:** `[Required]` on both `Discount` and `DiscountReason`, but the rule is "if Discount is set, DiscountReason is required." Why doesn't `[Required]` express this?
<details><summary>Show Answer</summary>✅ <code>[Required]</code> is single-field only. Use <code>IValidatableObject.Validate()</code> on the DTO to express cross-property conditional logic.</details>

</details>

---

## 📤 Section 12 — Action Results

> Every action result is the complete instruction for building the HTTP response — status code, headers, body. `Ok()`, `NotFound()` etc. are shortcuts to specific result classes.

### 🔀 IActionResult vs ActionResult\<T\>

| Shape | Can return errors? | Swagger knows type? | Implicit cast from T? | Best for |
|---|:---:|:---:|:---:|---|
| Concrete `T` | ❌ | ✅ | N/A | Never-fail GETs |
| `IActionResult` | ✅ | ❌ | ❌ | Legacy / dynamic shapes |
| ⭐ `ActionResult<T>` | ✅ | ✅ | ✅ | **ALL API actions** |

```csharp
// ActionResult<T> — best of both worlds
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = await _service.FindAsync(id);
    return product is null ? NotFound() : product;   // implicit cast ✅
}
```

### ✅ 2xx Success Results

```csharp
Ok(data);                                              // 200 + body — GET, PUT returning resource
CreatedAtAction(nameof(GetById), new { id = p.Id }, p); // 201 + Location header
NoContent();                                            // 204 — DELETE, PUT with no return body
Accepted($"/api/jobs/{jobId}", new { jobId });          // 202 — async processing started
```

> ⚠️ Never `Ok(null)` for a successful delete/update — use `NoContent()`. A 204 response **must** have no body.

### ❌ 4xx Client Error Results

| Code | Helper | Meaning |
|---|---|---|
| 400 | `BadRequest(ModelState)` | Invalid input, validation fail |
| 401 | `Unauthorized()` | Not authenticated |
| 403 | `Forbid()` | Auth policy rejected *(triggers auth handler — not for business rules!)* |
| 404 | `NotFound()` | Resource missing |
| 409 | `Conflict(data)` | Duplicate, version conflict |
| 422 | `UnprocessableEntity(ModelState)` | Structurally valid, semantically invalid |

> ⚠️ **401 vs 403:** 401 = "I don't know who you are." 403 = "I know who you are — not allowed." `Forbid()` triggers the auth pipeline itself — for business-level denials use `StatusCode(403)` or `Problem(statusCode: 403)`.

### 📦 ProblemDetails — RFC 9457 Structured Errors

```csharp
// Problem() — general errors
return Problem(title: "Product not found.", detail: $"No product with ID {id}.", statusCode: 404);

// ValidationProblem() — same format as [ApiController]'s automatic 400
if (!ModelState.IsValid) return ValidationProblem(ModelState);
```

```json
{
  "type": "https://errors.example.com/product-not-found",
  "title": "Product not found.",
  "status": 404,
  "detail": "No product exists with ID 42.",
  "instance": "/api/products/42"
}
```

> 💡 Use `ValidationProblem(ModelState)` instead of `BadRequest(ModelState)` when adding errors manually — same RFC-compliant format as the automatic `[ApiController]` 400.

### ⚙️ StatusCode() & Files

```csharp
return StatusCode(StatusCodes.Status429TooManyRequests);   // always use named constants
return File(bytes, "application/pdf", "invoice.pdf");       // file from memory
return PhysicalFile(path, "application/pdf", "report.pdf"); // file from disk
```

### 🖥️ MVC-Only Results — Contrast with Web API

| | 📡 Web API (`ControllerBase`) | 🖥️ MVC (`Controller`) |
|---|---|---|
| Success | `Ok(data)`, `CreatedAtAction()` | `View(model)`, `PartialView()` |
| Navigation | — | `RedirectToAction()`, `RedirectToPage()` |
| Errors | `Problem()` → JSON | Rarely used — feels out of place with HTML |

```csharp
return View(product);                                  // MVC only
return RedirectToAction("Details", new { id = p.Id }); // MVC only — 302
return LocalRedirect(returnUrl!);                       // safe — relative URLs only
```

> ⚠️ `View()` and `RedirectToAction()` don't exist on `ControllerBase` — a compile error there is a hint you picked the wrong base class.

<details>
<summary>🤔 <b>Quick Think — Action Results</b></summary>

**Q1:** What does `Ok(product)` do under the hood, and why does `return product;` only work with `ActionResult<Product>`?
<details><summary>Show Answer</summary>✅ <code>Ok()</code> creates an <code>OkObjectResult</code> (200 + serialized body). <code>ActionResult&lt;T&gt;</code> defines an implicit conversion from <code>T</code>, so the compiler wraps it automatically — only possible because of that generic wrapper type.</details>

**Q2:** A junior dev uses `Forbid()` to deny access for a failed business rule. Why wrong, and the fix?
<details><summary>Show Answer</summary>✅ <code>Forbid()</code> triggers the auth scheme's forbidden handler, not a plain 403. For business-rule denials use <code>StatusCode(403)</code> or <code>Problem(statusCode: 403)</code>.</details>

**Q3:** Swagger shows the response as generic "object" for an `IActionResult` action. How do you fix it without switching to `ActionResult<T>`?
<details><summary>Show Answer</summary>✅ Add <code>[ProducesResponseType(typeof(Product), 200)]</code> and similar attributes per status code — Swagger reads the metadata instead of inferring from the return type.</details>

</details>

---

## 🧠 Session 03 Cheat Sheet

- 🧬 API → `ControllerBase` · MVC → `Controller` — never swap them
- 🏷️ Always add `[ApiController]` to API controllers — eliminates boilerplate
- 📤 Default to `ActionResult<T>` for every API action — typed + flexible
- ⚡ Use `async`/`await` for any I/O; never `.Result`/`.Wait()` in async code
- 📌 `[FromRoute]` = identity · ❓ `[FromQuery]` = filters/paging · 📦 `[FromBody]` = once per action only
- ⚠️ No `[ApiController]` → complex type binds from form/query, **not** JSON body — the #1 "DTO is always null" bug
- 🤖 `[ApiController]` + DataAnnotations = zero manual validation boilerplate
- 📋 `ValidationProblem(ModelState)` over `BadRequest(ModelState)` — consistent RFC format
- ✅ POST creates → `201 CreatedAtAction`, never 200 · DELETE/PUT no body → `204 NoContent`, never `Ok(null)`
- 🚫 `Forbid()` ≠ business 403 — it triggers the auth pipeline; use `StatusCode(403)` for app-level denials

---

<p align="center"><i>📚 Personal study notes — Pre ASP.NET Core, Sessions 01, 02 & 03</i></p>
