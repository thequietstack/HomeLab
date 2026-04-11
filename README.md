# HomeLab

This repo documents my home lab. The hardware, the network, the services, and the stuff that broke along the way. It's primarily a place for me to dump info that I'm sure I would forget in a matter of days. Everything lives on top of my desk, not a rack.

---

## Hardware

| Device | Role | Hardware |
|--------|------|-------|
| Old Gaming PC 1 | Hypervisor (Proxmox) | Ryzen 9 5900x, Intel Arc Pro B50, 32GB RAM |
| Desktop | Daily driver / AI inference | Ryzen 7 7800x3D, RTX 3080 Ti, 32GB RAM |
| Old Gaming PC 2 | NAS (TrueNAS) | i5 7500, 2×20TB Seagate Exos (ZFS mirror) 32GB RAM |
| Raspberry Pi 5 | Home Assistant | ZBT-2 Zigbee dongle (ZHA) |
| MikroTik Switch | Core switching | 10Gb uplinks |
| Dell OptiPlex | Router / Firewall (OpnSense) | i5 6500, 8GB RAM |

---

## Network

### Topology

OPNsense handles routing and firewall. MikroTik handles switching with the 2 10Gb SFP+ being used for the Proxmox host and NAS. Everything is VLAN-segmented:

| VLAN | Subnet | Purpose |
|------|--------|---------|
| Trusted | `10.10.20.0/24` | Personal devices. (Desktops, laptops, phones) |
| Servers | `10.10.30.0/24` | Proxmox VMs, NAS |
| IoT | `10.10.40.0/24` | Smart home devices, cameras |
| Guest | `10.10.50.0/24` | Guest Wi-Fi |

Inter-VLAN traffic is locked down by default. IoT devices can't talk to trusted clients. Servers are accessible from trusted but not from IoT or guest. The usual stuff.

```mermaid
graph TD
    Internet([Internet]) --> OPNsense[OPNsense\nDell OptiPlex\ni5 6500]
    OPNsense --> MikroTik[MikroTik Switch\n10Gb SFP+]

    subgraph Trusted ["Trusted — 10.10.20.0/24"]
        Desktop[Desktop\nRyzen 7 7800x3D\nRTX 3080 Ti]
        WifeDesktop[Wife's Desktop]
        PersonalDevices[Laptops / Phones\nvia Trusted SSID]
    end

    subgraph Servers ["Servers — 10.10.30.0/24"]
        Proxmox[Proxmox Host\nRyzen 9 5900x\nArc Pro B50]
        TrueNAS[TrueNAS\ni5 7500\n2×20TB ZFS Mirror]
        Proxmox --- ComfyUI[ComfyUI VM\nIPEX-LLM + Immich]
        Proxmox --- UnifiCT[Unifi OS CT]
    end

    subgraph IoT ["IoT — 10.10.40.0/24"]
        Pi5[Raspberry Pi 5\nHome Assistant + ZHA]
        IoTDevices[IoT Devices\nKajplats / Doorbell]
    end

    subgraph Guest ["Guest — 10.10.50.0/24"]
        GuestDevices[Guest Devices]
    end

    MikroTik -->|10Gb SFP+| Proxmox
    MikroTik -->|10Gb SFP+| TrueNAS
    MikroTik --> Desktop
    MikroTik --> WifeDesktop
    MikroTik --> Pi5
    MikroTik --> UnifiAP[Unifi AP]

    UnifiAP -.->|Trusted SSID| PersonalDevices
    UnifiAP -.->|IoT SSID| IoTDevices
    UnifiAP -.->|Guest SSID| GuestDevices
    UnifiCT -.->|Manages| UnifiAP

    classDef trusted fill:#2563eb,stroke:#1e40af,color:#fff
    classDef servers fill:#16a34a,stroke:#166534,color:#fff
    classDef iot fill:#d97706,stroke:#92400e,color:#fff
    classDef guest fill:#9333ea,stroke:#6b21a8,color:#fff
    classDef infra fill:#475569,stroke:#1e293b,color:#fff

    class Desktop,WifeDesktop,PersonalDevices trusted
    class Proxmox,TrueNAS,ComfyUI,UnifiCT servers
    class Pi5,IoTDevices iot
    class GuestDevices guest
    class OPNsense,MikroTik,UnifiAP,Internet infra

    style Trusted fill:#2563eb15,stroke:#2563eb
    style Servers fill:#16a34a15,stroke:#16a34a
    style IoT fill:#d9770615,stroke:#d97706
    style Guest fill:#9333ea15,stroke:#9333ea
```


### DNS & Ad Blocking

Unbound on OPNsense with DNS-based ad blocking. No Pi-hole this time. It works well enough and keeps everything consolidated on the firewall.

### VPN

ProtonVPN for outbound privacy on select devices. Worth noting: ProtonVPN's "Allow LAN connections" setting didn't work for me. That is explained more further down.

---

## Virtualization - Proxmox

The Proxmox host runs the bulk of the services. GPU passthrough is configured for the Intel Arc Pro B50, which handles image generation and some ML workloads.

### VM / Container Inventory

| VM/CT | Purpose | GPU Passthrough? |
|-------|-----|---------|
| Ubuntu VM | ComfyUI (Stable Diffusion IPEX-LLM), Immich (Photo management) | Yes |
| Unifi OS Server CT | Manages my single Unifi AP | No |

---

## Storage - TrueNAS

Two 20TB Seagate Exos drives in a ZFS mirror.

- **Pool**: Single vdev, mirror
- **Shares**: SMB share for general file sharing to trusted Window devices, ZFS to everything else.
- **Snapshots**: Automated daily, retained for 30 days
- **Scrubs**: Monthly

### The SMB + ProtonVPN Conflict

I found that if ProtonVPN is active on a client, SMB mounts to TrueNAS will fail unless you configure split tunneling to exclude local subnets. This bit me for longer than I'd like to admit. ProtonVPN routes everything through the tunnel by default, including LAN traffic. The fix is straightforward once you know what's happening, but the symptoms (mount just hangs, no useful error) are not obvious.

---

## AI / ML Stack

Everything runs locally! This is the part I've probably spend the most time with. Working with the Intel Battlemage GPU has been a bit of a struggle but I'm sure it's at least partially my fault.

### LLM Inference - Ollama + Open WebUI (RTX 3080 Ti)

Runs on the Windows desktop natively. Current model rotation.... well its not much of a rotation at the moment. Gemma 4 has blown all the previous models I have ran out of the water. Specifically at the moment I am using gemma-4-26B-A4B-it.i1-Q4_K_M.

Ollama is straightforward to set up and Open WebUI gives you a clean chat interface on top of it. The 3080 Ti handles quantized models well and performance is more than adequate for single-user inference.

### Image Generation - ComfyUI (Intel Arc Pro B50)

Stable Diffusion via ComfyUI running on the Arc Pro B50 through IPEX-LLM in a Proxmox VM. This was not a smooth setup. Intel's software stack for Battlemage is... work in progress. Expect to fight with driver compatibility, IPEX-LLM version pinning, and opaque error messages.

That said, once it's working, it works. The Arc B50 handles SDXL fine for my purposes.

### Photo Management - Immich

Self-hosted Google Photos replacement. Runs in a Proxmox VM with OpenVINO acceleration on the Arc B50 for face recognition and smart search.

Same Battlemage caveat applies, OpenVINO support for Arc required some manual intervention to get running. The Immich docs assume you're on a more mainstream Intel GPU.

### Upscaling - Upscayl

Desktop app with custom ESRGAN models. Primarily used for upscaling old or low-res photos. The built-in models are fine for general use, but custom-trained ESRGAN models produce noticeably better results on faces.

---

## Home Automation - Home Assistant

Running on a Raspberry Pi 5 with a ZBT-2 dongle for Zigbee (ZHA integration).

### Devices

- **IKEA Kajplats** - Zigbee bulbs, paired directly via ZHA. Reliable, cheap, good color temp range.
- **Reolink Video Doorbell** - Wired, local-only. No cloud subscription. Streams to HA.

### Thread / Matter: A Postmortem

I spent a non-trivial amount of time trying to get Thread-only IKEA devices (Timmerflotte) working through an OTBR setup with a second ZBT-2. It didn't work, and here's why:

1. **OTBR mDNS routing to Docker veth** - The OpenThread Border Router add-on was sending mDNS multicast packets to Docker's internal bridge interface instead of the host network. Thread device discovery never worked because the packets couldn't route out.
2. **ISP IPv6 not available** - My ISP (Fastel) doesn't provide WAN IPv6, which broke NAT64 and the SLAAC/router advertisements Thread depends on. The OTBR logs showed DUA registration failures and missing IPv6 routes as a result.
3. **Missing OPNsense firewall rules** - Matter autodiscovery (ports 5540-5541) and mDNS (port 5353 for both IPv4 and IPv6 multicast) weren't permitted through OPNsense. ICMPv6 wasn't being passed either, which is required for neighbor/router advertisements.
4. **Thread-only devices have no fallback** - The Kajplats bulbs could be power-cycled 12 times to force Zigbee pairing mode. The Timmerflotte sensor is Thread-only with no Zigbee fallback, so when Thread commissioning fails, you're stuck.

Even after eliminating any cross-VLAN issues by putting my phone on the same IoT VLAN as HA and the border router, commissioning still failed with "can't connect to thread network." The problems were in the IPv6 and mDNS stack, not VLAN segmentation itself.

**Bottom line**: Thread/Matter is not ready if your ISP doesn't support IPv6 and you're running anything beyond a stock consumer router. I abandoned all Thread-only devices and switched everything to Zigbee via ZHA. It paired in seconds.

---

## Lessons Learned

A running list of things that were harder than they should have been.

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| SMB shares inaccessible | ProtonVPN routing all traffic including LAN | Split tunnel to exclude local subnets |
| IPEX-LLM crashes on Arc B50 | Battlemage driver/software version mismatch | Pin specific driver + IPEX-LLM versions |
| Immich OpenVINO not accelerating | Arc Battlemage not recognized by default OpenVINO build | Manual OpenVINO configuration for Battlemage |
| Thread devices won't commission | ISP IPv6 + VLAN + mDNS multicast issues | Abandoned Thread, switched to Zigbee |
| OTBR mDNS discovery failing | Multicast doesn't cross VLAN boundaries by default | Would need mDNS relay; not worth the complexity |
| Unbound DNS not blocking ads | Missing blocklist configuration | Added blocklist sources to Unbound config |

---

## Potential Repo Structure

```
homelab/
├── README.md
├── docs/
│   ├── network.md
│   ├── proxmox.md
│   ├── storage.md
│   ├── ai-inference.md
│   ├── home-assistant.md
│   └── lessons-learned.md
├── configs/              # Sanitized, no secrets
│   ├── opnsense/
│   ├── mikrotik/
│   ├── proxmox/
│   └── home-assistant/
├── diagrams/
├── scripts/
└── LICENSE
```

---

## What's Next

- [ ] Jellyfin setup
- [ ] Monitoring / observability stack (Grafana + Prometheus, probably)
- [ ] Automated Proxmox VM backups to TrueNAS
- [ ] HA dashboard for air quality + humidity tracking
- [ ] Mermaid network topology diagram
- [ ] Export and sanitize config files

---
