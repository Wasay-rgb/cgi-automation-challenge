# CGI Automation Challenge

## Run (Windows)
1) Clone and enter folder
   git clone <YOUR_GITHUB_REPO_URL>
   cd cgi-automation-challenge

2) Start everything (automated)
   powershell -ExecutionPolicy Bypass -File .\scripts\run.ps1

3) Open
   https://automation-challenge.local
   https://automation-challenge.cgi.com

## What is automated
- Adds hosts entries if missing (needs admin)
- Starts Docker Compose
- Serves HTTPS via NGINX with provided certs
