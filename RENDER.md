# Render (Native Node, pa Docker)

1) New → Web Service → zgjidh repo-n.
2) Runtime: Node
3) Build Command: `npm install` (do thërrasë `postinstall` → instalon `server/` deps)
4) Start Command: `npm start` (starton `node server/server.js`)
5) Environment Variables:
   - DATA_DIR=/var/data
   - (opsionale) ADMIN_TOKEN=sekret
   - (opsionale) SUPER_TOKEN=sekret-super
6) Add Disk → Mount path: `/var/data` (p.sh. 1GB)
7) Health Check Path: `/api/diag`
