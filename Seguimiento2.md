# Seguimiento 2

### Funcionalidades
#### Algoritmo

1. Minimo de Direcciones IPv6:
2. Optimo de Direcciones IPv6:

#### BOT

[UMLBotSearcher](https://github.com/SC12K/PFM_IPv6Disc/blob/master/BotSearcher/propuestaUMLBotSearcher.png)

1. Modular -> Ampliable por terceros.
1. Mantenimiento de URL
1. Encolar trabajos
1. Conexion centralizada para guardar datos
1. Módulos básicos:
1. 2. De Dispensador
1. 2. 1. IPv4 mapped:
1. 2. 2. "DNS"
1. 2. De "implementacion ataque"
5. 2. 1. Ping
5. 2. 2. Sync
5. 2. 3. UDP
5. 2. 4. Banner Grabbing

6. Parametrización de módulos

#### BD

1. Cerrar estructura fija
1.1. IP
1.2. Estado(Activo/Inactivo)
1.3. Filtrado
1.4. (Puerto, Banner)
1.5. Timestamp escaneo

Tablas "de referencia"
1. Vision Actual
2. Historico de cambios

2. Servicio asociado, no conexion directa, para permitir postproceso.

#### POST-PROCESO

1. Modular -> Ampliable por terceros.
2. GUI o UI.

2.1. Peritir visualizar la información.
2.2. Permitir aplicar procesos la información.
2.3. 

4. Módulos básicos

4.1. Identificación de servicio a través de banner grabing.
4.2. Cruze con alguna BD externa.
4.3. Exportación a formatos comunes (nessus report, metasploit, etc)
4.4. Recabar información sobre dominio.
