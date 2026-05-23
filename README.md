# Scan and Fix Vulnerabilities (Final Lab — Noxss Inc.)

**Course:** IBM DevOps and Software Engineering Professional Certificate — Application Security (Course 13)

**Project name:** application-security-final-project

**Source:** Fork of [ibm-developer-skills-network/graphy_server](https://github.com/ibm-developer-skills-network/graphy_server)

## What this project demonstrates

- Scan a Node.js GraphQL server for vulnerabilities with **Snyk**
- Fix issues in priority order (Critical, High, Medium)
- Confirm fixes with a follow-up Snyk retest

## Security fix applied

| File | Before | After |
|------|--------|-------|
| `Dockerfile` | `FROM node:hydrogen-buster` | `FROM node:18.20.8-alpine3.20` |

The `apk update` / `apk upgrade` steps were kept (Alpine-based image) with `--no-cache` for a smaller layer.

After pushing this change, use **Retest now** in Snyk until Critical, High, and Medium are zero on the Dockerfile project.

## Application files

- `graphserver.js` — Express GraphQL server (port 4000)
- `package.json` — dependencies
- `UScities.json` — sample data

## How to verify locally

```bash
docker build -t graphy-server .
docker run -p 4000:4000 graphy-server
```

Open: `http://localhost:4000/graphql`
