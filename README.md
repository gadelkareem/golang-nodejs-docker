# Golang NodeJS Dockerfile
A Docker image for building projects that need both Go and Node.js, for example in CI.

It is based on `golang:1.14.3` and adds Node.js 14, gulp, yarn, the PostgreSQL client, the Heroku CLI, git, jq and curl.

```bash
docker build -t golang-nodejs .
```
