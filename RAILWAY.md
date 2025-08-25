# Railway (No Docker / Nixpacks)

1) New → Project → Deploy from GitHub (ose Upload repo).
2) Settings → Service → Nixpacks (default). (Sigurohu që NUK ka Dockerfile).
3) Variables:
   - DATA_DIR=/app/data
   - (opsionale) ADMIN_TOKEN=sekret
   - (opsionale) SUPER_TOKEN=sekret-super
4) Volumes → Add Volume → Mount Path: /app/data (p.sh. 1GB)
5) Start Command (auto nga package.json): `npm start`
6) Health Check: `/api/diag`
