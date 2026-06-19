<div align="center">
    <h2>
    <a href="https://ae3.ch/adguard-home-docker-with-dns-over-https-and-traefik/">
        <picture>
            <img alt="Adguard Logo" src="https://images.r2.uvewe.my.id/github/adguard.png" width="250">
        </picture>
    </a>
    </h2>
</div>

![Static Badge](https://img.shields.io/badge/Adguard-self%20hosted-brightgreen?style=for-the-badge&logo=adguard&logoColor=green&label=Adguard)

After finishing setting up Traefik, I continued to set up Adguard. I use it to prevent malware, f\*cking ads, and as a DNS Server. This installations will use Traefik as a reverse proxy and also use a secure DNS-over-HTTPS connections.

## Utility Overview

- Blocking malware site and f\*cking ads
- Managing DNS Server
- Providing secure DNS-over-HTTPS connections

## Requirements

If you've followed the Traefik installation before, congrats, you can skip this step. If not, you need to install Docker. You can follow this link to install Docker:

- https://github.com/uvewexyz/traefik/blob/main/README.md#requirements
- https://docs.docker.com/engine/install/ubuntu/#installation-methods

## Contents

- [Utility Overview](#utility-overview)
- [Requirements](#requirements)
- [Contents](#contents)
- [Disable default DNS server](#disable-default-dns-server)
- [Set Up AdGuard on local machine](#set-up-adguard-on-local-machine)
- [Set Up AdGuard on VPS (with public IP)](#set-up-adguard-on-vps-with-public-ip)
- [References](#references)

## Disable default DNS server

As a default port 53 already used by local DNS on machine, it is **systemd-resolved**. The effect is preventing AdGuard to bind 127.0.0.1:53. You can see this by running:

```bash
sudo lsof -i :53
```

The output should be similar to:

```bash
COMMAND     PID            USER  FD TYPE DEVICE SIZE/OFF NODE NAME
systemd-r 14542 systemd-resolve 13u IPv4 86178       0t0  UDP 127.0.0.53:domain
systemd-r 14542 systemd-resolve 14u IPv4 86179       0t0  TCP 127.0.0.53:domain
```

To fix that problem, you can follow the instructions below:

1. Adjust the **resolved.conf** file
   ```bash
   vim /etc/systemd/resolved.conf
   ```
   Uncomment **DNSStubListener** and give value **no**, then update **DNS server address** like below
   ```conf
   [Resolve]
   DNS=127.0.0.1
   DNSStubListener=no
   ```
2. Activate another **resolv.conf** file
   ```bash
   sudo mv /etc/resolv.conf /etc/resolv.conf.backup
   sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
   ```
3. Restart **systemd-resolved** service
   ```bash
   sudo systemctl reload-or-restart systemd-resolved
   ```
4. Finish

## Set Up AdGuard on local machine

1. Clone this repository

   ```bash
   git clone https://github.com/uvewexyz/adguard.git
   ```

2. Enter the `adguard` directory. Inside this directory there are `.env.example` and `docker-compose.yaml`

3. Create 2 directory to store the AdGuard configuration and data

   ```bash
   mkdir conf work
   ```

4. After that, change this line on the AdGuard `docker-compose.yaml` with your amazing subdomain

   ```yaml
   - "traefik.http.routers.adguard.rule=Host(`adguard.example.com`)"
   ```
   ```yaml
   - "traefik.tcp.routers.adguard-dot.rule=HostSNI(`adguard.example.com`)"
   ```

5. For the first installation, you must set this parameter to **3000**. Because to access the AdGuard webUI through this port

   ```yaml
   - "traefik.http.services.adguard.loadbalancer.server.port=3000"
   ```

6. let's go to deploy. Run the command below:

   ```bash
   docker compose -f ~/adguard/docker-compose.yaml up -d
   ```

7. Visit AdGuard domain with port 3000 and finish to initial setup

   ```bash
   adguard.example.com:3000
   ```

   ![First time adguard webUI](https://cdn.simplehomelab.com/cdn-cgi/imagedelivery/wkKm8Mh7QuZH3PV650Dpzg/www.simplehomelab.com/2022/01/14-agh-setup-welcome.webp/w=9999)

8. In the initial setup, you will configure the adguard access port, which defaults to 80. You can change this port to any other

9.  After completing the initial setup, change the port access as per the initial setup. Example:

    ```bash
    - "traefik.http.services.adguard.loadbalancer.server.port=8887"
    ```

10. Restart or reboot your AdGuard container

    ```bash
    docker compose -f ~/adguard/docker-compose.yaml up -d
    ```
    Or you can use, this command
    ```bash
    docker restart adguard
    ```

    Access AdGuard again and enter with your login credential

    ```bash
    adguard.example.com
    ```

11. Setting DNS-over-HTTPS on AdGuard. Since we use Traefik to handle SSL cert, AdGuard need to adjustment configurations. Edit this file
    ```bash
    vim ~/adguard/conf/AdGuardHome.yaml
    ```
    Search with keyword `tls:` on that file
    ```yaml
    tls:
      enabled: true
      server_name: adguard.example.com
      force_https: false
      port_https: 443
      port_dns_over_tls: 853
      port_dns_over_quic: 784
      port_dnscrypt: 0
      dnscrypt_config_file: ""
      allow_unencrypted_doh: true
      strict_sni_check: false
      certificate_chain: ""
      private_key: ""
      certificate_path: ""
      private_key_path: ""
    ```
12. Finally, you complete to install AdGuard on local machine

13. If you wanna check log the container, you can following this command
    ```bash
    docker logs -f adguard
    ```
    Other checking methods
    ```bash
    nslookup adguard.example.com
    ```

## Set Up AdGuard on VPS (with public IP)

1. This installation is the same as the [**Set Up AdGuard on local machine**](#set-up-adguard-on-local-machine) tutorial. But, you need to add some configurations on the Traefik docker compose and configuration file

2. Add port **853** inside the Traefik `docker-compose.yaml` to open DNS-over-TLS connection

   ```yaml
   ports:
     - "80:80"
     - "443:443"
     - "853:853" #DOT port added
   ```

   Add some labels on the AdGuard `docker-compose.yaml` as well

   ```yaml
      - "traefik.tcp.routers.adguard-dot.entrypoints=dot"
      - "traefik.tcp.routers.adguard-dot.rule=HostSNI(`adguard.example.com`)"
      - "traefik.tcp.routers.adguard-dot.tls=true"
      - "traefik.tcp.routers.adguard-dot.tls.certresolver=le"
      - "traefik.tcp.routers.adguard-dot.service=adguard-dot"
      - "traefik.tcp.services.adguard-dot.loadbalancer.server.port=53"
   ```

3. And also add in the `traefik.yaml`, you can find that file on `traefik/conf/`
   ```yaml
   entryPoints:
     web:
       address: ":80"
       http:
         redirections:
           entryPoint:
             to: websecure
             scheme: https
             permanent: true
     websecure:
       address: ":443"
       http:
         tls: {}
     dot:
       address: ":853" # DOT port added
   ```
4. Reapply the Traefik configuration with run this command

   ```bash
   docker compose -f ~/traefik/docker-compose.yaml up -d
   ```
   ```bash
   docker restart adguard
   ```
   ```bash
   docker restart traefik
   ```

5. Finish, you can use AdGuard to block stupid ads

## References

- https://ae3.ch/adguard-home-docker-with-dns-over-https-and-traefik/
- https://gist.github.com/diyfr/e115a82027fe45a9abf0ff4d578b111f
- https://adguard-dns.io/kb/adguard-home/faq/#bindinuse
- https://medium.com/@codyrwaits/installing-adguard-home-in-my-home-lab-648393f6064f
- https://www.simplehomelab.com/adguard-home-docker-compose-guide/
- https://www.youtube.com/watch?v=Xr4WMJx3bfQ
- https://dns.sb/dot/linux/
