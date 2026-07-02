I have a thorough picture now. Here's my review.

  ---
  Security & Code-Quality Review — UNDOK

  I audited both undok-back (Spring Boot 3.1) and undok-front (Angular 21), focusing on auth, crypto, access control, and general code health. There is one issue that stands out as
  urgent, so I'll lead with it.

  🔴 Critical

  1. Method-level security is never enabled → @PreAuthorize is silently ignored

  Every role restriction in the app is expressed with @PreAuthorize("hasRole('ADMIN')") / hasRole('USER') on the API interfaces (e.g. UserApi.java:41 set-admin, create-user, lock;
  SecondFactorApi). But nowhere in the codebase is @EnableMethodSecurity (or @EnableGlobalMethodSecurity) present — I grepped all of src/main. In Spring Security 6 (Boot 3.x) method
  security is off by default, so all of those annotations are inert. The only real gate is SecurityConfig.java:77: anyRequest().authenticated().

  Concrete consequences — any logged-in user can:
  - Self-promote to admin: POST /service/users/set-admin/{userId} has no effective guard.
  - Create users, lock/unlock other users, resend confirmations.
  - Bypass 2FA entirely. Login step 1 (AuthController.authenticateUser) returns a real bearer token (the "second-factor JWT") to the client. Because every business endpoint only requires
  authenticated, that token already unlocks the whole API — the emailed 2FA code (SecondFactorApi, gated only by the ignored @PreAuthorize) can be skipped.

  Fix: add @EnableMethodSecurity to a @Configuration class. Then actually test that admin endpoints reject normal users — this has likely been broken silently. This one change is the
  difference between "roles enforced" and "roles decorative."

  2. Committed production secrets

  application.properties (the prod default) contains live-looking secrets in source control:
  - service.b.org.app.jwtSecret=Pfm49mU!#xat6jXVfRRRD9 — the JWT signing key. Anyone with the repo can forge tokens for any user/role.
  - undok.secretKey=21!3Uze945as23Df — the AES key that encrypts all client PII at rest. Committing it defeats the field-level encryption entirely.

  These must be rotated and moved to environment variables / a secrets manager, and the file scrubbed. (application-dev.properties also ships dev123, which is lower-stakes but same
  pattern.)

  3. Password-reset lets you reset another user's password

  In UserServiceImpl.resetPassword (line 108): the token is validated against the email from the URL path (checkIfResetTokenExpired(base64Token, email)), but the new password is applied
  to the user looked up from the form body (userRepo.findByEmail(...passwordResetForm.getEmail()), line 111). These two emails are never checked to be equal. A user holding a valid reset
  token for their own account can set the password of any other account by putting the victim's (URL-encoded) email in the request body. Bind the reset strictly to the single token→user
  the token was issued for, and ignore the body-supplied email. Also: the reset token is never invalidated after use, so it stays replayable for the full 2-hour window.

  🟠 High

  4. AES in ECB mode, shared mutable Cipher

  AttributeEncryptor uses Cipher.getInstance("AES"), which resolves to AES/ECB/PKCS5Padding:
  - ECB is deterministic — identical plaintexts produce identical ciphertext. For encrypted PII columns (names, SV-numbers, emails) an attacker with DB access can detect equal values, and
  the encrypted email is stable enough to appear in reset URLs. Use AES/GCM (or at least CBC) with a per-record random IV stored alongside the ciphertext.
  - The Cipher and Key are shared instance fields reused across requests (cipher.init(...) then doFinal(...)). Cipher is not thread-safe; concurrent encrypt/decrypt calls can interleave
  and corrupt data or throw. Create the Cipher per operation (they're cheap) or use a ThreadLocal.
  - The genKey/PBKDF2 code (lines 79-84) is dead — the derived key is never used; the raw 16-byte string is the key.

  5. Weak randomness for 2FA tokens

  AuthServiceImpl.generateSecondFactorToken (line 198) uses new java.util.Random() — a predictable LCG, not cryptographically secure — to build a 10-char code that's the entire second
  factor. Use java.security.SecureRandom.

  6. Path traversal in file download

  DownloadService.download(filename) (Paths.get(filesPath).resolve(filename)) and CsvService.getBackupCsv(fileName) (Paths.get(CSV_DIR + fileName)) take the filename straight from the
  request with no normalization. A value like ../../../etc/passwd escapes the intended directory, letting any authenticated user read arbitrary files. Normalize and assert the resolved
  path stays under the base directory (resolved.normalize().startsWith(base)), and reject path separators.

  7. JWT weaknesses

  - The HS512-signed token uses a ~22-char secret — far short of the 512-bit key the algorithm expects; brute-forceable offline.
  - JwtProvider.validateJwtToken parses the token twice and builds a LocalDateTime that's never used (lines 74-78). More importantly the validate/parse split means signature and expiry
  handling is scattered; consider a single parse.

  🟡 Medium / correctness

  - assert for control flow: UserServiceImpl.setAdmin/lockUser, AuthServiceImpl.resendConfirmationToken use assert user != null. JVM assertions are disabled by default in production, so
  instead of a handled error you get a raw NPE. Use explicit checks/exceptions.
  - lockUser mutates a Set while iterating it (for (Role role : roleSet) { roleSet.remove(role); }, lines 214-224) → ConcurrentModificationException. Use roleSet.clear().
  - Deprecated userRepo.getOne() (getById, changePw) returns a lazy proxy and throws lazy-init exceptions outside a session; use findById.
  - Reset-token lookup NPEs on unknown token (checkIfResetTokenExpired calls prt.getExpiryDate() with no null check) → 500 instead of a clean "invalid token".
  - Empty CORS origin default: base application.properties has undok.origin= (empty) with allowedHeaders("*"). Presumably overridden per-profile, but the empty default is a footgun.

  🟡 Frontend

  - JWT in localStorage (authentication.service.ts, jwt.interceptor.ts) is readable by any XSS. Given the app renders user content via pipes, prefer httpOnly cookies or at least keep the
  attack surface small. Angular's default sanitization covers linkify/highlight/[innerHTML] today, but new-line.pipe emitting raw <br> into innerHTML relies entirely on that — don't ever
  wrap it in bypassSecurityTrustHtml.
  - AuthGuard only checks presence of currentUser in localStorage — no expiry, no role check, trivially forgeable client-side. Admin routes have no route-level role guard at all; they
  rely on the backend, which (per finding #1) currently doesn't enforce roles either. Fix #1 first, then add role guards for UX.
  - Hardcoded env string in error.interceptor.ts: the 401 branch compares against the literal http://localhost:8080/service/auth/login, so the "wrong username or password" message
  silently breaks in prod/staging.
  - Numerous console.log of error objects (error.interceptor.ts, others) leak details to the browser console — remove for prod.

  🧹 Cleanliness / professionalism (ships to users)

  The auth layer has a lot of joke/German-slang strings and dead code that will reach real users and logs:
  - AuthController.mist() returns "Hi du verdammter Mistkerl"; reset responses return "tja, abjeloofen", "perfekt", "mann"; UserController.password_resets returns "jess god damn"; SignUp
  returns "Damn -> this Username is already taken". Replace with real i18n messages.
  - AuthController.resetPassword(String,String) (lines 80-91) has an else if (tokenNotExpired) branch after already testing !tokenNotExpired — the final else is dead. Three overloaded
  resetPassword methods make the flow hard to follow.
  - CrossOriginConfig is entirely commented out — delete it.
  - RuntimeException("sorry") (AuthController:58) for unconfirmed accounts gives users a 500 with no useful message.

  ---
  Suggested priority order

  1. Enable method security (#1) and verify admin endpoints reject normal users — this is the biggest exposure and a small change.
  2. Rotate & externalize the JWT and AES secrets (#2).
  3. Fix the password-reset email mismatch (#3).
  4. Harden crypto (#4), 2FA randomness (#5), and path traversal (#6).
  5. Sweep the medium correctness bugs and the joke-string/dead-code cleanup.

  The @PreAuthorize/@EnableMethodSecurity gap is the one I'd treat as an incident — everything else is real but that single missing annotation currently undoes the app's entire
  authorization and 2FA model. Want me to implement the fixes for #1–#6 (they're mostly small, contained changes), or start with just the critical three?

✻ Brewed for 3m 30s