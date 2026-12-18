# Keycloak Interview Questions

Read [guide.md](./guide.md) in order first. Questions follow the same path: what it is, then configure, then integrate, then production, then incidents. Later questions assume the earlier answers.

---

## 1. What it is

**Q1. What does Keycloak do?**  
**A:** It is the login server for applications. It authenticates users, optionally checks roles, and issues OIDC tokens. Product teams stop building a user table in every service.

**Q2. What does it not do?**  
**A:** It does not replace AWS IAM for calling AWS APIs, and it does not replace a gateway’s rate limit or WAF. Cognito Identity Pools, which mint AWS credentials, are a different product from app SSO.

**Q3. Realm, client, user — in that order.**  
**A:** A realm is the boundary (users, roles, clients). A client is one app or API inside that realm. A user is a person or a service account in the realm. The `master` realm administers Keycloak. Business apps get their own realm.

**Q4. Why is one Keycloak enough for five services?**  
**A:** Five clients in one realm. A second Keycloak is for a second environment or a hard boundary (prod versus dev, or a network you cannot share), not for a new microservice.

**Q5. When do you add a realm instead of a client?**  
**A:** When the users, admins, or password policy must not be shared: a different brand, a partner directory, a different company on the same cluster.

**Q6. Keycloak or Cognito for a new AWS app?**  
**A:** Small MAU, AWS-only, no one to run an IdP: Cognito. LDAP, SAML, custom login, or an EKS platform team that already runs stateful services: Keycloak. License cost is zero either way you look at Keycloak; the bill is RDS, nodes, and people. Cognito’s bill is MAU.

---

## 2. Configure

**Q7. Walk the lab from an empty server to a token.**  
**A:** `start-dev` on 26.8.2 → create realm `company` → confidential client → user with a non-temporary password → realm role assigned to the user → password grant only as a lab shortcut → `POST .../realms/company/protocol/openid-connect/token` → payload contains the role and `iss` for that realm.

**Q8. Where is the admin password on first boot?**  
**A:** `KC_BOOTSTRAP_ADMIN_USERNAME` and `KC_BOOTSTRAP_ADMIN_PASSWORD`. After that, change it. The variables do not keep resetting a password you already changed.

**Q9. `start-dev` versus `start`.**  
**A:** `start-dev` is HTTP and local. Production is `start` with Postgres, `KC_HOSTNAME`, and a TLS proxy. Shipping `start-dev` on an EKS ingress is an incident.

**Q10. Confidential client versus public client.**  
**A:** Confidential has a secret and can do client credentials and server-side code exchange. A browser SPA is public, uses authorization code with PKCE, and must not have a secret embedded in JavaScript.

**Q11. Which grants do you leave on?**  
**A:** Authorization code with PKCE for users. Client credentials for machines. Direct access (password) grant for a curl lab, then off. Implicit flow stays off.

**Q12. Realm role versus client role.**  
**A:** A realm role is for more than one client (`payments-reader` on several APIs). A client role belongs to one client. The API must read the claim you actually map. `realm_access.roles` and `resource_access.<client>.roles` are different JSON paths.

**Q13. The user has the role in the console and the token does not.**  
**A:** The role was not assigned to that user, or the client dropped the scope that adds realm roles. Assign the role, confirm the roles scope, issue a new token. Old tokens do not update.

**Q14. Redirect URI mismatch, step by step.**  
**A:** The browser’s callback is not in Valid redirect URIs. Scheme, host, port, and path are exact. `http://localhost:3000/callback` does not match `https://localhost:3000/callback` or a trailing wildcard you did not set. Fix the client. Do not set `*` in production.

**Q15. CORS failed before login finished.**  
**A:** The SPA origin is missing from Web origins on that client. This is not an API gateway bug. Add `https://app.example.com`.

---

## 3. Integrate

**Q16. How does an API trust Keycloak without calling it on every request?**  
**A:** It fetches JWKS from `/realms/company/protocol/openid-connect/certs`, checks the signature, then checks `iss`, `exp`, audience, and roles. It does not call the Admin API.

**Q17. What is the issuer string?**  
**A:** The realm URL users and apps both use, for example `https://auth.example.com/realms/company`. Discovery’s `issuer` must match. An in-cluster URL in the API and a public URL in the browser produces valid-looking tokens that fail validation.

**Q18. 401 versus 403.**  
**A:** 401: missing, expired, bad signature, or wrong issuer. 403: signature and issuer are fine; the role or audience is not allowed. Fixing a 403 by disabling JWT checks hides an authorization bug.

**Q19. Access token, ID token, refresh token.**  
**A:** The access token is what the API accepts. The ID token tells the client who logged in. The refresh token gets a new access token and is a secret; it does not go to the API.

**Q20. Service-to-service, no user.**  
**A:** Client credentials grant with the confidential client. The token’s subject is the service account. Put roles on that service account, not on a fake user whose password sits in a deployment.

**Q21. Kong is in front of the API.**  
**A:** Keycloak still issues the token. Kong’s JWT plugin uses the same JWKS and issuer. If Kong checks `aud` and the API checks a different audience, clients get a 401 from one of them at random. One issuer, one audience rule.

**Q22. Login with Google.**  
**A:** Google is a broker. The user authenticates at Google. Keycloak links the identity and issues **Keycloak** tokens. Apps never trust Google’s issuer directly, or you have two IdPs to validate.

**Q23. LDAP.**  
**A:** User federation reads or syncs the directory into the realm. That is not brokering. The user’s password check can still go to LDAP. Tokens are still Keycloak tokens.

---

## 4. Production

**Q24. Minimum production layout on EKS.**  
**A:** Two or more pods, `start`, RDS Postgres Multi-AZ, hostname `https://auth.example.com`, `KC_PROXY_HEADERS=xforwarded`, `KC_HTTP_ENABLED=true` because TLS ends at the ALB, health on port **9000** (`/health/ready`, `/health/live`), public ingress for login and tokens, admin path restricted.

**Q25. Why do probes on port 8080 lie?**  
**A:** In current Keycloak the management endpoints are on 9000 when health is enabled. Port 8080 can accept traffic before the database is ready, or the ALB can mark targets healthy for the wrong reason. Readiness is `/health/ready` on the management port.

**Q26. Redirect loop behind the ALB.**  
**A:** Keycloak thinks the request is HTTP because `KC_PROXY_HEADERS` is unset, so it redirects to HTTPS, and the ALB forwards HTTP again. Set `xforwarded` and make the ALB send `X-Forwarded-Proto: https`.

**Q27. Token lifetimes.**  
**A:** Short access tokens (minutes). Refresh tokens longer, rotated, revocable. A stolen access token dies quickly. A stolen refresh token is a session; revoke the session and prefer refresh token rotation.

**Q28. Logout.**  
**A:** The SSO session is a cookie on the Keycloak host. Clearing the app’s memory does not log the user out of the other apps. Call the end-session endpoint. APIs still accept an access token until it expires unless you add token revocation or very short TTLs.

**Q29. Secrets.**  
**A:** Client secrets and the DB password are in Secrets Manager or a sealed secret, mounted as env. They are not in Git and not in the image. Rotating a client secret means updating Keycloak and the caller, then restarting the caller.

**Q30. Upgrade.**  
**A:** Snapshot RDS, export the realm, read the version upgrade notes, roll the pinned image, watch `/health/ready`, issue one token, hit one API. Do not skip major upgrade notes. Do not upgrade prod on a Friday with no snapshot.

**Q31. How this is delivered.**  
**A:** The Deployment, Service, and Ingress are in Git and applied by the platform pipeline or Argo CD. Realm and client configuration for production is exported or automated (kcadm in a reviewed job), not clicked only in the UI, so the next cluster can be rebuilt.

---

## 5. Incidents (hardest)

**Q32. Admin Console was on the public internet and is being brute-forced.**  
**A:** Put admin on an internal listener or VPN. Rotate the admin password. Turn on MFA for realm admins. Check events for new clients, new users, and new redirect URIs. Keep the public host limited to login, token, and JWKS.

**Q33. Every API returned 401 after a hostname change.**  
**A:** `KC_HOSTNAME` changed, so `iss` changed. Old tokens and API configs still have the old issuer. Update every resource server and Kong, then force users through login again. JWKS from the old host is the wrong set of keys if you moved clusters and did not keep the key material.

**Q34. Rolling restart created new signing keys and broke validation.**  
**A:** Keys live in the database, not in the pod. A new empty database is a new issuer key set. Pods must share one RDS. If you restored a database and also generated new keys, pin the active realm key and confirm JWKS `kid` matches the token header.

**Q35. Two replicas, users randomly lose their session.**  
**A:** Sticky sessions are a workaround. The real fix is shared state: one Postgres (and the cache configuration Keycloak expects for multiple nodes). Two pods with two embedded databases are two IdPs. Also check that the hostname is identical on both, or the browser is sent to a different issuer per request.

**Q36. Clock skew.**  
**A:** Tokens look expired or not-yet-valid. NTP on nodes and on the API. A small allowed skew is a cushion, not a substitute for sync. If only one AZ fails validation, that AZ’s nodes are wrong.

**Q37. A client secret leaked in a frontend repository.**  
**A:** It was a confidential client shipped to a browser. Rotate the secret. Move the app to a public client with PKCE. Anything that held the secret (CI logs, image layers) gets the same rotation. Git history still contains the old secret; treat it as burned.

**Q38. MFA for admins, not for every customer, without a second realm.**  
**A:** A browser flow (or a subflow) requires OTP for the admin role and not for everyone else. Test with an admin user and with Alice. A realm-wide required action “configure OTP” forces every user; that is a product decision, not the admin-only control.

**Q39. Prod and dev share one Keycloak because “it’s only config.”**  
**A:** A bad client or a failed upgrade breaks login for production. Split deployments and databases. Dev can use Docker. Prod is the EKS layout above. Users are not copied from prod into dev.

**Q40. You have ten minutes in an interview.**  
**A:** Keycloak issues OIDC tokens for a realm of clients. I run `start` on EKS with RDS, hostname and forwarded proto set, health on 9000, admin off the public internet. Apps check JWKS, issuer, expiry, and one role claim. Password grant stays in the lab. Prod and dev are different installs. Cognito is the managed alternative when we will not operate an IdP.
