Securing your installation is crucial, especially if you plan to make it accessible beyond your local network.

## Security Warning

**For security reasons, do not expose the api (port 8080) directly to the internet without proper authentication mechanisms.**

## Best Practices

_Use the Discord Integration to share Server access where possible - Exposing the UI is only an option._

The web interface (port 8080) should **only** be accessible:
- On your local network
- Through a secure VPN connection
- _(preferred)_ Behind a reverse proxy with proper authentication and HTTPS encryption


### Network Security

1. **Firewall Configuration**
   - Only open the necessary ports (27015, 27016 for the game server)
   - Keep the web UI port (8080) restricted to Best Practices
   - Use Windows Firewall or iptables (Linux) to restrict access

2. **Reverse Proxy Setup**
   - If you need remote access to the web UI, set up a reverse proxy with:
     - ([Traefik](https://traefik.io/) - might be worth checking out!)
     - HTTPS encryption
     - Strong authentication (password, client certificates, etc.)
     - Rate limiting to prevent brute force attacks

3. **VPN Access**
   - Consider setting up a VPN server to allow secure remote access
   - Only authorized users with VPN credentials can access the server control panel

### Application Security

1. **Admin Password**
   - Set a strong admin password in the server configuration
   - Use unique credentials for server administration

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
