# Module 1.3 — Web & REST Basics for Testers

**Phase:** 1 — Foundations
**Duration:** Weeks 5–6
**Prerequisite:** Module 1.2

---

## Why This Module Exists

Modern web applications have three layers: the frontend (what users see), the backend API (the logic and data access layer), and the database (where data lives). You have already learned to verify the database. Now you will learn to test the layer in between: the REST API.

Testing through the UI alone is slow and fragile. Testing through the API directly lets you verify logic faster, with more control, and without depending on the UI working correctly. It also lets you simulate edge cases that are impossible or difficult to trigger through a normal user interface.

---

## Theory

### 1. How a Web Application Works

When you open a web app and click something, here is what happens:

```
Browser (React UI)
  |
  | HTTP Request (GET /api/products)
  v
Backend Server (REST API)
  |
  | SQL Query (SELECT * FROM products)
  v
Database
  |
  | Query Result
  v
Backend Server
  |
  | HTTP Response (JSON data)
  v
Browser (renders the data)
```

Each arrow is a potential test point. Most testers only test the first step (clicking in the browser). Strong testers test every layer.

### 2. HTTP Methods

REST APIs use HTTP methods to express intent. Each method has a specific meaning that the API is expected to honor.

| Method | Meaning | Example |
|---|---|---|
| GET | Read data, no changes | GET /api/users — fetch all users |
| POST | Create a new resource | POST /api/orders — create a new order |
| PUT | Replace a resource entirely | PUT /api/users/1 — replace user #1 |
| PATCH | Update part of a resource | PATCH /api/users/1 — update user #1's email only |
| DELETE | Remove a resource | DELETE /api/products/5 — delete product #5 |

**Testing implications:**
- A GET request should never change data. If it does, that is a bug.
- A POST to create a resource should return the created resource and a 201 status.
- Sending a DELETE twice should not cause an error on the second attempt (or it should return a clear 404).

### 3. HTTP Status Codes

The server responds with a 3-digit code that tells you the outcome of your request.

| Range | Meaning | Common Examples |
|---|---|---|
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 304 Not Modified |
| 4xx | Client error (your fault) | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Unprocessable Entity |
| 5xx | Server error (their fault) | 500 Internal Server Error, 503 Service Unavailable |

**Common testing patterns:**
- Send invalid data → expect 400 or 422, not 500
- Access a protected resource without a token → expect 401
- Access a resource you don't own → expect 403
- Request something that doesn't exist → expect 404, not 200 with an empty response
- A 500 in response to user input almost always means a bug

### 4. JSON

REST APIs communicate using JSON (JavaScript Object Notation). You need to be able to read it fluently.

```json
{
  "id": 42,
  "name": "Alice",
  "email": "alice@example.com",
  "is_active": true,
  "address": null,
  "orders": [
    {
      "id": 1,
      "total": 59.99,
      "status": "paid"
    },
    {
      "id": 2,
      "total": 12.00,
      "status": "pending"
    }
  ]
}
```

Things to verify in API responses:
- Is the data correct? (match against the database)
- Are all expected fields present?
- Are data types correct? (a price should be a number, not a string)
- Is `null` handled correctly vs. a missing field vs. an empty string?
- Are arrays returning the right number of items?

### 5. What React Means for Testing

React is a JavaScript library that builds UIs as **components**. Each component manages its own **state** (data it holds). This creates specific behaviors a tester must understand:

**Asynchronous rendering:** When you click something, the UI might update before the API call is complete, or vice versa. Test both the loading state and the final state.

```
User clicks "Place Order"
  → Button shows "Processing..." (loading state)
  → API call goes out
  → Response comes back
  → Button shows "Order Placed" (success state)
  → Error shows if the call failed (error state)
```

Always test all three states: loading, success, and error.

**Stale state:** React sometimes shows old data if the component hasn't re-fetched. After updating data, verify the UI reflects the update — not just that the API returned success.

**Client-side validation:** React forms often validate input before sending it to the API. This is a separate test layer from API validation. Both should be tested independently:
1. Does the UI prevent clearly invalid input?
2. If you bypass the UI and hit the API directly with invalid input, does the API also reject it?

Both must work. The API should never trust the UI to have already validated the input.

### 6. Browser DevTools — Your Testing Cockpit

Open DevTools with `F12` or `Cmd+Option+I`. These are the tabs you will use most:

**Network Tab:**
- Shows every HTTP request the browser makes
- Click any request to see its method, URL, headers, request body, response status, and response body
- Filter by "Fetch/XHR" to see only API calls
- Use this to compare what the UI sent vs. what you expected

**Console Tab:**
- Shows JavaScript errors in the frontend
- Any `console.error` or uncaught exception appears here
- After any user action, check the console for silent errors

**Application Tab:**
- Local Storage and Session Storage (where the app stores tokens and cached data)
- Cookies (authentication cookies)
- Useful for testing "what happens if I delete the auth token mid-session?"

---

## Exercises

You will need:
- The practice application running locally
- Postman or Bruno installed (free API clients)
- Browser DevTools open

### Exercise 1.3.A — Reading API Calls in DevTools

Open the practice app in your browser with DevTools open on the Network tab, filtered to Fetch/XHR.

Perform each of the following actions and record what you observe:

1. Load the home page / product listing
2. Search or filter products
3. Add a product to the cart
4. Log in with a valid account
5. Attempt to log in with a wrong password
6. View your order history

For each action, fill in the table:

```
| Action | HTTP Method | URL | Status Code | Key data in request | Key data in response |
|---|---|---|---|---|---|
| Load products | GET | /api/products | 200 | (none) | array of 20 products |
...
```

**What to notice:** Does every status code make sense? Is sensitive data (passwords, tokens) visible in requests? What happens in the Console tab when the login fails?

---

### Exercise 1.3.B — Postman Collection

Build a Postman (or Bruno) collection for the practice app API. The collection must include:

**Authentication**
- POST /api/auth/login with valid credentials
- POST /api/auth/login with invalid credentials (wrong password)
- POST /api/auth/login with missing fields

**Users**
- GET current user profile (authenticated)
- PATCH update user email
- GET user profile without authentication token

**Products**
- GET all products
- GET single product by ID
- GET a product ID that does not exist

**Orders**
- POST create a new order (valid)
- POST create an order with an invalid product ID
- POST create an order with a negative quantity
- GET order history for current user
- PATCH cancel an order
- PATCH cancel an order that is already completed (should this be allowed?)

For each request, add:
- The expected status code as a Postman test assertion
- A note on what you are specifically verifying

**Submit:** Export your collection as a JSON file and include it with your hand-in.

---

### Exercise 1.3.C — Breaking the API

The UI validates your input before sending it to the API. Your job is to bypass the UI and send requests directly via Postman that the UI would normally prevent.

For each scenario, attempt it via Postman and record what actually happens:

1. Create an order with a quantity of 0
2. Create an order with a quantity of -1
3. Create an order with a quantity of 9999999
4. Create an order with a missing required field (e.g., no product ID)
5. Update your email to an invalid format (e.g., `notanemail`)
6. Update your email to an email that already belongs to another user
7. Access another user's order by changing the order ID in the URL
8. Send a request with a malformed JSON body (missing closing bracket)
9. Send a request with an expired or fake authentication token
10. Send a very long string (500+ characters) in a text field

**For each scenario, record:**
- What status code did you receive?
- What was in the response body?
- Is this the correct behavior? If not, why not?
- Does the database reflect any unexpected change?

---

### Exercise 1.3.D — The Three-Layer Verification

Pick one significant user action (creating an order is ideal). Verify it across all three layers:

**Layer 1 — UI**
What does the user see before, during, and after the action?
- What does the loading state look like?
- What does success look like?
- Trigger an error (e.g., remove your network connection mid-request) — what does the error state look like?

**Layer 2 — API**
Using DevTools, capture:
- The exact request sent (method, URL, headers, body)
- The exact response received (status, body)
- The response time

**Layer 3 — Database**
Write the SQL query that verifies the correct data was written to the database. Run it before and after the action.

**Deliverable:** A written report combining all three layers for the same action, showing they are consistent with each other.

---

## Hand-In Deliverable

**File name:** `handin_1_3_[yourname].md`
**Also submit:** Your exported Postman/Bruno collection as `handin_1_3_[yourname]_collection.json`

Include all 4 exercises. For Exercise C, clearly mark which scenarios you consider bugs and why.

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Are you using DevTools fluently to intercept and read API traffic?
- Are your Postman requests well-organized and include meaningful assertions?
- In Exercise C, are you thinking creatively about how to break the API?
- Does your three-layer verification in Exercise D tell a coherent story?

---

## Tools Reference

### Postman Basics

```
Create collection → New Collection → name it
Add request → Add Request → set method, URL, body
Add test assertion → Tests tab → pm.test("status is 200", () => {
  pm.response.to.have.status(200);
});
Use environment variables → {{base_url}}, {{auth_token}}
```

### Common Test Assertions in Postman

```javascript
// Status code
pm.test("Status is 200", () => pm.response.to.have.status(200));

// Response has a field
pm.test("Response has id", () => {
    const json = pm.response.json();
    pm.expect(json.id).to.exist;
});

// Field value
pm.test("Status is paid", () => {
    pm.expect(pm.response.json().status).to.equal("paid");
});

// Array has items
pm.test("Returns products", () => {
    pm.expect(pm.response.json()).to.be.an("array").that.is.not.empty;
});
```

---

## Up Next

[Phase 2 — Core Testing Skills](../phase2/README.md)

You now have the three technical foundations: QA mindset, database verification, and API testing. Phase 2 is where you learn to apply them systematically through the major testing disciplines.
