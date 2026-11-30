# Module V -- Diagram Reference

These editable Mermaid diagrams are also included in the main notes. Use
a Markdown preview extension with Mermaid support in VS Code.

## HomeRF Layer View

``` mermaid
flowchart TB
    A["Upper Layers<br/>TCP / UDP / IP / Applications"]
    B["HomeRF MAC Layer<br/>TDMA for voice<br/>CSMA/CA for data"]
    C["HomeRF Physical Layer (PHY)<br/>2.4 GHz band<br/>FHSS radio transmission"]
    D["Wireless Medium"]
    A <--> B
    B <--> C
    C <--> D
```

## Bluetooth Protocol Architecture

``` mermaid
flowchart TB
    A["Applications and Profiles"]
    B["Application Protocols<br/>OBEX, TCS, AT Commands"]
    C["RFCOMM / SDP"]
    D["L2CAP"]
    E["HCI"]
    F["LMP"]
    G["Baseband / Link Controller"]
    H["Bluetooth Radio"]
    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F
    F <--> G
    G <--> H
```

## Firewall

``` mermaid
flowchart LR
    A["Internet<br/>Untrusted Network"] --> B["Firewall<br/>Traffic Filtering"]
    B --> C["Internal Network<br/>Trusted Devices"]
    B -. "Blocks unauthorized traffic" .-> D["Blocked Traffic"]
```

## Wireless Home Network

``` mermaid
flowchart TB
    A["Home Wi-Fi Router"]
    A --- B["Laptop"]
    A --- C["Smartphone"]
    A --- D["Smart TV"]
    A --- E["Printer"]
    A --- F["Smart Home Hub"]
    F --- G["Sensors and Smart Lights"]
```

## HIPERLAN/2 Protocol Stack

``` mermaid
flowchart TB
    A["Higher Layers<br/>IP, Ethernet and other network protocols"]
    B["Convergence Layer (CL)<br/>SSCS, Common Part, SAR"]
    C["Data Link Control (DLC)<br/>RLC, Error Control, MAC"]
    D["Physical Layer (PHY)<br/>OFDM"]
    E["Wireless Medium"]
    A <--> B
    B <--> C
    C <--> D
    D <--> E
```
