## Problem Statement
Your team lead has asked you to login to a Docker registry and store the login credentials in the config file to keep them safe.

## Objective
In this lab, you will learn how to:
- Login to a local Docker registry
- Use the login command non-interactively with the `--password-stdin` flag
- Specify the credential store in `$HOME/.docker/config.json` for Docker engine usage
- Use the store command to save JSON credentials from STDIN
- Use the GET command to retrieve JSON credentials to STDOUT

## Prerequisites
- Docker installed and running on your system
- Basic understanding of Docker commands
- A running Docker registry (we'll set one up for this lab)
- Text editor for JSON file manipulation
- Basic understanding of JSON format

---

## Step-by-Step Instructions

### Step 1: Login to a Local Docker Registry

**Objective:** Set up a local registry and perform a basic login to establish authentication.

**First, start a local registry:**
```bash
docker run -d -p 5000:5000 --name test-registry registry:2
```

**Basic Login Command:**
```bash
docker login localhost:5000
```

**What Happens During Interactive Login:**
When you run this command, Docker will prompt you for:
1. Username
2. Password

**For this lab, use these test credentials:**
- Username: `testuser`
- Password: `testpass`

**Detailed Explanation:**
- `docker login`: Command to authenticate with a Docker registry
- `localhost:5000`: The registry URL (our local registry)
- Interactive mode: Docker prompts for username and password
- Credentials are stored in `~/.docker/config.json` after successful login

**Expected Output:**
```
Username: testuser
Password: 
WARNING! Your password will be stored unencrypted in C:\Users\[username]\.docker\config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

**Verification:**
```bash
# Check if login was successful by viewing stored credentials
type %USERPROFILE%\.docker\config.json
```

**Expected Config File Content:**
```json
{
    "auths": {
        "localhost:5000": {
            "auth": "dGVzdHVzZXI6dGVzdHBhc3M="
        }
    }
}
```

The `auth` field contains base64-encoded `username:password`.

---

### Step 2: Use Login Command Non-interactively with --password-stdin Flag

**Objective:** Perform secure, non-interactive login using the `--password-stdin` flag to avoid exposing passwords in command history.

**First, logout from the previous session:**
```bash
docker logout localhost:5000
```

**Method 1: Using Echo Command (Windows CMD):**
```cmd
echo testpass | docker login localhost:5000 --username testuser --password-stdin
```

**Method 2: Using PowerShell:**
```powershell
"testpass" | docker login localhost:5000 --username testuser --password-stdin
```

**Method 3: Using a Password File:**
```bash
# First create a password file
echo testpass > password.txt

# Then use it for login
type password.txt | docker login localhost:5000 --username testuser --password-stdin

# Clean up the password file for security
del password.txt
```

**Detailed Explanation:**

**Command Components:**
- `echo testpass |`: Pipes the password to the docker login command
- `docker login localhost:5000`: Base login command with registry URL
- `--username testuser`: Specifies the username directly in the command
- `--password-stdin`: Tells Docker to read the password from standard input (stdin)

**Security Benefits:**
1. **No Password in Command History**: The password doesn't appear in shell history
2. **No Interactive Prompts**: Suitable for automation and scripts
3. **Reduced Exposure**: Password is not visible in process lists during execution

**Expected Output:**
```
WARNING! Your password will be stored unencrypted in C:\Users\[username]\.docker\config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

**Best Practice Example for Scripts:**
```cmd
@echo off
set /p PASSWORD="Enter password: "
echo %PASSWORD% | docker login localhost:5000 --username testuser --password-stdin
set PASSWORD=
```

This script prompts for password securely and clears it from memory afterward.

---

### Step 3: Specify Credential Store in $HOME/.docker/config.json

**Objective:** Configure Docker to use the credential store in config.json and understand how Docker engine utilizes stored credentials.

**Step 3a: Examine the Current Config File**

**Command to view config file:**
```bash
type %USERPROFILE%\.docker\config.json
```

**Typical Config File Structure:**
```json
{
    "auths": {
        "localhost:5000": {
            "auth": "dGVzdHVzZXI6dGVzdHBhc3M="
        }
    }
}
```

**Step 3b: Understanding the Config File Location**

**Windows Locations:**
- Default: `C:\Users\[username]\.docker\config.json`
- Environment Variable: `%USERPROFILE%\.docker\config.json`

**Config File Components:**
1. **auths**: Contains authentication information for different registries
2. **registry URL**: Key for each registry (e.g., "localhost:5000")
3. **auth**: Base64-encoded username:password combination

**Step 3c: Decode the Stored Credentials (Educational Purpose)**

To understand what's stored, you can decode the auth string:

**PowerShell Command:**
```powershell
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("dGVzdHVzZXI6dGVzdHBhc3M="))
```

**Expected Output:**
```
testuser:testpass
```

**Step 3d: How Docker Engine Uses Stored Credentials**

When you run commands like `docker push` or `docker pull`:

1. **Docker checks config.json**: Looks for registry credentials
2. **Automatic authentication**: Uses stored credentials without prompting
3. **Registry-specific**: Uses appropriate credentials for each registry

**Test Credential Usage:**
```bash
# This should work without prompting for credentials
docker pull localhost:5000/someimage:tag

# Or push an image (after tagging)
docker tag ubuntu:20.04 localhost:5000/ubuntu:20.04
docker push localhost:5000/ubuntu:20.04
```

---

### Step 4: Use Store Command to Save JSON Credentials from STDIN

**Objective:** Manually manage credentials using Docker's credential store commands for advanced credential management.

**Step 4a: Understanding Docker Credential Store Commands**

Docker provides commands to manually manage credentials:
- `docker-credential-store`: Store credentials
- `docker-credential-get`: Retrieve credentials

**Step 4b: Create JSON Payload for Credentials**

**Create a credentials JSON file (creds.json):**
```json
{
    "ServerURL": "localhost:5000",
    "Username": "testuser",
    "Secret": "testpass"
}
```

**Command to create the file:**
```cmd
echo {"ServerURL": "localhost:5000", "Username": "testuser", "Secret": "testpass"} > creds.json
```

**Step 4c: Store Credentials Using JSON Payload**

**Note:** The exact credential store command depends on your Docker installation and OS. On Windows, Docker typically uses the Windows Credential Manager.

**Conceptual Command (varies by system):**
```bash
# Store credentials from JSON file
type creds.json | docker-credential-wincred store
```

**Alternative Manual Method - Direct Config Modification:**
```bash
# Backup existing config
copy %USERPROFILE%\.docker\config.json %USERPROFILE%\.docker\config.json.backup

# Create new config with credentials
notepad %USERPROFILE%\.docker\config.json
```

**Manual Config File Content:**
```json
{
    "auths": {
        "localhost:5000": {
            "auth": "dGVzdHVzZXI6dGVzdHBhc3M="
        },
        "docker.io": {
            "auth": "base64encodedcredentials"
        }
    },
    "credStore": "wincred"
}
```

**Detailed Explanation:**
- **ServerURL**: The registry server address
- **Username**: Account username for the registry
- **Secret**: Password for the account
- **credStore**: Specifies which credential helper to use (wincred for Windows)

---

### Step 5: Use GET Command to Retrieve JSON Credentials to STDOUT

**Objective:** Retrieve and verify stored credentials using Docker credential commands.

**Step 5a: Retrieve Credentials Using GET Command**

**Create a server request file (server.txt):**
```bash
echo localhost:5000 > server.txt
```

**Get credentials command:**
```bash
type server.txt | docker-credential-wincred get
```

**Expected JSON Output:**
```json
{
    "ServerURL": "localhost:5000",
    "Username": "testuser",
    "Secret": "testpass"
}
```

**Step 5b: Alternative Method - Reading from Config File**

**PowerShell script to extract credentials:**
```powershell
# Read config file
$config = Get-Content "$env:USERPROFILE\.docker\config.json" | ConvertFrom-Json

# Display auths section
$config.auths | ConvertTo-Json -Depth 3
```

**Step 5c: Verify Credential Functionality**

**Test that stored credentials work:**
```bash
# Logout first
docker logout localhost:5000

# Login should use stored credentials
docker login localhost:5000

# Or test with a registry operation
docker pull ubuntu:20.04
docker tag ubuntu:20.04 localhost:5000/test:latest
docker push localhost:5000/test:latest
```

**Verification Commands:**
```bash
# Check what registries you're logged into
docker system info | findstr "Registry"

# List stored authentication configs
type %USERPROFILE%\.docker\config.json
```

---

## Step 6: Security Best Practices and Cleanup

**Objective:** Understand security implications and properly clean up credentials.

**Security Considerations:**

1. **File Permissions**: Ensure config.json has restricted permissions
   ```cmd
   # Windows - restrict file access
   icacls %USERPROFILE%\.docker\config.json /inheritance:r /grant:r %USERNAME%:F
   ```

2. **Credential Helpers**: Use credential helpers instead of storing in plain text
   ```json
   {
       "credStore": "wincred",
       "auths": {}
   }
   ```

3. **Regular Cleanup**: Remove unused credentials
   ```bash
   docker logout localhost:5000
   ```

**Complete Cleanup:**
```bash
# Stop and remove test registry
docker stop test-registry
docker rm test-registry

# Remove test images
docker rmi localhost:5000/test:latest
docker rmi localhost:5000/ubuntu:20.04

# Clean up credential files
del creds.json
del server.txt

# Logout from all registries (optional)
docker logout
```

---

## Key Concepts Learned

1. **Registry Authentication**: How Docker handles authentication with different registries using stored credentials.

2. **Secure Login Methods**: Using `--password-stdin` to avoid exposing passwords in command history or process lists.

3. **Credential Storage**: Understanding how Docker stores and retrieves credentials from `config.json`.

4. **Credential Management**: Using Docker's credential store commands for programmatic credential management.

5. **Security Best Practices**: 
   - Using credential helpers
   - Proper file permissions
   - Regular credential cleanup

6. **Automation-Friendly Authentication**: Methods suitable for CI/CD pipelines and automated scripts.

## Troubleshooting Tips

**If login fails:**
- Check registry is running: `docker ps`
- Verify registry URL format: `localhost:5000`
- Check network connectivity: `curl http://localhost:5000/v2/`

**If credentials aren't stored:**
- Check config.json location: `%USERPROFILE%\.docker\config.json`
- Verify file permissions
- Check Docker daemon is running

**If credential commands don't work:**
- Ensure proper credential helper is installed
- Check Docker version compatibility
- Verify JSON format in credential files

**Config file issues:**
- Validate JSON syntax using online JSON validator
- Backup before manual edits
- Check file encoding (should be UTF-8)

## Advanced Tips

**Using Environment Variables:**
```cmd
set DOCKER_CONFIG=C:\custom\docker\path
docker login localhost:5000
```

**Multiple Registry Management:**
```json
{
    "auths": {
        "localhost:5000": {
            "auth": "dGVzdHVzZXI6dGVzdHBhc3M="
        },
        "registry.company.com": {
            "auth": "Y29tcGFueXVzZXI6Y29tcGFueXBhc3M="
        },
        "docker.io": {
            "auth": "ZG9ja2VydXNlcjpkb2NrZXJwYXNz"
        }
    },
    "credStore": "wincred"
}
```

---

## Summary

This lab demonstrated comprehensive Docker registry authentication and credential management. You learned how to:

1. **Perform basic and secure logins** using interactive and non-interactive methods
2. **Manage credential storage** in Docker's config.json file
3. **Use credential store commands** for programmatic credential management
4. **Implement security best practices** for credential handling
5. **Troubleshoot common authentication issues**

These skills are essential for managing Docker registries in development, testing, and production environments, especially when dealing with private registries and automated deployment pipelines.