# Firewall FortiGate — NGFW con Políticas de Seguridad Avanzadas

**Asignatura:** Seguridad en Redes

**Estudiante:** Roberto Faxas

**Matrícula:** 2023-0348

**Profesor:** Jonathan Esteban Rondón

**Fecha:** 3/13/2025

**Link del video:** [https://youtu.be/wCH1bVH7G38](https://youtu.be/wCH1bVH7G38)

---

## Tabla de Contenidos
- [Descripción General](#-descripción-general)
- [Topología del Laboratorio](#-topología-del-laboratorio)
- [Direccionamiento IP](#-direccionamiento-ip)
- [Configuración por Sección](#-configuración-por-sección)
- [Políticas de Seguridad](#-políticas-de-seguridad)
- [Verificación](#-verificación)
- [Resumen de Requisitos Cumplidos](#-resumen-de-requisitos-cumplidos)

---

## Descripción General

Este laboratorio implementa una red empresarial con **FortiGate 7.6.6** como firewall NGFW (Next Generation Firewall) en GNS3. La solución incluye segmentación de red, control de acceso granular, inspección de tráfico en capa 7 y protección avanzada contra amenazas.

### Objetivos de la red

- Proveer acceso a Internet a los usuarios de la LAN con NAT
- Segmentar la red en LAN de usuarios y LAN de servidores
- Permitir únicamente tráfico HTTP desde usuarios hacia servidores
- Bloquear redes sociales, llamadas de WhatsApp y dominios de itla.edu.do
- Detectar y bloquear escaneos de red (Nmap, port scanning)
- Aplicar protección WAF al servidor web

### ¿Cómo funciona el flujo de tráfico?

```
PC1/PC2/Kali → Switch1 → FortiGate port2 → [Inspección UTM] → port1 → Internet
                                          → [HTTP only + WAF] → port3 → Servidores
```

> **NOTA:** FortiGate evalúa las políticas de arriba hacia abajo (first-match). La política 2 permite HTTP hacia servidores y la política 3 deniega todo lo demás.

> **ADVERTENCIA:** Estas configuraciones están diseñadas **EXCLUSIVAMENTE** para fines educativos en entornos simulados con **GNS3**.

---

## Topología del Laboratorio

```
                          +----------+
                          |  Cloud1  |
                          |  (NAT)   |
                          +----+-----+
                               |
                            port1 (WAN - DHCP)
                          +----+-----+
                          |FortiGate |
                          | 7.6.6    |
                          +--+----+--+
                   port2  /          \  port3
           192.168.10.1/25            10.10.10.1/28
                        /              \
               +--------+              +--------+
               | Switch1|              | Switch2|
               +--+--+--+              +---+----+
                  |  |  |                  |  |
                 PC1 PC2 Kali            PC3  PC4
               DHCP DHCP DHCP      10.10.10.2 10.10.10.3
                                   (Web Srv)  (DB Srv)
```

### Dispositivos en GNS3

| Dispositivo | Imagen GNS3 | Rol |
|---|---|---|
| FortiGate 7.6.6 | FGT_VM64_KVM-v7.6.6 | Firewall NGFW |
| Cloud1 | NAT (GNS3 built-in) | Salida a Internet |
| Switch1 | Ethernet switch | Conmutador LAN Usuarios |
| Switch2 | Ethernet switch | Conmutador LAN Servidores |
| PC1, PC2 | VPCS | Usuarios (DHCP) |
| Kali Linux | kali-linux | Usuario / Atacante |
| PC3 | VPCS | Servidor Web |
| PC4 | VPCS | Servidor DB |

---

## Direccionamiento IP

### Interfaces FortiGate

| Interfaz | Alias | IP / Modo | Descripción |
|---|---|---|---|
| port1 | WAN | DHCP automático | Conexión a Internet (Cloud1/NAT) |
| port2 | LAN-Usuarios | 192.168.10.1 / 255.255.255.128 | Gateway LAN usuarios (/25) |
| port3 | LAN-Servidores | 10.10.10.1 / 255.255.255.240 | Gateway LAN servidores (/28) |

### Dispositivos Finales

| Dispositivo | IP | Gateway | Método |
|---|---|---|---|
| PC1 | 192.168.10.10–120 | 192.168.10.1 | DHCP |
| PC2 | 192.168.10.10–120 | 192.168.10.1 | DHCP |
| Kali Linux | 192.168.10.10–120 | 192.168.10.1 | DHCP |
| PC3 (Web Server) | 10.10.10.2 / 28 | 10.10.10.1 | Estático |
| PC4 (DB Server) | 10.10.10.3 / 28 | 10.10.10.1 | Estático |

### Rangos de Red

| Red | Rango | Broadcast | Hosts disponibles |
|---|---|---|---|
| LAN Usuarios | 192.168.10.0 /25 | 192.168.10.127 | 126 hosts |
| LAN Servidores | 10.10.10.0 /28 | 10.10.10.15 | 14 hosts |

---

## Configuración por Sección

### 1. Interfaces

```bash
config system interface
    edit "port1"
        set mode dhcp
        set allowaccess ping https ssh
        set alias "WAN"
    next
    edit "port2"
        set ip 192.168.10.1 255.255.255.128
        set allowaccess ping https ssh
        set alias "LAN-Usuarios"
    next
    edit "port3"
        set ip 10.10.10.1 255.255.255.240
        set allowaccess ping
        set alias "LAN-Servidores"
    next
end
```

### 2. DHCP para LAN de Usuarios

```bash
config system dhcp server
    edit 1
        set status enable
        set interface "port2"
        set default-gateway 192.168.10.1
        set netmask 255.255.255.128
        set dns-service specify
        set dns-server1 8.8.8.8
        set dns-server2 1.1.1.1
        set vci-match disable
        config ip-range
            edit 1
                set start-ip 192.168.10.10
                set end-ip 192.168.10.120
            next
        end
    next
end
```

> **Nota:** `set vci-match disable` es obligatorio — sin esto el DHCP solo responde a equipos Fortinet y los VPCS no reciben IP.

### 3. Ruta por Defecto

```bash
config router static
    edit 1
        set device "port1"
        set gateway 0.0.0.0
    next
end
```

### 4. IPs Estáticas en Servidores (VPCS)

```bash
# PC3 — Servidor Web
ip 10.10.10.2 255.255.255.240 10.10.10.1

# PC4 — Servidor DB
ip 10.10.10.3 255.255.255.240 10.10.10.1
```

---

## Políticas de Seguridad

### Web Filter — Redes Sociales + itla.edu.do

#### Paso 1: Tabla de URLs bloqueadas

```bash
config webfilter urlfilter
    edit 1
        set name "URLs-Bloqueadas"
        config entries
            edit 1
                set url "*.itla.edu.do"
                set type wildcard
                set action block
            next
            edit 2
                set url "itla.edu.do"
                set type simple
                set action block
            next
            edit 3
                set url "*.tiktok.com"
                set type wildcard
                set action block
            next
        end
    next
end
```

#### Paso 2: Perfil Web Filter

```bash
config webfilter profile
    edit "WF-LAN-U"
        set urlfilter-table 1
        config ftgd-wf
            config filters
                edit 1
                    set category 56
                    set action block
                next
            end
        end
        set log-all-url enable
    next
end
```

> **Categoría 56** = Social Networking (Facebook, Instagram, X/Twitter). El `type wildcard` en `*.itla.edu.do` bloquea automáticamente todos los subdominios.

---

### DNS Filter — Bloqueo a nivel DNS de itla.edu.do

#### Paso 1: Tabla de dominios

```bash
config dnsfilter domain-filter
    edit 1
        set name "Dominios-Bloqueados"
        config entries
            edit 1
                set domain "itla.edu.do"
                set type wildcard
                set action block
            next
        end
    next
end
```

#### Paso 2: Perfil DNS Filter

```bash
config dnsfilter profile
    edit "DNS-LAN-U"
        config domain-filter
            set domain-filter-table 1
        end
        set log-all-domain enable
    next
end
```

---

### Application Control — Bloquear llamadas WhatsApp

```bash
config application list
    edit "AC-LAN-U"
        config entries
            edit 1
                set application 15832
                set action block
            next
            edit 2
                set application 34050
                set action block
            next
        end
        set other-application-action pass
    next
end
```

> App ID 15832 = WhatsApp Voice Call. App ID 34050 = WhatsApp Video Call.

---

### IPS — Detección y Bloqueo de Escaners de Red

```bash
config ips sensor
    edit "IPS-AntiScan"
        config entries
            edit 1
                set rule 4616
                set action block
            next
            edit 2
                set rule 4617
                set action block
            next
            edit 3
                set rule 16808
                set action block
            next
            edit 4
                set rule 18463
                set action block
            next
        end
    next
end
```

> Regla 4616/4617 = Nmap TCP/UDP Scan. Regla 16808 = Network Scan Detection. Regla 18463 = Port Scan General.

---

### WAF — Protección al Servidor Web

```bash
config waf profile
    edit "WAF-Web"
        config signature
            set status enable
            set main-class-action block
        end
        config constraint
            set header-length status enable
            set url-param-length status enable
        end
        config method
            set status enable
            set default-allowed-methods "get" "post" "head"
        end
    next
end
```

---

### Políticas de Firewall

```bash
config firewall policy

    edit 1
        set name "LAN-U-to-Internet"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set nat enable
        set schedule "always"
        set service "ALL"
        set utm-status enable
        set webfilter-profile "WF-LAN-U"
        set dnsfilter-profile "DNS-LAN-U"
        set application-list "AC-LAN-U"
        set ips-sensor "IPS-AntiScan"
    next

    edit 2
        set name "LAN-U-to-LAN-S-HTTP-only"
        set srcintf "port2"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTP"
        set utm-status enable
        set inspection-mode proxy
        set ips-sensor "IPS-AntiScan"
    next

    edit 3
        set name "BLOCK-LAN-U-to-LAN-S"
        set srcintf "port2"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action deny
        set schedule "always"
        set service "ALL"
        set logtraffic all
    next

end
```

### Orden y lógica de las políticas

| # | Nombre | Src → Dst | Servicio | Acción | Perfiles UTM |
|---|---|---|---|---|---|
| 1 | LAN-U-to-Internet | port2 → port1 | ALL | ACCEPT + NAT | WF + DNS + AppCtrl + IPS |
| 2 | LAN-U-to-LAN-S-HTTP-only | port2 → port3 | HTTP | ACCEPT | IPS (WAF via proxy) |
| 3 | BLOCK-LAN-U-to-LAN-S | port2 → port3 | ALL | DENY | Log all |

---

## Verificación

### Verificar interfaces y direcciones

```bash
show system interface
get system interface physical
```

### Verificar DHCP activo

```bash
show system dhcp server
get system dhcp status
```

### Verificar ruta por defecto

```bash
get router info routing-table all
# Debe aparecer: S* 0.0.0.0/0 via port1
```

### Verificar acceso a Internet (NAT)

```bash
# Desde FortiGate
execute ping 8.8.8.8

# Desde VPCS (PC1/PC2)
ping 8.8.8.8
```

### Verificar que solo HTTP pasa hacia servidores

```bash
# Desde PC1 o PC2 — debe funcionar (HTTP puerto 80)
telnet 10.10.10.2 80

# Desde PC1 o PC2 — debe ser bloqueado
ping 10.10.10.2
telnet 10.10.10.2 443
```

### Verificar bloqueo de itla.edu.do

```bash
# Desde Kali Linux — debe ser bloqueado
curl http://itla.edu.do
curl http://www.itla.edu.do
```

### Verificar bloqueo de escaners (desde Kali)

```bash
nmap -sS 10.10.10.2
# FortiGate debe bloquear y registrar el escaneo
```

Verificar en los logs:

```bash
execute log filter category 4
execute log display
```

### Verificar todas las políticas

```bash
show firewall policy
```

### Verificar perfiles UTM

```bash
show webfilter profile WF-LAN-U
show webfilter urlfilter
show dnsfilter profile DNS-LAN-U
show application list AC-LAN-U
show ips sensor IPS-AntiScan
show waf profile WAF-Web
```

---

## Resumen de Requisitos Cumplidos

| Requisito | Configuración | Estado |
|---|---|---|
| Acceso a Internet | Política 1 + NAT en port1 | ✅ |
| LAN Usuarios /25 | port2: 192.168.10.0/25 | ✅ |
| LAN Servidores /28 | port3: 10.10.10.0/28 | ✅ |
| IP en interfaces | port1 DHCP · port2 · port3 configurados | ✅ |
| DHCP en LAN Usuarios | Pool .10–.120 en port2 | ✅ |
| Ruta por defecto | `ip route 0.0.0.0 device port1` | ✅ |
| NAT | `set nat enable` en política 1 | ✅ |
| Solo HTTP a servidores | Política 2 service HTTP · Política 3 DENY all | ✅ |
| Bloquear redes sociales | WebFilter categoría 56 | ✅ |
| Bloquear llamadas WhatsApp | AppControl IDs 15832 y 34050 | ✅ |
| Bloquear itla.edu.do | WebFilter URL wildcard + DNSFilter | ✅ |
| Detectar/bloquear escaners | IPS sensor reglas 4616/4617/16808/18463 | ✅ |
| WAF en servidor Web | WAF profile en política 2 (proxy mode) | ✅ |

---

## Requisitos del Laboratorio

- GNS3 2.2 o superior
- FortiGate VM64 KVM v7.6.6 (imagen `.qcow2`)
- Mínimo 2 vCPU y 2048 MB RAM para FortiGate
- VPCS (incluido en GNS3)
- Kali Linux VM (disponible en GNS3 appliances)
- Ethernet switch (incluido en GNS3)
- NAT cloud (incluido en GNS3)

---

*Autor: Roberto Faxas — Matrícula: 2023-0348*  
*Fecha: 2025*
