<p align="center"><img src="docs/assets/icon.svg" alt="MetaFruit" width="96" height="96"></p>

# MetaFruit - multi-vendor online fruit marketplace

**English** | [Tiếng Việt](README.vi.md) | [Architecture](docs/ARCHITECTURE.md)

A Jakarta EE (Servlet 6, JSP) web app where several shops sell fruit to customers, with VietQR bank-transfer payment confirmed by a SePay webhook, delivery tracking and automatic revenue settlement for shops. Layered as servlet, service, DAO, on Microsoft SQL Server. The UI is in Vietnamese.

## Features

- Roles: guest, customer, shop owner, delivery staff, admin; URL areas `/customer/*`, `/shop/*`, `/delivery/*`, `/admin/*` guarded by filters.
- Account flows: register with email verification, login, Google OAuth 2.0, forgot and reset password.
- Catalog: products with weight variants, images, categories, stock logs, promotions and coupons.
- Cart in the browser for guests, merged into the database cart after login; guest checkout.
- Checkout in a single database transaction; Post-Redirect-Get after POST.
- VietQR payment: SePay webhook with a dedup table; unpaid orders are cancelled automatically after 15 minutes.
- Delivery: trips and deliveries tables, a shipper dashboard, COD and failed-delivery handling.
- Returns and refunds requests; reviews; in-app chat (WebSocket) and notifications; AI-assisted product search (Gemini, optional).
- Shop onboarding approved by an admin; hourly automatic settlement of delivered orders into shop wallet statements.
- Security: BCrypt password hashing, CSRF filter, role filter, rate limit on login, register and API paths, security headers, parameterized SQL only.

## Tech stack

Java 17, Jakarta Servlet 6.0, JSP 3.1 with JSTL 3.0 and custom tags, Tomcat 10.1, Microsoft SQL Server (JDBC driver), Jackson, jBCrypt, JavaMail (`javax.mail` 1.6.2, SMTP), Tailwind CSS in the views, Ant through NetBeans. Libraries are under `lib/` and `web/WEB-INF/lib/`.

## Architecture summary

A servlet filter chain (exception, security headers, rate limit, encoding, logging, session restore, CSRF, auth, role) fronts controllers grouped by actor. Controllers call services, services call DAOs that hold all SQL and use a `ConnectionPool`. `@WebListener` classes run background jobs (settlement, unpaid-order cancel, batch expiry, payment reconcile). See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run locally

Requirements: JDK 17+, Apache Tomcat 10.1.x, SQL Server 2019/2022, NetBeans 21+ (Ant build).

1. In SSMS run `database/Setup_OnlineFruitShopping.sql` (creates database `OnlineFruitShopping`, tables and sample data). `database/Schema.sql` is the schema only.
2. Set the connection constants in `src/java/config/AppConfig.java` (DB host, port, name, user, password) for your machine. Use your own credentials and do not commit them.
3. Optional: Google OAuth, SMTP and Gemini settings are in the same file or, for Gemini, the `GEMINI_API_KEY` environment variable.
4. Open the project in NetBeans, Clean and Build, then Run (deploys to Tomcat). Default URL: `http://localhost:8080/Ban_Hoa_Qua_Online`.

## Project structure

```
src/java/
  config/      AppConfig (constants)
  filter/      Encoding, Csrf, Auth, Role, RateLimit, SecurityHeaders, SessionRestore, Logging, GlobalException
  servlet/     guest, auth, customer, shop, delivery, admin, api
  service/     auth, cart, catalog, chat, order, shop, system, admin
  dao/         SQL access, ConnectionPool
  listener/    background jobs
  websocket/   ChatEndpoint
  model/ tag/ util/ exception/
web/WEB-INF/   jsp, tld, web.xml
database/      Schema.sql, Setup_OnlineFruitShopping.sql
```

## Contributors (from git history)

506 commits: 421 from two accounts of the repo owner (122 and 299), 85 from four other accounts. Counts come from `git log` and do not measure effort.
