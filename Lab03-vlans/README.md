# Lab 03: VLANs en un switch

Segmentación de una red de oficina en dos VLANs sobre un switch 2960:
VLAN 10 (VENTAS) y VLAN 20 (TI), con puertos de acceso.

## Direccionamiento
| VLAN | Nombre | Puertos | Red | Equipos |
|---|---|---|---|---|
| 10 | VENTAS | Fa0/1-2 | 192.168.10.0/24 | PC1 .11, PC2 .12 |
| 20 | TI | Fa0/3-4 | 192.168.20.0/24 | PC3 .11, PC4 .12 |

Máscara: 255.255.255.0

## Configuración clave
vlan 10 / name VENTAS, vlan 20 / name TI, y en cada puerto
switchport mode access + switchport access vlan X.

## Verificación
- show vlan brief: puertos asignados a cada VLAN
- Ping dentro de la misma VLAN: responde
- Ping entre VLANs: falla (no hay router)
