# Codespace VLESS Proxy (Iran Edition)

This repository provides a quick and free way to set up a personal VPN (VLESS over WebSocket) using **GitHub Codespaces**. This version includes SNI optimizations to help bypass blocks in Iran.

## Instructions:

1. Click the green **"Code"** button at the top of this repository.
2. Select the **"Codespaces"** tab.
3. Click the **"Create codespace on main"** button.
4. Once the environment loads, find the **Terminal** at the bottom.
5. Type the following command and press `Enter`:
   ```bash
   bash run.sh
   ```
6. The terminal will print a `vless://...` link. Copy it.
7. **⚠️ CRITICAL STEP ⚠️**: 
   - Go to the **"PORTS"** tab at the bottom.
   - **Right-click** on port `8080`.
   - Select **"Port Visibility"** and change it to **"Public"**.
   - *If you don't do this, it won't connect.*
8. Paste the link into your VPN app (v2rayNG, v2rayN, etc.).

## Connectivity Tips for Iran:
The generated link uses `aparat.com` as the default SNI. If it doesn't connect, try editing the server settings in your app and changing the **SNI** field to one of these:
- `google.com`
- `github.com`
- `filimo.com`

*Note:* Ensure the port visibility is always **Public** when you run the script.
