# Conceptos e Investigación

##### [Home](Home)
###Contenido

1. Introducción
1. Obtención de direcciones
 1. DNS
 1. Traceroute6
 1. Listas de direcciones
 1. Otros
1. Clasificación de direcciones
 1. Basadas en MAC
 1. IPv4 based
 1. Low-byte
 1. Service port
1. Bibliografía

###Introducción


###Obtención de direcciones

Utilizando una lista de dominios y subdominios de uso típico en internet. Con ellos podremos realizar “fuerza bruta” sobre dominios raíz con IPv6 descubierto.

 - Ip6.domain
 - www.domain
 - Mail.domain
 - Intranet.domain
 - Vpn.domain
 - …
 - Lista de prefijos y sufijos.

DNSs y MX servers vinculados al dominio.

[7] dice que un gusano haciendo DNS queries puede conseguir buena capacidad de propagación… pues nosotros también xD.

A considerar varios retardos:

 - Round-trip entre cliente y local resolver. Si está en el local resolver tadaremos mucho menos.
 - Round-trip entre local resolver y qualified DNS.

En el caso de su uso para propagación de gusanos, en los periodos de propagación rápido inundarían los DNSs, provocando probablemente DoS. [7]

https://www.ultratools.com/tools/ipv6Info <-- IPv6 whois

Intentar DNS zone transfers en los dns descubiertos en las diferentes redes. Jarto ilegal creo xD.

A través de diferentes peticiones DNS, podemos intentar inferir los patrones que sigue cierta organización para sus direcciones. De forma que aunque no las tengan publicadas seremos capaces de obtenerlas en un tiempo aceptable.

DNS reverse mapping
 
 - Necesitamos que en el servidor esté configurado el reverse mapping.
 - Recorrer el espacio ip6.arpa buscando por registros PTR pata poder entender la distribución.
 - Cuando hacemos una query, si hay algún registro PTR que empiece por tal dirección recibiremo un RCODE de 0 (no error), si no es así recibiremo un RCODE de 4.

Si existe el registro correspondiente a 2001:db8:80::1, al preguntar por 0.0.8.0.0.8.b.d.0.1.0.0.2.ip6.arpa (2001:db8:80::/48) devolverá un True.

http://7bits.nl/blog/posts/finding-v6-hosts-by-efficiently-mapping-ip6-arpa

