# Keycloak Interview Questions

Pair with [guide.md](./guide.md).

---

## A. Basic

**Q1. What is Keycloak?**  
**A:** Open-source IAM — SSO, user federation, IdP brokering, OIDC/OAuth2/SAML, issues tokens for apps/APIs.

**Q2. Problem it solves?**  
**A:** Stops every app from building its own login/user store; central authn/authz and SSO.

**Q3. Realm vs client?**  
**A:** Realm = isolation boundary (users/roles). Client = one app/API registered in a realm.

**Q4. What is JWT?**  
**A:** Signed JSON token (`header.payload.signature`) carrying claims; APIs verify via JWKS.

**Q5. Access vs ID vs refresh token?**  
**A:** Access → call APIs; ID → prove user identity to client; Refresh → obtain new tokens.

**Q6. Admin UI URL (local Docker)?**  
**A:** `http://localhost:8080` Administration Console.

**Q7. Why not use `master` realm for apps?**  
**A:** `master` is for Keycloak admins; create a business realm for applications.

**Q8. Cognito in one sentence?**  
**A:** AWS managed user authentication (User Pools) — similar job, less self-host ops.

---

## B. Detailed

**Q9. Keycloak vs Cognito?**  
**A:** Keycloak = self-hosted, portable, deep customization, you pay infra/ops. Cognito = managed MAU pricing, AWS-native, less server babysitting.

**Q10. Cost comparison?**  
**A:** Cognito: free tier MAUs then per-MAU (+ SMS/advanced). Keycloak: $0 license + EKS/RDS/people. Small AWS apps → Cognito; large/custom/hybrid → Keycloak can win.

**Q11. Five microservices — five Keycloaks?**  
**A:** No. One Keycloak, one realm, **five clients** (or fewer). Separate Keycloaks for **environments** (dev/stage/prod), not per service.

**Q12. When multiple realms?**  
**A:** Hard tenant isolation, different admins/user bases/brands on one cluster.

**Q13. Must Keycloak be exposed?**  
**A:** Login + token + JWKS must reach users/apps (public or private). **Admin UI** should be restricted. Apps only need OIDC endpoints, not admin.

**Q14. How does an API trust Keycloak?**  
**A:** Configure issuer-uri; validate JWT signature with JWKS; check `iss`/`aud`/`exp`/roles.

**Q15. Authorization Code + PKCE vs password grant?**  
**A:** Code+PKCE for browser/mobile (safe). Password grant = legacy/lab; avoid in production.

**Q16. Client credentials grant?**  
**A:** Machine-to-machine — client_id/secret, no user — service accounts.

**Q17. EKS deployment essentials?**  
**A:** RDS Postgres, Keycloak pods, Ingress/ALB + TLS, hostname, secrets, health probes, restrict admin.

**Q18. `start-dev` vs `start`?**  
**A:** `start-dev` local only. Prod: `start` (+ optimized build), real DB, hostname, proxy headers.

**Q19. Federation vs brokering?**  
**A:** Federation = LDAP/AD users. Brokering = login via external IdP (Google/SAML); Keycloak still issues its tokens.

**Q20. Realm role vs client role?**  
**A:** Realm = global in realm; client = scoped to one application.

---

## C. Programmatic / commands

**Q21. Docker lab run?**  

```bash
docker run -d --name keycloak -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.8.2 start-dev
```

**Q22. OpenID discovery?**  

```bash
curl -s http://localhost:8080/realms/myrealm/.well-known/openid-configuration | jq .
```

**Q23. Password grant token (lab)?**  

```bash
curl -s -X POST "http://localhost:8080/realms/myrealm/protocol/openid-connect/token" \
  -d client_id=my-api -d client_secret=SECRET \
  -d username=alice -d password=alice -d grant_type=password
```

**Q24. Spring resource server issuer?**  

```yaml
spring.security.oauth2.resourceserver.jwt.issuer-uri: https://auth.example.com/realms/myrealm
```

**Q25. JWKS URL pattern?**  
**A:** `https://auth.example.com/realms/{realm}/protocol/openid-connect/certs`

---

## D. Scenarios

**S1. Four AWS accounts, one employee directory**  
Shared Keycloak in network hub account; apps in other accounts use issuer URL; or Cognito User Pool shared carefully. Separate **prod** IdP from **dev**.

**S2. Redirect URI mismatch**  
Fix Valid Redirect URIs on client — scheme/host/port/path must match.

**S3. JWT valid but 403**  
Roles missing in token — assign roles, check client scopes/mappers; API checks wrong claim path.

**S4. Choosing Cognito vs Keycloak for new AWS SaaS**  
&lt;10k MAU, standard login → Cognito. Need on-prem LDAP + heavy SAML themes + existing EKS platform team → Keycloak.

**S5. Admin Console on internet got attacked**  
Move admin to private ingress/VPN; rotate admin creds; enable MFA; audit events; keep only OIDC endpoints public.

---

## E. Rapid-fire

| Term | One-liner |
|------|-----------|
| OIDC | Identity layer on OAuth2 |
| OAuth2 | Delegation / authorization framework |
| SAML | XML enterprise SSO protocol |
| JWKS | Public keys to verify JWTs |
| Issuer (`iss`) | Realm URL that minted the token |
| SPA | Public client + PKCE |
| Confidential client | Has client secret |
| Quarkus | Runtime Keycloak is built on |
| MAU | Cognito billing unit |
| Account Console | End-user self-service UI |

---

## F. Closing pitch (60 seconds)

> Keycloak centralizes SSO and JWT issuance with realms and clients so many apps share one IdP. I’d run it on Docker for labs and on EKS with RDS for prod, expose login/JWKS carefully, and lock down the Admin UI. Versus Cognito: Keycloak is self-managed control; Cognito is managed MAU pricing. One cluster serves many apps; separate instances for prod/dev — not one Keycloak per microservice.
