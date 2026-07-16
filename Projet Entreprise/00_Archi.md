

![[file_00000000123871f8b6b3da6b3a886653.png]]
```mermaid
flowchart TD
    INTERNET["☁️ INTERNET\n203.0.113.2/30\nWAN simulé RFC 5737"]

    subgraph FW["🔥 pfSense — Pare-feu central"]
        direction TB
        FW_INFO["NAT · 802.1Q · Snort IDS · DENY BY DEFAULT\nWAN · DMZ · LAN Trunk · VPN · MGMT"]
    end

    subgraph DMZ_ZONE["Zone DMZ — 192.168.50.0/24"]
        APACHE_DMZ["🌐 Apache DMZ\n192.168.50.10\nHTTPS :443"]
        TOMCAT_DMZ["🐱 Tomcat DMZ\n192.168.50.20\nHTTPS :8443"]
    end

    subgraph L3["⬡ Switch L3 Cisco\nVLANs · SVI · ACL"]
    end

    subgraph VPN_ZONE["🔐 VPN OpenVPN\n10.8.0.0/24"]
        VPN_LAPTOP["💻 Laptop\n10.8.0.x"]
        VPN_MOBILE["📱 Mobile\n10.8.0.x"]
    end

    subgraph MGMT_ZONE["⚙️ VLAN 99 — MGMT\n192.168.99.0/24"]
        ADMIN_CONSOLE["🖥️ Admin Console\n192.168.99.10\nSSH → Cisco · pfSense"]
    end

    subgraph VLAN10["VLAN 10 — ADMIN\n192.168.10.0/24"]
        PC_ADMIN1["💻 PC Admin 1\n192.168.10.10"]
        PC_ADMIN2["💻 PC Admin 2\n192.168.10.11"]
    end

    subgraph VLAN20["VLAN 20 — USERS\n192.168.20.0/24"]
        PC_USER1["🖥️ PC User 1\n192.168.20.10"]
        PC_USER2["🖥️ PC User 2\n192.168.20.11"]
    end

    subgraph VLAN30["VLAN 30 — SERVERS\n192.168.30.0/24"]
        AD["🪟 AD / DNS\nWindows Server\n192.168.30.10"]
        MYSQL["🗄️ MySQL\n192.168.30.20\nPort 3306"]
        APACHE_INT["🌐 Apache Interne\n192.168.30.30\nHTTPS :443"]
        ZABBIX["📊 Zabbix + Grafana\n192.168.30.40\nSNMP · Syslog"]
    end

    subgraph VLAN40["VLAN 40 — GUESTS\n192.168.40.0/24 — Isolé"]
        GUEST_PC["💻 Guest PC\n192.168.40.10"]
        GUEST_MOB["📱 Guest Mobile\n192.168.40.11"]
    end

    INTERNET -->|"WAN 203.0.113.2/30"| FW
    FW -->|"DMZ 192.168.50.1"| DMZ_ZONE
    FW -->|"802.1Q Trunk"| L3
    FW -->|"tun0 10.8.0.1"| VPN_ZONE
    FW -->|"VLAN 99 192.168.99.1"| MGMT_ZONE
    L3 --- VLAN10
    L3 --- VLAN20
    L3 --- VLAN30
    L3 --- VLAN40

    VPN_ZONE -->|"✅ SERVERS :80/443"| VLAN30
    VPN_ZONE -->|"❌ DENY"| VLAN40

    MGMT_ZONE -->|"✅ SSH :22 / HTTPS :443"| FW
    MGMT_ZONE -->|"✅ SSH :22"| L3

    VLAN10 -->|"✅ Accès total"| VLAN30
    VLAN20 -->|"✅ :80/:443 uniquement"| VLAN30
    VLAN20 -->|"✅ :80/:443"| DMZ_ZONE
    VLAN20 -->|"❌ DENY :3306"| MYSQL
    VLAN40 -->|"❌ DENY → LAN"| VLAN10
    VLAN40 -->|"✅ :80/:443 WAN"| INTERNET

    APACHE_DMZ -. "SNMP/Syslog" .-> ZABBIX
    TOMCAT_DMZ -. "SNMP/Syslog" .-> ZABBIX
    AD -. "Agent Zabbix" .-> ZABBIX
    MYSQL -. "Agent Zabbix" .-> ZABBIX
```