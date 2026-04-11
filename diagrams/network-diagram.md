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
