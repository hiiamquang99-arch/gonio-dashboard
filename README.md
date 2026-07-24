# Gonio Dashboard

Static GitHub Pages build for Gonio v1.0-internal.

## Files

- `index.html` — public entrypoint for GitHub Pages.
- `dashboard-v2-CDS.html` — same dashboard file, kept for direct access/backward compatibility.
- `assets/` — Gonio logo assets used by the dashboard.

## Deployment

1. Create a GitHub repository, for example `gonio-dashboard`.
2. Push this folder to the repository `main` branch.
3. In GitHub, open **Settings → Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Select branch `main` and folder `/root`.
6. Save.

The public URL will usually be:

```text
https://<github-username>.github.io/<repository-name>/
```

## Internal Sharing

Open the published URL, click the setup button `⚙`, enter the Apps Script Web App URL and token, then click **Tạo link chia sẻ**. Send that generated link to testers so their browser imports the connection settings and asks them to log in.

Security note: the generated sharing link contains connection settings in the URL fragment. Send it only to trusted testers and rotate the Apps Script token if the link is leaked.
