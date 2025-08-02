
# 🚀 Spring Boot API Rate Limiting (In-Memory) with Bucket4j

This project demonstrates how to apply **rate limiting** on API endpoints using **Bucket4j** with an **in-memory** implementation.

## ✅ Features

- Limits requests per IP address (e.g., 10 requests per minute)
- Returns `429 TOO MANY REQUESTS` when the limit is exceeded
- Uses `OncePerRequestFilter` for low-level request interception

---

## 🧪 Try it Out

### Step 1: Run the app
```bash
mvn spring-boot:run
```

### Step 2: Hit the endpoint more than 10 times within a minute:
```bash
curl http://localhost:8080/api/hello
```

After 10 requests, you will receive:
```json
Rate limit exceeded
```

---

## 🔍 How It Works

- `RateLimitFilter.java`: Applies Bucket4j rate limiting per IP address
- `HelloController.java`: Simple test endpoint
- `Bandwidth`: Configured for 10 tokens every 1 minute

---

## 🧠 Interview Tips

- Use in-memory only for single-instance dev/test
- For multi-node systems, use Redis with Bucket4j
- Return consistent 429 response with a helpful message

---

## 📦 Tech Stack

- Spring Boot 3
- Bucket4j (core)
