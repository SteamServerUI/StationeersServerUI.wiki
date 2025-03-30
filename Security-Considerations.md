Securing your installation is crucial, especially if you plan to make it accessible beyond your local network.

## Best Practices

_Use the Discord Integration to share Server access where possible - Exposing the UI is only an option._

## Credentials
1. **Defaults**
   - The default Credentials are `admin:password`
   - The default JWT key is rotated at each startup if not provided

2. **JSON**
   - In the UIMod folder, open config.json and add the following values as strings:
   - `Username ``Password ``JwtKey ``AuthTokenLifetime`
   - Format: _("Password": "password")_

3. **Environment Variables**
   - Use the following Environment Variables:
   - `SSUI_USERNAME`, `SSUI_PASSWORD`, `SSUI_JWT_KEY`, `SSUI_AUTH_TOKEN_LIFETIME`

4. **Mixing**
   - If you want to provide your username from json or use the fallback default (admin) while specifying a password in an ENV Var, sure, no problem. 
   - The hirachy is Json -> ENV -> fallback to admin:password.

### Network Security

1. **Firewall Configuration**
   - Only open the necessary ports (27015, 27016 for the game server)
   - Keep the web UI port (8443) restricted to Best Practices
   - Use Windows Firewall or iptables (Linux) to restrict access

2. **Reverse Proxy Setup**
   - If you need remote access to the web UI, set up a reverse proxy with:
     - ([Traefik](https://traefik.io/) - might be worth checking out!)
     - Rate limiting to prevent brute force attacks

### Application Security

2. **Discord Integration**
   - Keep your Discord bot token secure
   - Use Discord's role-based permissions to restrict command access
   - Only give administrative command access to trusted users


### Docker Security

If using Docker:

1. **Container Isolation**
   - Don't run containers with `--privileged` flag
   - Use volume mounts instead of bind mounts where possible

3. **Network Configuration**
   - Use Docker's network controls to limit container access

## Next Steps

- [Installation](Installation) - Review proper installation procedures
- [Docker Guide](Docker-Guide) - Secure containerized deployment
