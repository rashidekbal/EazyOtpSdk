# EazyOtp

A lightweight, free Node.js SDK for sending and verifying 6-digit email OTPs (One-Time Passwords) through the EazyOtp microservice.

**Official Website & API Key Portal:** [https://eazy-otp-official.vercel.app/](https://eazy-otp-official.vercel.app/)
**Full Online SDK Guide:** [https://eazy-otp-official.vercel.app/#sdk-guide](https://eazy-otp-official.vercel.app/#sdk-guide)

---

## Table of Contents

- [Requirements & Installation](#requirements--installation)
- [Getting an API Key](#getting-an-api-key)
- [Quick Start](#quick-start)
- [Module Compatibility (ESM & CommonJS)](#module-compatibility-esm--commonjs)
- [API Reference](#api-reference)
  - [`sendOtp(email, company, apiKey)`](#sendotpemail-company-apikey)
  - [`verifyOtp(email, otp, apiKey)`](#verifyotpemail-otp-apikey)
- [Error Codes & Return Matrix](#error-codes--return-matrix)
  - [Client-Side Validation Rejections](#client-side-validation-rejections)
  - [Server HTTP Status Codes & Payloads](#server-http-status-codes--payloads)
  - [Important `verifyOtp` Edge Cases](#important-verifyotp-edge-cases)
- [Production-Ready Error Handling Pattern](#production-ready-error-handling-pattern)
- [Backend Integration Example (Express.js)](#backend-integration-example-expressjs)
- [Underlying HTTP Endpoints](#underlying-http-endpoints)
- [Service Behavior & Operational Limits](#service-behavior--operational-limits)
- [Implementation Checklist](#implementation-checklist)
- [Troubleshooting](#troubleshooting)
- [License & Author](#license--author)

---

## Requirements & Installation

- **Runtime:** Node.js (server-side only — never expose your API key in frontend code)
- **Module format:** ES Modules (`"type": "module"`)
- **Current version:** `2.5.0`

```bash
npm install eazyotp
```

---

## Getting an API Key

1. Visit [https://eazy-otp-official.vercel.app/#request-key](https://eazy-otp-official.vercel.app/#request-key).
2. Verify your developer email address with the 6-digit OTP sent to your inbox.
   - The verification step returns a short-lived token valid for **5 minutes**.
3. Enter your organization or project name to generate your UUID v4 API key, which is emailed to you.
4. Store the key in a server-side environment variable:

```env
EAZY_OTP_API_KEY=your-api-key-here
```

> **Important:** Only **one API key** is active per email address. Generating a new key for the same email immediately deletes the previous key, and any services using the old key will start receiving `403` errors.

---

## Quick Start

```javascript
import { sendOtp, verifyOtp } from "eazyotp";

const API_KEY = process.env.EAZY_OTP_API_KEY;

async function runOtpFlow(email, userEnteredOtp) {
  // 1. Send a 6-digit OTP email
  const sendResult = await sendOtp(email, "My Awesome App", API_KEY);
  // sendResult => { status: 200, message: "success" }
  console.log("OTP dispatched:", sendResult);

  // 2. Verify the code entered by the user (must be a number)
  const isVerified = await verifyOtp(email, Number(userEnteredOtp), API_KEY);
  // isVerified => true (valid) or false (wrong, expired, or already used)
  if (isVerified) {
    console.log("OTP verified successfully.");
  } else {
    console.log("OTP is invalid, expired, or already used.");
  }
}
```

### Using Promises (`.then` / `.catch`)

```javascript
import { sendOtp } from "eazyotp";

sendOtp("user@example.com", "My Awesome App", process.env.EAZY_OTP_API_KEY)
  .then((response) => {
    console.log("Status:", response.status); // 200 (number)
    console.log("Message:", response.message); // "success"
  })
  .catch((error) => {
    console.error("Failed to send OTP:", error);
  });
```

---

## Module Compatibility (ESM & CommonJS)

`eazyotp` is published as an **ES Module** (`"type": "module"`).

- **ESM projects** (recommended):
  ```javascript
  import { sendOtp, verifyOtp } from "eazyotp";
  ```
- **CommonJS projects** (where `require("eazyotp")` is not supported):
  Use dynamic `import()` inside an `async` function:
  ```javascript
  async function loadSdk() {
    const { sendOtp, verifyOtp } = await import("eazyotp");
    return { sendOtp, verifyOtp };
  }
  ```

### TypeScript Note

The compiled declaration files (`dist/send-otp.d.ts` and `dist/verify-otp.d.ts`) currently type both functions as returning `Promise<unknown>`:

```ts
function sendOtp(email: string, company: string, apiKey: string): Promise<unknown>;
function verifyOtp(email: string, otp: number, apiKey: string): Promise<unknown>;
```

Note also that `package.json` does not currently declare a `"types"` field. If your TypeScript project uses strict mode, you can narrow or type the resolved values in your wrapper:

```ts
type SendOtpResponse = {
  status: number;
  message: string;
};

const res = (await sendOtp(email, company, apiKey)) as SendOtpResponse;
const verified = (await verifyOtp(email, otp, apiKey)) as boolean;
```

---

## API Reference

### `sendOtp(email, company, apiKey)`

Validates inputs locally, requests the microservice to generate a 6-digit OTP (`100000`–`999999`), hashes it with `bcrypt` (12 salt rounds), stores it with a timestamp, sends the HTML email, and deletes any previous unused OTP for that email.

#### Parameters

| Parameter | Type     | Required | Validation / Rules                                                                 |
| :-------- | :------- | :------- | :--------------------------------------------------------------------------------- |
| `email`   | `string` | Yes      | Must be truthy and match `/^[^@\s]+@[^@\s]+\.[^@\s]+$/`.                           |
| `company` | `string` | Yes      | Must be truthy. Displayed in the email heading and body (e.g., `"My Awesome App"`).  |
| `apiKey`  | `string` | Yes      | Must be truthy. Active EazyOtp API key sent via query string `?apiKey=<apiKey>`.   |

#### Expected Return Value (Resolved)

Resolves with the server JSON response object:

```json
{
  "status": 200,
  "message": "success"
}
```

> **Note:** `status` is a **number** (`200`), not a string (`"200"`).

#### Rejection Behavior

- Rejects with a plain **string** (`"invalid parameters"` or `"invalid email"`) if client-side validation fails. No network request is made.
- Rejects with an **`AxiosError`** if the server returns any non-2xx status (`400`, `403`, `500`) or if a network/timeout error occurs.

---

### `verifyOtp(email, otp, apiKey)`

Validates inputs locally and verifies the provided OTP against the active `bcrypt` hash stored for `email` within the **5-minute** validity window. On a successful match, the OTP record is deleted immediately so it cannot be reused.

#### Parameters

| Parameter | Type     | Required | Validation / Rules                                                                              |
| :-------- | :------- | :------- | :---------------------------------------------------------------------------------------------- |
| `email`   | `string` | Yes      | Must be truthy and match `/^[^@\s]+@[^@\s]+\.[^@\s]+$/`.                                        |
| `otp`     | `number` | Yes      | Must be truthy (cannot be `0`, `NaN`, `null`, `undefined`, or `""`). 6-digit integer expected.  |
| `apiKey`  | `string` | Yes      | Must be truthy. Active EazyOtp API key sent via query string `?apiKey=<apiKey>`.                |

> **Tip:** Always pass a numeric value (e.g., `Number(req.body.otp)`). Avoid `parseInt("12a345", 10)` which silently strips non-digits — validate `/^\d{6}$/.test(rawOtp)` before converting to `Number`.

#### Expected Return Value (Resolved)

| Outcome                                | Resolved Value | Notes                                                                            |
| :------------------------------------- | :------------- | :------------------------------------------------------------------------------- |
| OTP matches and is within 5 minutes    | `true`         | Server responds `200 { status: 200, message: true }`; SDK returns boolean `true`. Record is deleted (single-use). |
| Wrong OTP                              | `false`        | Server responds `401 { status: 401, message: false }`; SDK catches and returns `false`. |
| Expired OTP (older than 5 minutes)     | `false`        | Server responds `401`; SDK catches and returns `false`.                          |
| No OTP requested or already verified   | `false`        | Server responds `401`; SDK catches and returns `false`.                          |
| Server returns `400` or `500`          | `false`        | See [Important `verifyOtp` Edge Cases](#important-verifyotp-edge-cases) below.   |

#### Rejection Behavior

- Rejects with a plain **string** (`"invalid parameters"` or `"invalid email"`) if client-side validation fails.
- Rejects with an **`AxiosError`** when the server returns HTTP **`403`** (missing, invalid, or suspended API key).
- Rejects with a **`TypeError`** if a network/connection failure occurs where `error.response` is `undefined`.

---

## Error Codes & Return Matrix

### Client-Side Validation Rejections

Both `sendOtp` and `verifyOtp` run the same two checks before making any HTTP call. Note that rejections are plain strings, **not** `Error` instances.

| Condition | Rejected Value (Type) | `sendOtp` | `verifyOtp` |
| :-------- | :-------------------- | :-------- | :---------- |
| Any argument is falsy (`!email \|\| !company/otp \|\| !apiKey`) | `"invalid parameters"` (`string`) | Rejects | Rejects |
| `email` fails `/^[^@\s]+@[^@\s]+\.[^@\s]+$/` | `"invalid email"` (`string`) | Rejects | Rejects |

### Server HTTP Status Codes & Payloads

All server responses follow the `ApiResponse` JSON format:

```json
{
  "status": 200,
  "message": "..."
}
```

| HTTP Status | Endpoint | Exact Response Body (`message`) | Cause | `sendOtp` Behavior | `verifyOtp` Behavior |
| :---------- | :------- | :-------------------------------- | :---- | :----------------- | :------------------- |
| `200` | `sendOtp` | `"success"` | OTP generated, hashed, emailed, and saved (previous OTP deleted). | Resolves `{ status: 200, message: "success" }` | N/A |
| `200` | `verify` | `true` | OTP matched within 5 min; record deleted. | N/A | Resolves `true` |
| `400` | `sendOtp` | `"please provide a valid email"` | Missing `email` field in request body (middleware). | Rejects `AxiosError` | N/A |
| `400` | `sendOtp` | `"please check if the email is valid or company name is valid"` | Invalid `email` format or missing `company` (controller). | Rejects `AxiosError` | N/A |
| `400` | `verify` | `"please provide valid email and otp"` | Missing `email` or `otp` in request body. | N/A | Resolves `false`* |
| `401` | `verify` | `false` | Wrong OTP, expired (> 5 min), already used, or never sent. | N/A | Resolves `false` |
| `403` | Both | `"please provide a api key"` | Missing `apiKey` query parameter. | Rejects `AxiosError` | Rejects `AxiosError` |
| `403` | Both | `"please provide a valid api key"` | `apiKey` does not exist in the database. | Rejects `AxiosError` | Rejects `AxiosError` |
| `403` | Both | `"api key suspended"` | `apiKey` exists but `active` is `false`. | Rejects `AxiosError` | Rejects `AxiosError` |
| `500` | `sendOtp` | `"Oops something went wrong..."` | Controller error (e.g., SMTP email delivery or DB failure). | Rejects `AxiosError` | N/A |
| `500` | Both | `"something went wrong"` / `"something went wrong ...."` | Unexpected middleware, DB, or verification error. | Rejects `AxiosError` | Resolves `false`* |

### Important `verifyOtp` Edge Cases

In `eazyotp@2.5.0`, `verifyOtp` handles caught errors like this:

```javascript
catch (error) {
  if (error.response.status == 403) return reject(error);
  return resolve(false);
}
```

Keep two consequences in mind when implementing:

1. **\*Server `400` and `500` errors resolve to `false` in `verifyOtp`** instead of rejecting. Always validate `email` and a 6-digit `otp` on your own backend before calling `verifyOtp`, so you do not mistake a `500` server error for a wrong OTP.
2. **Network failures without a response throw a `TypeError`:** If DNS fails, the server is unreachable, or the request times out, `error.response` is `undefined`, so reading `error.response.status` rejects with a `TypeError`. Always handle non-string, non-`AxiosError` rejections in your `catch` block.

---

## Production-Ready Error Handling Pattern

Wrap the SDK in a small helper module in your backend so your route handlers only ever deal with clean, predictable error codes:

```javascript
import { sendOtp, verifyOtp } from "eazyotp";

const API_KEY = process.env.EAZY_OTP_API_KEY;

function normalizeSdkError(error) {
  // 1. Pre-flight validation rejections are plain strings
  if (typeof error === "string") {
    return {
      type: "VALIDATION_ERROR",
      status: 400,
      message: error, // "invalid parameters" | "invalid email"
    };
  }

  // 2. Server HTTP errors (AxiosError with response)
  const status = error?.response?.status;
  const serverMessage = error?.response?.data?.message;

  if (status === 403) {
    return {
      type: "API_KEY_ERROR",
      status: 403,
      message: serverMessage || "API key missing, invalid, or suspended",
    };
  }

  if (status === 400) {
    return {
      type: "BAD_REQUEST",
      status: 400,
      message: serverMessage || "Invalid request parameters",
    };
  }

  if (status && status >= 500) {
    return {
      type: "SERVER_ERROR",
      status,
      message: serverMessage || "OTP service encountered an internal error",
    };
  }

  // 3. Network failure, timeout, or TypeError from missing error.response
  return {
    type: "NETWORK_ERROR",
    status: 503,
    message: error?.message || "Unable to reach the OTP service",
  };
}

export async function requestEmailOtp(email, company) {
  try {
    const data = await sendOtp(email, company, API_KEY);
    return { ok: true, data };
  } catch (error) {
    return { ok: false, error: normalizeSdkError(error) };
  }
}

export async function checkEmailOtp(email, rawOtp) {
  const otpString = String(rawOtp ?? "").trim();
  if (!/^\d{6}$/.test(otpString)) {
    return {
      ok: false,
      error: { type: "VALIDATION_ERROR", status: 400, message: "OTP must be a 6-digit number" },
    };
  }

  try {
    const verified = await verifyOtp(email, Number(otpString), API_KEY);
    return { ok: true, verified: Boolean(verified) };
  } catch (error) {
    return { ok: false, error: normalizeSdkError(error) };
  }
}
```

---

## Backend Integration Example (Express.js)

```javascript
import express from "express";
import { requestEmailOtp, checkEmailOtp } from "./otpHelper.js";

const app = express();
app.use(express.json());

app.post("/auth/send-otp", async (req, res) => {
  const { email } = req.body;
  const result = await requestEmailOtp(email, "My Awesome App");

  if (!result.ok) {
    // Do not leak API key error details to end users
    const clientStatus = result.error.type === "VALIDATION_ERROR" ? 400 : 502;
    console.error("OTP send failed:", result.error);
    return res.status(clientStatus).json({
      success: false,
      message:
        result.error.type === "VALIDATION_ERROR"
          ? result.error.message
          : "Unable to send verification code right now.",
    });
  }

  return res.status(200).json({ success: true, message: "OTP sent to email." });
});

app.post("/auth/verify-otp", async (req, res) => {
  const { email, otp } = req.body;
  const result = await checkEmailOtp(email, otp);

  if (!result.ok) {
    const clientStatus = result.error.type === "VALIDATION_ERROR" ? 400 : 502;
    console.error("OTP verify failed:", result.error);
    return res.status(clientStatus).json({
      success: false,
      message:
        result.error.type === "VALIDATION_ERROR"
          ? result.error.message
          : "Unable to verify code right now.",
    });
  }

  if (!result.verified) {
    return res.status(401).json({
      success: false,
      message: "Invalid or expired OTP.",
    });
  }

  // Proceed with sign-in / session creation / email verification flag
  return res.status(200).json({ success: true, message: "Email verified." });
});
```

---

## Underlying HTTP Endpoints

If you are debugging requests or integrating from a non-Node.js backend, the SDK calls these endpoints directly:

- **Base URL:** `https://otpservice-one.vercel.app/api/v1/`
- **Send OTP:** `POST /api/v1/otp/sendOtp/?apiKey=<YOUR_API_KEY>`
  - Body: `{ "email": "user@example.com", "company": "My Awesome App" }`
- **Verify OTP:** `POST /api/v1/otp/verify?apiKey=<YOUR_API_KEY>`
  - Body: `{ "email": "user@example.com", "otp": 123456 }`
- **Max JSON request body size:** `16kb`

---

## Service Behavior & Operational Limits

| Feature / Limit | Behavior |
| :-------------- | :------- |
| **OTP Format** | 6-digit numeric integer (`100000`–`999999`). |
| **Validity Window (TTL)** | **5 minutes** (`300000` ms) from the time the OTP is created. |
| **Single-Use** | Successful verification deletes the OTP record immediately. Calling `verifyOtp` again with the same code returns `false`. |
| **Resend / Regeneration** | Calling `sendOtp` again for the same email deletes all previous OTP records for that email. Only the newest code works. |
| **Storage Security** | OTPs are hashed with `bcrypt` (12 salt rounds) before being saved to MongoDB. Plaintext OTPs are never persisted. |
| **Email Format** | Subject: `OTP VERIFICATION`. Heading: `<company> OTP Verification`. States the 5-minute expiry. |
| **API Key Scope** | One active API key per developer email address. Regenerating deletes the previous key. |
| **Rate Limiting** | **Not enforced by the microservice.** Add resend cooldowns and verification attempt limits in your own backend. |
| **CORS & Security** | The API allows requests from any origin (`*`). Keep your API key strictly on your backend server. |
| **Timeout / Latency** | Sending an OTP waits on `bcrypt` hashing + SMTP delivery + database write, so expect slightly higher latency than standard JSON endpoints. |

---

## Implementation Checklist

Before shipping to production:

- [ ] Store `EAZY_OTP_API_KEY` in environment variables; never commit it or expose it to browser/mobile bundles.
- [ ] Validate `email` and `/^\d{6}$/` OTP format on your backend before calling `verifyOtp`.
- [ ] Convert OTP input to a `number` (`Number(otpString)`), not a raw string.
- [ ] Add rate limiting / resend cooldown (e.g., 30–60 seconds between `sendOtp` calls per email/IP).
- [ ] Add max verification attempts per OTP (e.g., 5 attempts before requiring a resend) to prevent brute-forcing.
- [ ] Check `typeof error === "string"` AND use optional chaining (`error?.response?.status`) in your `catch` blocks.
- [ ] Log `403` errors as server configuration alerts (missing, replaced, or suspended API key), not user mistakes.
- [ ] Remember that `verifyOtp` returns `false` on wrong, expired, and already-used codes — show a generic `"Invalid or expired OTP"` message.
- [ ] Advise users to check their spam/junk folder if the email does not arrive immediately.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :------ | :----------- | :-- |
| Rejects immediately with `"invalid parameters"` | An argument is empty, `undefined`, `null`, or `otp` is `0` / `NaN`. | Verify all three arguments are present and `otp` is a valid non-zero number. |
| Rejects immediately with `"invalid email"` | Whitespace or malformed email string. | Trim the email (`email.trim()`) and ensure it matches `user@domain.tld`. |
| `403` `"please provide a api key"` | Env var is undefined or empty. | Confirm `process.env.EAZY_OTP_API_KEY` is loaded before calling the SDK. |
| `403` `"please provide a valid api key"` | Wrong key, typo, or a newer key was generated for the same email. | Check the latest API key email; regenerating replaces the old key. |
| `403` `"api key suspended"` | Your key's `active` flag is `false`. | Contact the service maintainer or check your key status. |
| `verifyOtp` always returns `false` | Code expired (> 5 min), user resent a newer OTP (old one deleted), already verified once, or server returned `400`/`500`. | Confirm user is entering the latest code within 5 minutes and passing a 6-digit `number`. |
| `TypeError` reading `status` in `verifyOtp` | Network failure, DNS issue, or timeout (`error.response` is `undefined`). | Wrap with `normalizeSdkError` above and verify internet/firewall access to `otpservice-one.vercel.app`. |
| `ERR_REQUIRE_ESM` in Node.js | Importing with `require("eazyotp")` in a CommonJS file. | Switch to ESM (`import`) or use dynamic `await import("eazyotp")`. |

---

## License & Author

- **License:** [ISC](https://choosealicense.com/licenses/isc/)
- **Author:** Rasid Ekbal
