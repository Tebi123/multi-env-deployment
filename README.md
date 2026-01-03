# Multi-Environment Deployment

Multi-environment deployment of a Go microservice using Terraform, Docker, AWS EC2, and Cloudflare

## Project Goal

Deploy a simple Go web service across production and staging environments with:
- HTTPS on port 443
- HTTP to HTTPS redirect
- Public accessibility
- Viewable access logs

## Phase 1: Local Setup ✅

### What I Did

Created the initial project structure and verified the Go application works locally.

### Project Structure
```
multi-env-deployment/
├── app/
│   └── main.go          # Go application
├── docker/              # Docker configs (to be added)
├── terraform/           # Infrastructure code (to be added)
├── scripts/             # Deployment scripts (to be added)
└── README.md
```

### Testing the App Locally
```bash
cd app
export ENV=local
go run main.go
# Visit http://localhost:8080/hello
```

**Output:** "Hello! I am running in local"

---

## Next Steps

- [ ] Phase 2: Create Dockerfile and containerize the application