## Important!

⚠️ IMPORTANT: Use -- (double dash) with all commands!

The `--` separates dotnet's arguments from your program's arguments.

## Initial Setup

```bash
# 1. First run creates default config and admin user
dotnet run

# 2. Stop the server (Ctrl+C)

# 3. Change the default password immediately!
dotnet run -- adduser admin YourNewSecurePassword123
```

## IPv4/IPv6 Binding (Linux)

On Linux, you may need to explicitly set IPv4 binding to avoid connection issues:

```bash
# For local access only (recommended)
dotnet run -- config prefix http://127.0.0.1:8080/

# For network access (all interfaces) - requires sudo
dotnet run -- config prefix http://+:8080/
```

**Note:** Don't use `http://0.0.0.0:8080/` on Linux - it's not supported. Use `http://+:8080/` instead.

## Configuration Commands

**Always use `--` before your commands!**

```bash
# View current configuration
dotnet run -- config

# Enable authentication (RECOMMENDED)
dotnet run -- config auth true

# Disable authentication (NOT RECOMMENDED for internet)
dotnet run -- config auth false

# Change listen address
dotnet run -- config prefix http://0.0.0.0:8080/

# Change storage directory
dotnet run -- config storage /path/to/storage
```

## User Management

```bash
# Add a user (or change password)
dotnet run -- adduser username password

# Remove a user
dotnet run -- removeuser username

# List all users
dotnet run -- listusers

# Change Password
# Simply add the user again with a new password:
dotnet run -- adduser admin newSecurePassword456
```

## Starting the Server

```bash
# Just run without any arguments
dotnet run
```

## Testing

### With Authentication Enabled

```bash
# This should FAIL with 401 Unauthorized
curl -v -T myfile.txt http://localhost:8080/

# This should SUCCEED
curl -v -u admin:password -T myfile.txt http://localhost:8080/
```

### With Authentication Disabled

```bash
# This should SUCCEED (no credentials needed)
curl -v -T myfile.txt http://localhost:8080/
```

## Common Mistakes

❌ **WRONG:** `dotnet run config auth true`
✅ **CORRECT:** `dotnet run -- config auth true`

❌ **WRONG:** `dotnet run adduser john password`
✅ **CORRECT:** `dotnet run -- adduser john password`

Without the `--`, dotnet thinks "config" or "adduser" are project names or paths!

## Troubleshooting

**Problem:** Files are being saved to a folder called "config" or "adduser"
**Solution:** You forgot the `--`! Use `dotnet run -- config auth true`

**Problem:** Authentication not working even though it's enabled
**Solution:** 
1. Stop the server (Ctrl+C)
2. Verify config: `dotnet run -- config`
3. Start server fresh: `dotnet run`
4. Check the startup message shows "Authentication: ENABLED"

**Problem:** Config changes don't take effect
**Solution:** You must restart the server after changing config!

**Problem:** Connection refused (ECONNREFUSED) with Joplin or other clients
**Solution:** 
1. Use IPv4 binding: `dotnet run -- config prefix http://127.0.0.1:8080/`
2. Restart server: `dotnet run`
3. In client, use `http://127.0.0.1:8080` (not `localhost`)

**Problem:** "The request is not supported" error
**Solution:** You tried to use `0.0.0.0` on Linux. Use `http://+:8080/` instead.