## Problem Statement
Your manager has asked you to configure a registry by overriding its configuration file or environment variables.

## Objective
In this lab, you will learn how to:
- Configure the rootdirectory of the filesystem storage backend
- Specify configuration variables from the environment using `-e` argument
- Override the entire configuration file by creating a custom config.yml

## Prerequisites
- Docker installed and running on your system
- Basic understanding of Docker commands
- Text editor (notepad, VS Code, or any preferred editor)
- Understanding of YAML format

---

## Step-by-Step Instructions

### Step 1: Configure the rootdirectory of the filesystem Storage Backend

**Objective:** Set up a Docker registry with a custom storage directory using environment variables.

**Command:**
```bash
docker run -d -p 5000:5000 --name custom-registry -e REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry-data registry:2
```

**Detailed Explanation:**
- `docker run`: Creates and starts a new container
- `-d`: Runs the container in detached mode (in the background)
- `-p 5000:5000`: Maps port 5000 on host to port 5000 in container
- `--name custom-registry`: Assigns a descriptive name to the container
- `-e REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry-data`: 
  - `-e`: Sets an environment variable
  - `REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY`: Registry configuration variable for storage path
  - `/var/lib/registry-data`: Custom directory inside container where images will be stored
- `registry:2`: Uses the official Docker registry image version 2

**What This Does:**
- Overrides the default storage location (`/var/lib/registry`) to `/var/lib/registry-data`
- The registry will store all image layers and metadata in the custom directory
- This is useful for organizing storage or mounting external volumes

**Expected Output:**
```
Unable to find image 'registry:2' locally
2: Pulling from library/registry
...
Status: Downloaded newer image for registry:2
[container_id]
```

**Verification:**
```bash
# Check if the registry is running
docker ps

# Check the registry configuration (optional)
docker logs custom-registry
```

You should see the registry container running and logs indicating it's using the custom storage path.

---

### Step 2: Specify Configuration Variable from Environment using -e Argument

**Objective:** Configure multiple registry settings using environment variables in the docker run command.

**First, stop the previous registry:**
```bash
docker stop custom-registry
docker rm custom-registry
```

**Command with Multiple Environment Variables:**
```bash
docker run -d -p 5000:5000 --name env-registry -e REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/custom-registry -e REGISTRY_LOG_LEVEL=info -e REGISTRY_STORAGE_DELETE_ENABLED=true registry:2
```

**Detailed Explanation:**

**Environment Variables Used:**
1. `REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/custom-registry`:
   - Sets custom storage directory path
   - All image data will be stored in this location

2. `REGISTRY_LOG_LEVEL=info`:
   - Sets logging level to 'info' (options: error, warn, info, debug)
   - Provides detailed logging for troubleshooting
   - Default is usually 'info' but explicit setting ensures consistency

3. `REGISTRY_STORAGE_DELETE_ENABLED=true`:
   - Enables image deletion via API calls
   - By default, registries don't allow image deletion for safety
   - Setting to 'true' allows `docker rmi` operations through registry API

**How Environment Variables Work:**
- Docker registry reads environment variables that start with `REGISTRY_`
- These override default configuration settings
- Format: `REGISTRY_SECTION_SUBSECTION_SETTING=value`
- Converts to YAML structure internally

**Expected Output:**
```
[container_id]
```

**Verification:**
```bash
# Check registry is running with new settings
docker ps

# Check logs to see configuration in action
docker logs env-registry

# Test that deletion is enabled (will show in registry behavior)
curl -X GET http://localhost:5000/v2/_catalog
```

**Understanding the Configuration Hierarchy:**
The environment variable `REGISTRY_STORAGE_DELETE_ENABLED=true` translates to this YAML structure:
```yaml
storage:
  delete:
    enabled: true
```

---

### Step 3: Override the Entire Configuration File by Creating config.yml

**Objective:** Create a custom configuration file and mount it to completely control registry behavior.

**First, stop the previous registry:**
```bash
docker stop env-registry
docker rm env-registry
```

**Step 3a: Create a Custom Configuration File**

Create a new file called `config.yml` in your working directory:

**Command to create the file (Windows):**
```cmd
notepad config.yml
```

**Configuration File Content (`config.yml`):**
```yaml
version: 0.1
log:
  fields:
    service: registry
  level: info
storage:
  filesystem:
    rootdirectory: /var/lib/registry-custom
  delete:
    enabled: true
  maintenance:
    uploadpurging:
      enabled: true
      age: 168h
      interval: 24h
      dryrun: false
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
    Access-Control-Allow-Origin: ['*']
    Access-Control-Allow-Methods: ['HEAD', 'GET', 'OPTIONS', 'DELETE']
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
```

**Detailed Explanation of Configuration Sections:**

**1. Version and Logging:**
```yaml
version: 0.1                    # Configuration format version
log:
  fields:
    service: registry           # Service identifier in logs
  level: info                   # Logging verbosity level
```

**2. Storage Configuration:**
```yaml
storage:
  filesystem:
    rootdirectory: /var/lib/registry-custom  # Custom storage path
  delete:
    enabled: true               # Allow image deletion
  maintenance:
    uploadpurging:
      enabled: true             # Enable cleanup of incomplete uploads
      age: 168h                 # Remove incomplete uploads older than 7 days
      interval: 24h             # Run cleanup every 24 hours
      dryrun: false             # Actually perform cleanup (not just simulate)
```

**3. HTTP Configuration:**
```yaml
http:
  addr: :5000                   # Listen on port 5000
  headers:
    X-Content-Type-Options: [nosniff]          # Security header
    Access-Control-Allow-Origin: ['*']         # CORS: Allow all origins
    Access-Control-Allow-Methods: ['HEAD', 'GET', 'OPTIONS', 'DELETE']  # Allowed HTTP methods
```

**4. Health Checks:**
```yaml
health:
  storagedriver:
    enabled: true               # Enable storage health checks
    interval: 10s               # Check every 10 seconds
    threshold: 3                # Fail after 3 consecutive failures
```

**Step 3b: Run Registry with Custom Configuration**

**Command:**
```bash
docker run -d -p 5000:5000 --name config-registry -v %cd%/config.yml:/etc/docker/registry/config.yml registry:2
```

**Command Explanation:**
- `-v %cd%/config.yml:/etc/docker/registry/config.yml`: 
  - `%cd%`: Current directory in Windows CMD (use `$(pwd)` in PowerShell/Linux)
  - `config.yml`: Your custom configuration file
  - `:/etc/docker/registry/config.yml`: Standard registry config location in container
  - This mounts your custom config file over the default one

**Alternative for PowerShell:**
```powershell
docker run -d -p 5000:5000 --name config-registry -v ${PWD}/config.yml:/etc/docker/registry/config.yml registry:2
```

**Expected Output:**
```
[container_id]
```

**Step 3c: Verify Custom Configuration**

**Verification Commands:**
```bash
# Check registry is running
docker ps

# Check logs to see custom configuration loaded
docker logs config-registry

# Test health endpoint (configured in our config.yml)
curl http://localhost:5000/v2/

# Test CORS headers (configured in our config.yml)
curl -I http://localhost:5000/v2/_catalog
```

**Expected Log Output:**
```
time="..." level=info msg="using inmemory blob descriptor cache"
time="..." level=info msg="listening on [::]:5000"
time="..." level=info msg="Starting upload purge in 24h0m0s"
```

**Test the Configuration:**
```bash
# Push a test image to verify storage location
docker pull alpine:latest
docker tag alpine:latest localhost:5000/alpine:latest
docker push localhost:5000/alpine:latest

# Verify custom storage path is being used (check logs)
docker logs config-registry
```

---

## Step 4: Compare Configuration Methods

**Objective:** Understand the differences between configuration approaches.

**Summary of Methods:**

| Method | Use Case | Pros | Cons |
|--------|----------|------|------|
| **Environment Variables** | Simple settings, single values | Quick, no file management | Limited to simple configurations |
| **Custom config.yml** | Complex configurations, multiple settings | Full control, version controllable | Requires file management, more complex |

**When to Use Each Method:**

**Environment Variables (`-e`) - Best for:**
- Simple configuration changes
- Single setting modifications
- Development and testing
- CI/CD pipelines with dynamic values

**Custom config.yml - Best for:**
- Production environments
- Complex configurations
- Multiple related settings
- Version-controlled infrastructure
- Advanced features (health checks, maintenance, security)

**Final Cleanup:**
```bash
# Stop and remove the registry
docker stop config-registry
docker rm config-registry

# Clean up test images
docker rmi alpine:latest localhost:5000/alpine:latest

# Remove config file (optional)
del config.yml
```

---

## Key Concepts Learned

1. **Environment Variable Configuration**: How to use `-e` flags to override specific registry settings without creating configuration files.

2. **Configuration Hierarchy**: Understanding how environment variables map to YAML configuration structure using the `REGISTRY_` prefix pattern.

3. **Custom Configuration Files**: How to create and mount complete configuration files for full control over registry behavior.

4. **Volume Mounting**: Using `-v` to mount local files into containers, specifically for configuration override.

5. **Registry Advanced Features**: 
   - Storage path customization
   - Image deletion enabling
   - Maintenance and cleanup automation
   - Health monitoring
   - CORS and security headers

6. **Production Considerations**: Understanding when to use different configuration methods based on complexity and environment requirements.

## Troubleshooting Tips

**If registry doesn't start with custom config:**
- Check YAML syntax: `docker logs config-registry`
- Verify file path: Ensure config.yml exists in current directory
- Check permissions: Make sure Docker can read the config file

**If environment variables don't work:**
- Verify variable names start with `REGISTRY_`
- Check spelling and case sensitivity
- Use `docker logs` to see configuration loading

**If volume mount fails:**
- Use absolute paths: `-v C:\full\path\to\config.yml:/etc/docker/registry/config.yml`
- Check file exists before mounting
- Verify Docker Desktop file sharing settings (Windows/Mac)

## Best Practices

1. **Configuration Management:**
   - Use environment variables for simple, environment-specific settings
   - Use config files for complex, shared configurations
   - Version control your config.yml files

2. **Security:**
   - Enable deletion carefully in production
   - Configure appropriate CORS policies
   - Use authentication in production environments

3. **Maintenance:**
   - Enable upload purging to clean incomplete uploads
   - Monitor health endpoints
   - Configure appropriate log levels

---

## Summary

This lab demonstrated three methods for configuring Docker registries:
1. **Basic environment variable override** for simple storage path configuration
2. **Multiple environment variables** for several concurrent settings
3. **Complete configuration file override** for comprehensive control

You learned how environment variables map to YAML configuration, how to create and mount custom configuration files, and when to use each approach. These skills are essential for deploying production-ready Docker registries with proper configuration management.