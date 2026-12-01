# Artifactory Troubleshooting

---

## 1. UI / container won’t start

```bash
docker compose ps
docker compose logs --tail 200 artifactory
df -h
free -h
```

Common causes: insufficient RAM, volume permissions (UID 1030), port conflict on 8081/8082, corrupted first-boot.

```bash
sudo ss -lptn 'sport = :8082'
```

---

## 2. Ping fails / 401

```bash
curl -v -u user:pass http://HOST:8082/artifactory/api/system/ping
curl -v -H "Authorization: Bearer $TOKEN" http://HOST:8082/artifactory/api/system/ping
```

**Outcome wanted:** body `OK`

If 401: bad creds/token revoked/wrong auth header.  
If connection refused: service down/firewall.

---

## 3. Maven deploy 401/403

Checklist:

1. `distributionManagement` URL correct  
2. `<server><id>` matches  
3. Token belongs to user with **Deploy** permission on target repo  
4. Release redeploy blocked by policy  

```bash
mvn -X clean deploy | tee deploy.log
```

---

## 4. Dependencies still bypass Artifactory

Mirror not active / wrong settings file in CI.

```bash
mvn help:effective-settings
```

Confirm mirror URL and `mirrorOf`.

---

## 5. Disk full

```bash
du -sh /var/opt/jfrog/artifactory 2>/dev/null
docker system df
```

Cleanup old artifacts via retention policies / manual delete (careful!), expand disk, move volumes.

---

## 6. Slow resolves

- Remote repo cache not warming  
- Network to Central blocked intermittently  
- No virtual repo optimization  
- Tiny agent disk causing IO wait  

Test:

```bash
time mvn -q dependency:resolve
```

---

## 7. Interview soundbite

> I verify process health and ping first, then auth/RBAC, then repo URL/id matching for Maven, then storage capacity. Most “Artifactory is down” tickets are RAM, disk, or bad CI tokens.
