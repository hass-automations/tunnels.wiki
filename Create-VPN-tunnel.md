## WireGuard VPN

### 1. Install WireGuard server

```bash
sudo apt update && sudo apt install wireguard -y
```

### 2. Generate VPS keys


```bash
wg genkey | tee /etc/wireguard/vps_private.key | wg pubkey > /etc/wireguard/vps_public.pub
chmod 600 /etc/wireguard/vps_private.key
```

Save `/etc/wireguard/vps_public.pub` and `/etc/wireguard/vps_private.key` for later use.

### 3. Generate client keys

Create the clients directory first:

```bash
sudo mkdir -p /etc/wireguard/clients
```

This example creates two clients:
- Home Assistant client

```bash
wg genkey | tee /etc/wireguard/clients/ha_private.key | wg pubkey > /etc/wireguard/clients/ha_public.pub
```

- Laptop client

```bash
wg genkey | tee /etc/wireguard/clients/laptop_private.key | wg pubkey > /etc/wireguard/clients/laptop_public.pub
```


### 4. Enable IP forwarding on the VPS

```bash
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 5. Create VPS configuration

Create `/etc/wireguard/wg0.conf` and paste the configuration below (use `vim` or `nano`).

```ini
[Interface]
Address = 10.0.0.1/24
PrivateKey = <VPS private key (from /etc/wireguard/vps_private.key)>
ListenPort = 51820

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = <HA public key (from /etc/wireguard/clients/ha_public.pub)>
AllowedIPs = 10.0.0.2/32

[Peer]
PublicKey = <Laptop public key (from /etc/wireguard/clients/laptop_public.pub)>
AllowedIPs = 10.0.0.3/32
```

>[!NOTE]
> If your main interface is not `eth0` (e.g. `ens3`), replace `eth0` in `PostUp`/`PostDown` with your interface name. To find it: `ip -o -4 route show to default | awk '{print $5}'`.

### 6. Configure the VPS firewall

```bash
sudo ufw enable
sudo ufw allow 51820/udp
sudo ufw reload
```


### 7. Start WireGuard

```bash
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0
```

>[!NOTE]
> To verify the setup, run `sudo wg show` — it should list the `wg0` interface with Address and ListenPort.


### 8. Create client configuration files

Deploy each config on the corresponding device (not on the VPS).

**Home Assistant** — save as the WireGuard config on the HA host (e.g. in the WireGuard add-on):
  ```ini
  [Interface]
  Address = 10.0.0.2/24
  PrivateKey = <HA private key (from /etc/wireguard/clients/ha_private.key)>
  
  [Peer]
  PublicKey = <VPS public key (from /etc/wireguard/vps_public.pub)>
  Endpoint = <VPS IP (run curl -4 -s ifconfig.me and paste the result)>:51820
  AllowedIPs = 10.0.0.0/24
  PersistentKeepalive = 25
  ```

**Laptop** — save as the WireGuard config on the laptop:
  ```ini
  [Interface]
  Address = 10.0.0.3/24
  PrivateKey = <Laptop private key (from /etc/wireguard/clients/laptop_private.key)>
  
  [Peer]
  PublicKey = <VPS public key (from /etc/wireguard/vps_public.pub)>
  Endpoint = <VPS IP (run curl -4 -s ifconfig.me and paste the result)>:51820
  AllowedIPs = 10.0.0.0/24
  PersistentKeepalive = 25
  ```

---

## Adding a new device

1. Generate keys on the new device (see step 3 above).
2. On the VPS, add a new `[Peer]` block to `/etc/wireguard/wg0.conf` with its PublicKey and AllowedIPs (e.g. `10.0.0.11/32`).
3. Restart WireGuard on the VPS:

```bash
sudo wg-quick down wg0 && sudo wg-quick up wg0
```