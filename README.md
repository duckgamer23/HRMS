# CreativeVanam HRMS

A lightweight Express + LowDB HRMS application with six Figma-inspired screens:

1. Login
2. Dashboard
3. Employees
4. Attendance
5. Leave Desk
6. Notifications / Settings deployment view

## Run locally

```bash
npm install
npm start
```

Open <http://localhost:3000>.

## Default admin

The included seed user is `mafs_master`. Use the password configured when the seed was generated, or create a new super admin with:

```bash
curl -X POST http://localhost:3000/api/create-super \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"change-me"}'
```

## Deployment

### Render Blueprint

This repository includes `render.yaml`. In Render, create a new Blueprint from the repository and Render will use:

- `npm ci --omit=dev` as the build command
- `npm start` as the start command
- `/health` as the health check path

### Docker

```bash
docker build -t creativevanam-hrms .
docker run --rm -p 3000:3000 creativevanam-hrms
```

The app exposes `GET /health` for deployment monitoring.
