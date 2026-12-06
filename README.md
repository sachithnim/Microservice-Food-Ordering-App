# Cloud-Native Food Ordering & Delivery Platform

A food ordering and delivery platform built as **Node.js microservices**. Customers order from restaurants and pay online, restaurants manage their menus, delivery people are assigned automatically and tracked live, and everyone gets email and SMS updates. Services talk through an API gateway and **RabbitMQ**, and run with **Docker Compose** or **Kubernetes**.

> Team project, forked from [inupaUdara/Microservice-Food-Ordering-App](https://github.com/inupaUdara/Microservice-Food-Ordering-App).

---

## Architecture

```
                      React + TypeScript web client
                                   │
                         API gateway (Express)
   ┌──────────┬──────────┬─────────┼──────────┬──────────┬──────────┬──────────┐
   │          │          │         │          │          │          │          │
 users     orders    delivery    menu   notifications payments   upload   feedback
                \        /
                 RabbitMQ  (order_events exchange)
```

| Service | Folder | What it does | Port |
|---|---|---|---|
| API gateway | `server/gateway` | Routes requests to the services | 3000 |
| User service | `server/user-service` | Sign-up, sign-in (JWT, bcrypt), roles | 3001 |
| Order service | `server/order-purchasing-service` | Orders; publishes order events to RabbitMQ | 3002 |
| Delivery service | `server/delivery-service` | Assigns the nearest delivery person (Haversine distance) and streams live location over Socket.IO | 3003 |
| Restaurant menu service | `server/restaurant-menu-service` | Restaurant menus and menu items | 3004 |
| Notification service | `server/notification-service` | Email (Nodemailer) and SMS (Twilio) updates | 5001 |
| Payment service | `server/payment-service` | Card payments with Stripe Payment Intents | 5002 |
| Feedback service | `server/food-delivery-feedback` | Ratings, comments and photos for restaurants | 5003 |
| Upload service | `server/upload-service` | Image uploads to Firebase Storage | 6001 |
| RabbitMQ | – | Message broker (management UI on 15672) | 5672 |

**Events:** the order service publishes `order.created` and `order.ready_for_delivery` to the `order_events` exchange. The delivery service consumes `delivery_assignment_queue` to assign a delivery person.

**Roles in the web client:** customer, restaurant admin, delivery person and super admin.

## Tech stack

| Part | Stack |
|---|---|
| Services | Node.js, Express, Mongoose (MongoDB), JWT |
| Messaging and real time | RabbitMQ (amqplib), Socket.IO |
| Integrations | Stripe, Twilio, Nodemailer, Firebase Storage |
| Web client | React 18, TypeScript, Vite, Redux Toolkit, Tailwind CSS, Stripe Elements |
| Deployment | Docker, Docker Compose, Kubernetes |

## Running it locally

### 1. Configuration

Each service has a `.env.example` listing the settings it needs. Copy it to `.env` in the same folder and fill it in:

```bash
for f in $(find . -name ".env.example" -not -path "*/node_modules/*"); do cp -n "$f" "${f%.example}"; done
```

You'll need a MongoDB database, a Stripe account (test keys are fine), a Twilio account, an SMTP account for email, a Google Maps API key and a Firebase project.

For the upload service, download a service account key from your Firebase project (Project settings → Service accounts → Generate new private key) and save it as `server/upload-service/config/serviceAccountKey.json`, and set `storageBucket` in `server/upload-service/config/firebase.js` to your project's bucket. **Never commit the key**; it's in `.gitignore`.

### 2. Services

With Docker Compose (includes RabbitMQ):

```bash
cd server
docker compose up --build
```

Or on Kubernetes, after building the service images:

```bash
kubectl apply -f server/k8s/
kubectl apply -f server/gateway/k8s/ -f server/user-service/k8s/ -f server/order-purchasing-service/k8s/ \
  -f server/delivery-service/k8s/ -f server/restaurant-menu-service/k8s/ -f server/notification-service/k8s/ \
  -f server/payment-service/k8s/ -f server/upload-service/k8s/ -f server/food-delivery-feedback/k8s/
```

### 3. Web client

```bash
cd client/Web
npm install
npm run dev
```

Set `VITE_BASE_URL` in `client/Web/.env` to the gateway's address, for example `http://localhost:3000`.

## Team

Built by [@inupaUdara](https://github.com/inupaUdara), [@Yasindu07](https://github.com/Yasindu07) and [@sachithnim](https://github.com/sachithnim).

[@sachithnim](https://github.com/sachithnim) built the notification service (email and SMS), the payment service (Stripe) and the feedback service.
