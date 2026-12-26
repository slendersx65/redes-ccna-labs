# Lab 04: Trunk 802.1Q entre dos switches

Extensión de dos VLANs (10 VENTAS y 20 TI) entre dos switches 2960
mediante un enlace troncal 802.1Q.

## Direccionamiento
| VLAN | Nombre | Red | Equipos |
|---|---|---|---|
| 10 | VENTAS | 192.168.10.0/24 | PC1 .11 (SW1), PC2 .12 (SW2) |
| 20 | TI | 192.168.20.0/24 | PC3 .11 (SW1), PC4 .12 (SW2) |

Máscara: 255.255.255.0

## Configuración clave
- Las VLANs 10 y 20 creadas en ambos switches
- Puertos de acceso: Fa0/1 (VLAN 10) y Fa0/2 (VLAN 20) en cada switch
- Trunk en Fa0/24: switchport mode trunk +
  switchport trunk allowed vlan 10,20

## Verificación
- show interfaces trunk: Fa0/24 en trunking, VLANs 10 y 20 activas
- show vlan brief en ambos switches
- Ping dentro de la misma VLAN a través del trunk: responde
- Ping entre VLANs: falla 
