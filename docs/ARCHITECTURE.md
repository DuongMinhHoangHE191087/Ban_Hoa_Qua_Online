# Architecture — MetaFruit (Ban_Hoa_Qua_Online)

> Every claim below cites `path:line` in this repository (checked against commit `ac560ac` plus this change). Mermaid diagrams are written for GitHub's renderer; rendering was not verified before push.

## 1. System context

```mermaid
flowchart LR
  guest["Guest / Customer"]
  shop["Shop owner"]
  ship["Delivery staff"]
  adm["Admin"]
  app["MetaFruit - Jakarta Servlet 6 / JSP app on Tomcat 10.1"]
  db[("Microsoft SQL Server")]
  sepay["SePay (VietQR bank webhook)"]
  goog["Google OAuth 2.0"]
  smtp["SMTP mail server"]
  gem["Gemini API (AI search)"]
  guest --> app
  shop --> app
  ship --> app
  adm --> app
  app --> db
  sepay --> app
  app --> goog
  app --> smtp
  app --> gem
```

- Servlet 6.0 web app: `web/WEB-INF/web.xml:2`; Java 17 and Tomcat target: `nbproject/project.properties:86`, `nbproject/project.properties:56`; layering rule: `AGENTS.md:5`.
- Role constants `CUSTOMER`, `SHOP_OWNER`, `DELIVERY`, `ADMIN` (guest is an unauthenticated visitor, not a constant): `src/java/config/AppConfig.java:132` to `src/java/config/AppConfig.java:135`.
- SePay payment webhook endpoint: `src/java/servlet/api/shop/PaymentWebhookServlet.java:36`.
- Google login callback: `src/java/servlet/auth/GoogleCallbackServlet.java:33`; account creation on first Google login: `src/java/service/auth/AuthService.java:396`.
- Email over SMTP: `src/java/service/system/EmailService.java:201`.
- AI product search calls the Gemini API, key read from the `GEMINI_API_KEY` environment variable (or set in Admin): `src/java/service/chat/AiSearchService.java:334`.

## 2. Components and layers

```mermaid
flowchart TB
  subgraph Filters["Servlet filter chain (web.xml order)"]
    F1["GlobalException, SecurityHeaders, RateLimit"] --> F2["Encoding, Logging, SessionRestore"] --> F3["Csrf"] --> F4["Auth, Role"]
  end
  subgraph Ctl["servlet/ controllers"]
    C1["guest, auth"]
    C2["customer"]
    C3["shop"]
    C4["delivery"]
    C5["admin"]
    C6["api: cart, chat, shop/payment webhook, user"]
  end
  subgraph Svc["service/"]
    S1["auth, cart/Checkout"]
    S2["catalog, order, shop/Payment+Settlement"]
    S3["chat, system/Email"]
  end
  subgraph Dao["dao/ (all SQL here)"]
    D["PreparedStatement DAOs via ConnectionPool"]
  end
  subgraph Bg["listener/ background jobs"]
    L1["AutoSettlement, AutoCancelUnpaid, AutoExpiry, PaymentReconcile"]
  end
  WS["websocket/ChatEndpoint"]
  Filters --> Ctl --> Svc --> Dao --> DB[("SQL Server")]
  Bg --> Svc
  WS --> Svc
```

- Filter order is the order of `<filter-mapping>` entries, starting `web/WEB-INF/web.xml:151`: `RateLimitFilter` only on `/auth/login`, `/auth/register`, `/api/*` (`web/WEB-INF/web.xml:161`); `CsrfFilter` on `/*` (`web/WEB-INF/web.xml:189`); `AuthFilter` on `/customer/*`, `/shop/*`, `/delivery/*`, `/admin/*`, `/checkout` (`web/WEB-INF/web.xml:194`). Filter classes: `src/java/filter/SecurityHeadersFilter.java:26`, `src/java/filter/RateLimitFilter.java:43`, `src/java/filter/EncodingFilter.java:16`, `src/java/filter/CsrfFilter.java:29`, `src/java/filter/AuthFilter.java:32`, `src/java/filter/RoleFilter.java:35`.
- Controllers are grouped by actor under `src/java/servlet/{guest,auth,customer,shop,delivery,admin,api}`; JSPs are kept under `WEB-INF/jsp` so they are not reachable by URL: `AGENTS.md:6`.
- DB access goes through `ConnectionPool`: tries Tomcat JDBC pool, then DBCP2, then `DriverManager` (`src/java/dao/system/ConnectionPool.java:13`, `src/java/dao/system/ConnectionPool.java:67`); entry point `src/java/dao/system/ConnectionPool.java:63`. Connection settings are constants in `AppConfig` (`src/java/config/AppConfig.java:23`); a JNDI resource template exists at `src/conf/context.xml:16`.
- Background jobs are `@WebListener` classes: `src/java/listener/AppStartupListener.java:20`, `src/java/listener/AutoSettlementListener.java:39` (settlement, hourly: `src/java/listener/AutoSettlementListener.java:47`), `src/java/listener/AutoCancelUnpaidListener.java:32` (unpaid orders cancelled after 15 min, checked every 2 min: `src/java/listener/AutoCancelUnpaidListener.java:35`), `src/java/listener/AutoExpiryListener.java:41` (expired batches, daily: `src/java/listener/AutoExpiryListener.java:58`), `src/java/listener/PaymentReconcileListener.java:38` (payment reconcile).
- Realtime chat WebSocket: `src/java/websocket/ChatEndpoint.java:32`.
- Delivery logic: `src/java/service/order/DeliveryService.java:41`; settlement logic: `src/java/service/shop/SettlementService.java:24`.

## 3. Main flow: checkout with VietQR payment

```mermaid
sequenceDiagram
  participant C as Customer browser
  participant F as Filters (Csrf, Auth)
  participant K as CheckoutServlet
  participant S as CheckoutService
  participant D as DAO / SQL Server
  participant B as Bank + SePay
  participant W as PaymentWebhookServlet
  participant P as PaymentService
  C->>F: POST /checkout (CSRF token)
  F->>K: authenticated
  K->>S: placeOrder
  S->>D: one transaction: order, items, stock, coupon
  S-->>C: order PENDING_PAYMENT + VietQR info (redirect, PRG)
  C->>B: transfer money
  B->>W: POST /api/payment/webhook
  W->>P: processWebhook
  P->>D: insert dedup row, match order and amount, mark paid
  Note over D: AutoCancelUnpaidListener cancels unpaid orders after 15 min
```

- Servlet: `src/java/servlet/customer/cart/CheckoutServlet.java:43`; service entry: `src/java/service/cart/CheckoutService.java:88`; the transaction is opened with `setAutoCommit(false)` at `src/java/service/cart/CheckoutService.java:169`.
- Webhook handling: `src/java/servlet/api/shop/PaymentWebhookServlet.java:36` then `src/java/service/shop/PaymentService.java:412`; duplicate-delivery guard inserts into a dedup table before processing (`src/java/service/shop/PaymentService.java:475`), table at `database/Schema.sql:398`.
- Safety net for paid-but-unmarked orders: `src/java/service/shop/PaymentService.java:227`, run by `src/java/listener/PaymentReconcileListener.java:38`.
- Status names such as `PENDING_PAYMENT` and `PAID` come from the previous README and the cancel job (`src/java/listener/AutoCancelUnpaidListener.java:32`); the webhook path is `/api/payment/webhook` (the earlier README named a different path).

## 4. Data model (SQL Server)

```mermaid
erDiagram
  users ||--o{ orders : "customer_id"
  users ||--o{ orders : "owner_id (shop)"
  orders ||--o{ orders : "parent_order_id"
  users ||--o{ products : "owner_id"
  products ||--o{ product_variants : "product_id"
  orders ||--o{ order_items : "order_id"
  orders ||--o| payment_transactions : "order_id UNIQUE"
  orders ||--o| deliveries : "order_id UNIQUE"
  orders ||--o| shop_settlement_orders : "order_id UNIQUE"
  shop_settlements ||--o{ shop_settlement_orders : "settlement_id"
```

- Foreign keys drawn above: `database/Schema.sql:249`, `database/Schema.sql:250`, `database/Schema.sql:251`, `database/Schema.sql:122`, `database/Schema.sql:163`, `database/Schema.sql:283`, `database/Schema.sql:379`, `database/Schema.sql:420`, `database/Schema.sql:368`, and `shop_settlement_orders.settlement_id` (`database/Schema.sql:365`).
- Schema file `database/Schema.sql` creates 29 tables. Core ones: `database/Schema.sql:16`, `database/Schema.sql:74`, `database/Schema.sql:120`, `database/Schema.sql:161`, `database/Schema.sql:247`, `database/Schema.sql:281`, `database/Schema.sql:377`, `database/Schema.sql:398`, `database/Schema.sql:407`, `database/Schema.sql:418`, `database/Schema.sql:309`, `database/Schema.sql:332`, `database/Schema.sql:365`, `database/Schema.sql:447`.
- Seed/setup script (creates database `OnlineFruitShopping`): `database/Setup_OnlineFruitShopping.sql:13`.

## 5. Deployment

```mermaid
flowchart LR
  ide["NetBeans / Ant build (build.xml)"] --> war["WAR"]
  war --> tc["Tomcat 10.1"]
  tc --> db[("SQL Server 2019/2022")]
  tc --> up["uploads directory under user.home"]
  tc --> ext["SePay / Google / SMTP / Gemini"]
```

- Built with Ant through NetBeans (`build.xml`, `nbproject/`); Tomcat is the configured server: `nbproject/project.properties:56`.
- Uploads are stored outside the web root: `PERSISTENT_UPLOAD_DIR` is derived from `user.home` (`src/java/config/AppConfig.java:85`).
- Configuration lives in Java constants in `AppConfig`; the repo also has a `.env.template` listing variable names (DB, Google OAuth, and others), but a `getenv` search finds only `AiSearchService` reading the environment. No container, CI or cloud deployment files exist in the repo; deployment beyond a local or self-hosted Tomcat is not documented and was not verified.
