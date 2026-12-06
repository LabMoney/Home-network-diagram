# Home-network-diagram
Set up a home network diagram - router, devices, IP
```mermaid
graph TD
    %% ===== INTERNET / ISP =====
    ISP[🌐 Internet / ISP]

    %% ===== NETWORK HARDWARE =====
    Modem[📡 Modem]
    Router[📶 Router / Firewall<br/>🔒 IPS Enabled]

    %% ===== DEVICES =====
    PC[🖥️ Gaming PC]
    Laptop[💻 Coding Laptop]
    Phone[📱 Phone]
    Console[🎮 Console]

    %% ===== CONNECTIONS =====
    ISP --> Modem
    Modem --> Router
    Router -->|Ethernet| PC
    Router -->|Wi-Fi| Laptop
    Router -->|Wi-Fi| Phone
    Router -->|Wi-Fi| Console

    %% ===== STYLING =====
    classDef internet fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef hardware fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef devices fill:#e8f5e9,stroke:#388e3c,stroke-width:2px

    class ISP internet
    class Modem,Router hardware
    class PC,Laptop,Phone,Console devices
```
