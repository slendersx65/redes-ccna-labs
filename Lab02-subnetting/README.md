# Lab 02: Subnetting con 4 subredes

Segmentación de 192.168.10.0/24 en 4 subredes /26 (Ventas, TI, Gerencia
e Invitados), enrutadas por un switch multicapa 3560 con ip routing.

## Direccionamiento
| Subred | Red | Rango utilizable | Broadcast | Gateway |
|---|---|---|---|---|
| Ventas | 192.168.10.0/26 | .1 a .62 | .63 | .1 |
| TI | 192.168.10.64/26 | .65 a .126 | .127 | .65 |
| Gerencia | 192.168.10.128/26 | .129 a .190 | .191 | .129 |
| Invitados | 192.168.10.192/26 | .193 a .254 | .255 | .193 |

Máscara: 255.255.255.192

## Configuración clave
ip routing, no switchport e ip address en cada interfaz del switch.

## Verificación
show ip interface brief, show ip route (4 rutas conectadas) y ping
entre todas las subredes.

