# Seguimiento 1 28/10/2015

#### IPv6 Resumen

##### Direccionamiento
    +-------------------------+-----------------------------------------+
    |Sin Especificar          | 0000:0000:0000:0000:0000:0000:0000:0000 |
    |LoopBack                 | 0000:0000:0000:0000:0000:0000:0000:0001 |
    |IPv4-Compatible IPv6     | 0000:0000:0000:0000:0000:0000:ipv4:ipv4 | (deprecated)
    |IPv4-Mapped IPv6         | 0000:0000:0000:0000:0000:FFFF:ipv4:ipv4 |
    |Link-Local IPv6 Unicast  | FE*X:XXXX:XXXX:XXXX:YYYY:YYYY:YYYY:YYYY | * 10...
    |Site-Local IPv6 Unicast  | FE*X:XXXX:XXXX:XXXX:YYYY:YYYY:YYYY:YYYY | * 11...(deprecated)
    |Global Unicast           |    Prefix   :Subnet:     interfaceID    |
    +-------------------------+-----------------------------------------+

##### Multicast

###### Predefined Multicast

    empiezan por FF
    +-------------------------------+-----------------------------------------+
    |All-nodes interface-local      | FF01:0000:0000:0000:0000:0000:0000:0001 |
    |All-nodes link-local           | FF02:0000:0000:0000:0000:0000:0000:0001 |
    |All-routers interface-local    | FF01:0000:0000:0000:0000:0000:0000:0002 |
    |All-routers link-local         | FF02:0000:0000:0000:0000:0000:0000:0002 |
    |All-routers site-local         | FF05:0000:0000:0000:0000:0000:0000:0002 |
    |Solicited-Node Address         | FF02:0000:0000:0000:0000:0001:FFXX:XXXX |
    +-------------------------------+-----------------------------------------+

##### Requiered Anycast Address

    Identificador de interfaz a 0. Este paquete será entregado a un router de la subred.
    +------------------------------------------------+----------------+
    |                   subnet prefix                | 00000000000000 |
    +------------------------------------------------+----------------+

##### Prefijos

http://www.iana.org/assignments/ipv6-unicast-address-assignments/ipv6-unicast-address-assignments.xhtml[IPv6 Global Unicast Address Assignments]

    2000::/3  --> IANA marca que las IP Unicast deben empezar por los bits 001.
    2000::/23 --> RIR
    2000::/32 --> ISP
    2000::/48 --> 16 bits para la subred
    2000::/64 --> 64 bits para la Interfaz ID

#### IPv6 conversiones
##### Implementación IPv6 en cada OS (Mac, Linux, Windows)

##### Implementación a partir de MAC

    EUI-64
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |PL| 0-------------32--40--48--56--64--72--80--88--96--104---------|
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |64|            prefix             |X X X X|X X F F|F E X X|X X X X|
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+

##### IPv6 desde IPv4

    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |PL| 0-------------32--40--48--56--64--72--80--88--96--104---------|
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |32|     prefix    |v4(32)         | u | suffix                    |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |40|     prefix        |v4(24)     | u |(8)| suffix                |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |48|     prefix            |v4(16) | u | (16)  | suffix            |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |56|     prefix                |(8)| u |  v4(24)   | suffix        |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |64|     prefix                    | u |   v4(32)      | suffix    |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |96|     prefix                                    |    v4(32)     |
    +--+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+


#### Direcciones Well-Known

* ::/128    Es la dirección indefinida en IPv6
* ::/0      Es la dirección que describe la ruta por defecto en una tabla de enrutamiento. Equivale a la direccion 0.0.0.0 (IPv4)
* ::/128    Es la dirección del Localhost de toda la vida.
* fe80::/10 Direcciones de enlace local. No son enrutables y se generan a partir de la dirección MAC de la tarjeta.
* ff02::/16 Direcciones de redes Multicast.
* fc00::/7  Son las direcciones privadas. No son enrutables en internet.
* ::ffff:0:0/96  Direcciones IPv4 mapeadas en IPv6. Se utilizan para interconexiones de protocolos IPv4 e Ipv6.
* 64:ff9b::/96  Direcciones IPv6 generadas automaticamente a partir de IPv4.
* 2002::/16  Indica que es una red IPv6 mapeada a IPv4 y utilizara las direcciones IPv4 192.88.99.X como _gateway_ para la interconexion.
* 2001::/32  Usado por el procotolo de túneles _Teredo_ que permite hacer _tunneling_ IPv6 sobre redes IPv4 en Internet.

    +------------------------------------------------+----------------+
    |                   subnet prefix                | 00000000000000 |
    +------------------------------------------------+----------------+

### Direccionanmiento RedIris
    +-------------+-------------+-------+------+-------------+
    | Prefix      | Server IPv4 | Flags | Port | Client IPv4 |
    +-------------+-------------+-------+------+-------------+
    Prefix: Prefijo de 32 bits: 2001:0000:
    Server IPv4: Dirección IPv4 del servidor Teredo
    Flags: 16 bits de flags:
        "0x8000" - Detrás de NAT
        "0x0000" - No detrás de NAT
    Port: "mapped UDP port" ufuscado del servicio Teredo.
    Client IPv4: "mapped IPv4 address" ofuscada del cliente Teredo.


[redIris](http://www.rediris.es/conectividad/direccionamientoipv6day.html)

[TLA Assigment](https://tools.ietf.org/html/rfc2374#section-3.1)

[Sub-TLA Assigment](https://tools.ietf.org/html/rfc2928#section-2)

         Public Topology      Site Top.       Interface ID
    <----------48----------><----16----><-----------64---------->

    Todas las direcciones de RedIris empiean por 2001 ya que los 3 primeros bits deben ser 001 y la TLA ID es 0x0001.
    Solo existen desde 2001:0000::/29 hasta 2001:07F8::/29. Las demás no estan cedidas usando esta asignación.
    De 2001:0800::/29 a 2001:FFF8::/29 uso futuro.

#### Honeypot

#### Scripts de búsqueda, conexión, esqueleto y esquema.


#### Objetivos semanales
- Tener mirado el honeypot bien
- Elegir VPS, broker, etc.
- Terminar las lecturas y añadir lo encontrado a reglas