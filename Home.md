# Welcome to the `jwt-owasp-based-starter` Wiki!

##  Documentation Routing
### [Overview](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/AuthenticationService-functions-and-its-implementation)
###  [How to Configure?](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/How-to-Configure-%3F)

---

###  [AuthService](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/AuthenticationService-functions-and-its-implementation)

- **[Registration](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/Registration)**
  - DTO structure for registration
  - Sends account activation link
  - Calls `ActivationService` to generate activation code

- **[Login](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/Login)**
  - JWT creation
  - Secure cookie generation (with fingerprint)
  - Token encryption (ciphering)

- **[Logout](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/Logout)**
  - Token revocation logic
  - Cookie cleanup

---

###  [ActivationService](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/ActivationService)

- `generateActivationCode()`
- `sendActivationEmail()`
- `validateActivationCode()`
- `invalidateCode()`

---

###  [Validation Mechanism](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/Validation-mechanism)

- **`SecurityFilter`**
  - `validateToken()`
    - Check token revocation
    - Validate fingerprint match in token claims
  - `validateCookie()`
    - Check secure flags, format, expiration
    - Match decoded fingerprint with value from cookie
- If both token and cookie are valid, request proceeds to the filter chain.

---

###  [Token Ciphering](https://github.com/Aligheri/jwt-owasp-based-starter/wiki/TokenCiphering)

- Token encryption and decoding logic used in login & validation

---

> Each page explains the corresponding service, its responsibilities, and internal components with diagrams and code examples.