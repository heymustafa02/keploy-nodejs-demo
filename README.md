# Keploy Integration – Assignment Submission

This repository contains my submission for the Keploy DevRel Assignment.
I integrated Keploy into a Node.js JWT app, generated real testcases & mocks, and demonstrated full test replay.

## Project Chosen

I integrated Keploy into the official Node.js JWT Authentication demo application.

The app uses:

- Node.js
- Express
- Sequelize
- PostgreSQL
- Docker
- Keploy OSS

## What I Did (Step-by-step)

### 1. Set up the project

Cloned the Node.js JWT demo project and started PostgreSQL using Docker.

```bash
docker network create keploy-network
docker compose up -d

```

### 2. Installed Keploy on WSL

```bash
curl --silent --location "<https://keploy.io/install.sh>" | sudo bash

```

Verified:

```bash
keploy -v

```

### 3. Started Keploy in record mode

```bash
sudo -E env "PATH=$PATH" keploy record -c 'node app.js'

```

This allowed Keploy to intercept:

- incoming HTTP requests
- outgoing DB queries
- responses
- timestamps, headers, behavior

## **4. Generated Testcases (Actual Steps I Performed)**

In a **new terminal**, I executed real curl API calls:

---

### ✔ **User Signup**

```bash
curl --location 'http://localhost:8080/api/auth/signup' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "user1",
    "email": "user1@keploy.io",
    "password": "1234"
  }'

```

**Output**

```
{"message":"User was registered successfully!"}

```

---

### ✔ **Admin Signup**

```bash
curl --location 'http://localhost:8080/api/auth/signup' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "admin",
    "email": "admin@keploy.io",
    "password": "admin123"
  }'

```

**Output**

```
{"message":"User was registered successfully!"}

```

---

### **User Login**

```bash
curl --location 'http://localhost:8080/api/auth/signin' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "user1",
    "password": "1234"
  }'

```

This returned a **JWT access token**, example:

```
{
 "id":1,
 "username":"user1",
 "email":"user1@keploy.io",
 "roles":["ROLE_USER"],
 "accessToken":"<long JWT token>"
}

```

---

 Access Protected Route (with token)

```bash
curl --location 'http://localhost:8080/api/test/user' \
  --header "x-access-token: <JWT_TOKEN>"

```

Initially returned:

```
{"message":"Unauthorized!"}

```

After re-login (fresh token), it returned:

```
User Content.

```

---

### Keploy Generated:

```
keploy/test-set-1/tests/
keploy/test-set-1/mocks.yaml

```

A total of **8 testcases** were captured.

---

## **5. Stopping Record Mode**

Once all APIs were tested, I stopped the process using:

```
CTRL + C

```

Keploy printed:

```
🟠 Keploy has captured test cases...

```

All testcases + mocks were saved successfully.

## 6. Replayed tests

```bash
sudo -E env "PATH=$PATH" keploy test -c 'node app.js' --delay 10

```

Keploy simulated the same traffic and compared responses.

### Test Results

Out of **8 tests**:

- **5 Passed**
- **3 Failed** (expected behavior)

Some tests failed because:

- JWT tokens **expire**, so replayed tests had invalid tokens
- ETag, Date, Content-Length headers are dynamic

## What Keploy Does (My Understanding)

### During Traffic Capture

Keploy:

- Attaches kernel-level eBPF probes
- Records every incoming request (URL, method, body, headers)
- Records DB queries made inside the request
- Stores the original response
- Converts all of this into testcases + mocks

### Testcases

Each testcase contains:

- Expected request
- Expected response
- Noise fields
- Assertions

### Mocks

Mocks contain:

- Database interactions
- Query parameters
- Return values
- No need to connect to real DB during replay

### During Replay

Keploy:

- Spins up the app
- Replays the exact same HTTP calls
- Injects mocks instead of real DB queries
- Compares new output vs recorded output
- Produces a detailed test report

## Folder Structure (after Keploy integration)

```
keploy/
│
├── reports/
│    └── test-run-0/
├── test-set-0/
│    └── tests/
│
├── test-set-1/
│    ├── tests/
│    └── mocks.yaml

```

## How To Run

### Start DB

```bash
docker compose up -d

```

### Record tests

```bash
sudo keploy record -c 'node app.js'

```

### Replay tests

```bash
sudo keploy test -c 'node app.js' --delay 10

```

## Final Notes

This assignment helped me understand:

- How eBPF-based API test generation works
- How Keploy captures external dependencies
- How mocks allow deterministic test replay
- How to debug failing testcases
- How noise fields and dynamic headers affect test matching

