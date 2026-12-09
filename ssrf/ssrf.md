# Server-Side Request Forgery (SSRF)

CWE-918. The server fetches a URL supplied by the user without validating where it points, letting an attacker reach internal systems the server trusts but the attacker can't access directly.

## Lab 1: Basic SSRF against the local server (Apprentice)

**Vulnerability:** The stock-check feature takes a full URL in the `stockApi` parameter and fetches it server-side, with no restriction on the target host.

**How found:** Intercepted the stock-check request in Burp Repeater. The `stockApi` parameter held the legitimate stock endpoint (`http://stock.weliketoshop.net:8080/...`). Replaced it with `http://localhost/admin`, which returned the internal admin panel, confirming the server would fetch any URL I gave it. From the admin panel's HTML, found the delete link for user `carlos` (`/admin/delete?username=carlos`) and submitted that as the `stockApi` value, which deleted the user and solved the lab.

**Fix:** Never let user input control a server-side request's destination. Use an allowlist of permitted hosts/URLs, and block the application server from reaching internal and loopback addresses (localhost, 127.0.0.1, internal IP ranges) at the network layer.

**Screenshots:** `images/lab1-stock-request.png`, `images/lab1-admin-response.png`, `images/lab1-solved.png`
