# TOMATO — System Design Document
**Version:** 1.0 | **Academic full-stack project**

## 1. Purpose
TOMATO is a food discovery, ordering and dining platform connecting customers, restaurants and delivery partners. The existing frontend is a single-page HTML/CSS/vanilla-JavaScript prototype. This document proposes a Java REST backend and MySQL persistence.

## 2. Objectives
- Browse/search/filter restaurants and food.
- Show menu prices, vegetarian status and availability.
- Place orders and view order progress.
- Support restaurant, delivery-partner and admin workflows in later milestones.
- Use free and open-source development tools.

## 3. Scope
First backend milestone: health, restaurant catalogue and food catalogue endpoints. Planned milestones: order creation, tracking, authentication, role-based portals, coupons, reviews, table bookings and reports.

Not included in the first milestone: real payment collection, live GPS dispatch, SMS/WhatsApp notifications, production identity verification or guaranteed free public hosting.

## 4. Technology stack
| Layer | Technology | Cost |
|---|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript | Free |
| Backend | Java 17+, Spring Boot, Spring Web, Spring Data JPA | Free/open source |
| Database | MySQL Community Server | Free/open source |
| Build | Maven | Free/open source |
| IDE | Eclipse IDE for Java Developers | Free |
| API testing | curl / Postman free tier | Free options |
| Version control | Git and GitHub Free | Free tier |

Local development is free. Cloud free tiers can sleep, impose quotas or change; unlimited permanent free hosting is not guaranteed.

## 5. Architecture
```mermaid
flowchart LR
 U[Customer / Restaurant / Rider / Admin] --> FE[Responsive TOMATO frontend]
 FE -->|REST JSON| API[Spring Boot REST API]
 API --> S[Service layer]
 S --> R[Spring Data JPA]
 R --> DB[(MySQL Community)]
 API --> V[Validation and error handling]
```
The browser calls REST endpoints for shared persistent data. localStorage may remain a temporary demo fallback; it is not secure authentication or shared storage.

## 6. Modules
1. Catalog: restaurants, categories, menu, prices and availability.
2. Customer: profile and saved addresses.
3. Cart/order: validate items, calculate totals on server and create orders transactionally.
4. Order lifecycle: PLACED → ACCEPTED → PREPARING → READY_FOR_PICKUP → PICKED_UP → DELIVERED; CANCELLED under business rules.
5. Restaurant: accept/reject orders, update preparation, manage menu.
6. Delivery: online/offline availability, assignment, pickup and delivery status.
7. Admin: users, restaurants, riders, categories, offers, orders and reports.
8. Dining: table booking requests and status.

## 7. Initial API contract
| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | Health check |
| GET | /api/restaurants | List active restaurants |
| GET | /api/restaurants/{id} | Restaurant detail |
| GET | /api/foods | List available foods |
| GET | /api/foods?restaurantId={id} | Foods for a restaurant |
| GET | /api/foods/{id} | Food detail |
| POST | /api/orders | Planned order creation |
| GET | /api/orders/{id} | Planned order detail |
| PATCH | /api/orders/{id}/status | Planned status update with role checks |

Example planned order body:
```json
{"customerName":"Demo Customer","deliveryAddress":"Sample address, Bengaluru","paymentMethod":"COD","items":[{"foodId":1,"quantity":2}]}
```
The server must load current menu prices and calculate totals; never trust browser-submitted totals.

## 8. Data model
- users: id, name, email, password_hash, role, active, created_at
- restaurants: id, name, description, address, city, phone, open, active
- categories: id, name, display_order
- foods: id, restaurant_id, category_id, name, description, price, is_vegetarian, available, image_path
- addresses: id, user_id, label, address_text, city, postal_code, is_default
- orders: id, user_id, restaurant_id, delivery_address_snapshot, payment_method, payment_status, order_status, subtotal, delivery_fee, tax, discount, total, created_at
- order_items: id, order_id, food_id, food_name_snapshot, unit_price_snapshot, quantity, line_total
- future: delivery_partners, deliveries, coupons, reviews, favorites, table_bookings, payments, audit_logs

Use foreign keys, indexes, NOT NULL constraints, DECIMAL for currency, timestamps and order-item snapshots to preserve historical prices.

## 9. Security
The starter code is educational and does not yet implement authentication/authorization. Before public deployment:
- Add Spring Security, BCrypt password hashing and JWT or secure sessions.
- Enforce CUSTOMER, RESTAURANT, DELIVERY_PARTNER and ADMIN roles on the server.
- Verify ownership of orders and addresses.
- Never trust role/user IDs supplied by the browser.
- Keep credentials and signing secrets in environment variables, never Git.
- Configure HTTPS, strict CORS, rate limiting, audit logs and safe errors.
- Never store card numbers, CVV or UPI credentials. Real payment processing requires a compliant provider.

## 10. Free development and deployment
Use JDK, Maven, Eclipse and MySQL Community locally. Back up local database with mysqldump. Local demo has no hosting cost. Optional free cloud tiers are not guaranteed and may sleep or have quotas. Mock maps, SMS, email, AI and payments in the academic version.

## 11. Milestones
1. Set up Spring Boot + MySQL; test health.
2. Implement restaurant and food APIs.
3. Connect frontend catalogue/search/filter.
4. Add cart validation and transactional order placement.
5. Add tracking and restaurant order management.
6. Add authentication, roles and delivery workflow.
7. Add reviews, coupons, table booking and admin reports.
8. Complete API, security and UI regression testing.

## 12. Testing
Unit-test totals and status transitions. Integration-test repositories and transactions. API-test invalid inputs, missing IDs, unavailable foods and invalid status changes. Security-test unauthenticated access, role boundaries and order ownership. Regression-test search, filters, cart, checkout and history.

## 13. Risks
- Free-hosting instability: keep local demo instructions.
- API/UI mismatch: version JSON contracts.
- Price tampering: calculate totals on server.
- Unauthorized portal actions: enforce role checks before enabling writes.
- Image accuracy/licensing: review assets before public/commercial use.

## 14. First milestone acceptance
- Backend starts locally with documented commands.
- /api/health returns UP.
- Restaurant and food endpoints return JSON from MySQL.
- Invalid IDs return 404.
- No credentials/secrets are committed.
