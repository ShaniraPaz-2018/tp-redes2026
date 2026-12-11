# tp-redes2026
# TP Redes 2026: Interconexión de tres sedes (Colosungs)

Trabajo práctico de la materia **Sistemas Operativos y Redes** (2025).
Diseño e implementación en **Cisco Packet Tracer** de una red que conecta tres sedes:

- **ICI-Colosungs** (sede central)
- **IDEI-Colosungs II**
- **IDH-Colosungs III**

## Qué hace la red

- Parte de la red `10.0.0.0/8`, dividida en subredes para cada LAN y para cada enlace entre routers.
- Usa **VLANs** para separar el tráfico por área (Investigación, Logística/Administración y Servidores).
- Los routers usan **subinterfaces 802.1Q** (router-on-a-stick) como gateway de cada VLAN.
- Las sedes se conectan por **enlaces seriales** y el enrutamiento es dinámico con **RIP v2**.
- Las máscaras se eligieron según la cantidad de usuarios de cada área, para aprovechar mejor el direccionamiento IP.

## Topología

| Sede | VLANs | Áreas |
|------|-------|-------|
| ICI (central) | 10, 20, 70 | Investigación (120 usuarios), Log/Adm (50 usuarios), Servidores |
| IDEI | 30, 40 | Investigación (100 usuarios), Log/Adm (5 usuarios) |
| IDH | 50, 60 | Investigación (50 usuarios), Log/Adm (3 usuarios) |

Enlaces entre sedes:

- ICI ↔ IDEI: `10.4.0.0/24`
- ICI ↔ IDH: `10.5.0.0/24`

## Servidores (sede central, VLAN 70)

- **Servidor Principal (DNS)**: `10.0.70.2`
- **Servidor de Datos**: `10.0.70.3`
- **Servidor Web (HTTP)**: `10.0.70.4`

## Tecnologías y conceptos

Packet Tracer · VLANs · Trunking 802.1Q · Subinterfaces · Subnetting / VLSM · RIP v2 · DNS · HTTP

## Contenido del repositorio

- `esqueleto-de-red.pkt`: archivo de Packet Tracer con la red armada
- `informe-final.docx`: informe con el diseño, la tabla de direccionamiento y las decisiones tomadas

## Cómo abrirlo

Instalá Cisco Packet Tracer y abrí el archivo `.pkt`.
