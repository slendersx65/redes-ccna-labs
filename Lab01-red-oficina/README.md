Topología con 1 router, 1 switch, 4 PCs y 1 servidor en dos redes:
192.168.1.0/24 (oficina) y 10.0.0.0/24 (servidor).

## Direccionamiento
| Equipo | IP | Máscara | Gateway |
|---|---|---|---|
| PC1-PC4 | 192.168.1.10-.13 | 255.255.255.0 | 192.168.1.1 |
| R1 Gi0/0 | 192.168.1.1 | 255.255.255.0 | - |
| R1 Gi0/1 | 10.0.0.1 | 255.255.255.0 | - |
| Servidor | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |

## Verificación
show ip interface brief, show ip route, ping y tracert al servidor.

 ## Conclusión
tomar en cuenta siempre la gateway y el segmento perteneciente para que acepte conexion de forma directa
Configurar de forma optima interfaz de router que traduzca el mensaje de una red o otra red 
