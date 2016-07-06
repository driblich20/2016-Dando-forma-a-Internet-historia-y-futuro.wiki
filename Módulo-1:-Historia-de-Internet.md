## Pablo Jordan

## Historia de Internet

## 06/07/2016

La creación de Internet fue llevada a cabo en colaboración de distintas organizaciones gubernamentales y académicas.
De esta manera se ha generado un medio de comunicación abierto para todas las personas sin importar su ubicación geográfica.

La primera red LOCAL fue constatada entre 4 Universidades llamada ARPANET, en 1969. Hasta convertirse en la red mundial que se conoce hoy en día.

La creación de Internet involucro una  metodología en la que involucraban tecnologías en base a estándares abiertos e interoperables. Los padres de Internet son:
Vint Cerf, Robert Kahn, Paul Baran, Marc Andreessen, Tim Berners-Lee.

La red de telecomunicaciones que se creo fue basada en el modelo de Internet que involucra los siguientes aspectos que deben ser tomados en cuenta por las diversas organizaciones y comunidades para conseguir un desarrollo y evolución: Estándares técnicos abiertos, transparencia, procesos de desarrollo libre de tecnologías y politicas y responsabilidad compartida para las funciones técnicas, de gestión, y administrativas.

El modelo de Internet está basado en un documento publicado en 1969 por la UCLA, lo que sería el denominado RFC 1 - Request For Comments (IETF), dicho documento, del cual a partir se crearía una serie de documentación para la manutención del Internet como tal, mediante documentos TÉCNICOS, el RFC 1 – Host Software (Steve Crocker), no ha sido tan trascendental como tal, sino más bien los documentos posteriores que se desarrollaron para lo que es ahora Internet. Los colegas de Crocker tuvieron una visión para lo que sería la red, no tanto sobre un modelo tecnológico, sino una plataforma, en la cual **ellos sabían que a la larga, llegarían otros pioneros, innovadores, desarrolladores que mejorarían esta plataforma y su potencial**, así pues el modelo de Internet tiene por objetivo ser abierto, otorgar un espacio a la creatividad e imaginación de los futuros diseñadores, aunque para llevar a cabo dicha plataforma, infraestructura que empoderaría a los futuros creadores, se deberían romper ciertos esquemas y ortodoxias.

Para acomodar a tecnologías que aún no habían sido concebidas, se creó una arquitectura de red y principios de diseño como la transparencia de datos end-to-end para la comunicación. Todas las tecnologías excitantes que están siendo creadas en el dia a dia, pueden funcionar de manera adecuada en base a la arquitectura y diseño que se le dio en primera instancia que fue creado hace 4 décadas.

### Principios básicos para comprender el Internet:

**Tecnología:** La investigación necesaria en conmutación de paquetes, el desarrollo de ARPANET, el desarrollo del protocolo para conmutación de paquetes TCP/IP (Transimission Control Protocol / Internet Protocol) y la World Wide Web fueron los pilares fundamentales para la construcción e implementación de una red mundial.

**Gestión:** Fue un pilar para la constitución de la Gobernanza de Internet, el ecosistema de Internet., hasta convertirse en lo que es actualmente.
  
  **Comunidad:** Es el aspecto social que tiene relación con la comunidad, esta involucra a todas las partes que interesadas que formaron Internet.

**Comercialización:** El aspecto comercial es el responsable que la red deje sus labores meramente académicas (para transmitir investigaciones y otros), a tener el gran despliegue mundial que posee actualmente.
Aspectos técnicos de Internet:

Son tres las tecnologías que dieron paso a que Internet pueda crearse:

-	La conmutación de paquetes

-	El protocolo TCP/IP (Transmission Control Protocol / Internet Protocol)

-	La World Wide Web (WWW)

## Conmutación de paquetes:

La conmutación de paquetes consiste en el siguiente proceso:

Este proceso es análogo a los de una línea telefónica, pues para que una computadora pueda mandar datos a otra dentro de una red: el emisor primeramente debe establecer una conexión dentro de un circuito que interconecta a ambas computadoras, una vez establecida la conexión desde el emisor, el receptor debe confirmar esta conexión para establecer el circuito de comunicación entre ambas computadoras, una vez finalizada la transmisión, el emisor debe terminar el circuito. Para  establecer una conexión con otra computadora, deberá realizar el mismo proceso, y establecer un circuito distinto,  el proceso de establecer y liberar distintos circuitos se denomina “conmutación de circuitos”.

Aunque a decir verdad esta conmutación de circuitos resultaba ser muy poca eficiente en términos de velocidad y escalabilidad (la capacidad para un sistema de registros, de poder manejar millones de ellos y responder a cada petición de ellos de manera rápida), además que al conectar computadoras en distintos continentes, la conmutación de circuitos es poco práctica.

La conmutación de paquetes, por otra parte permitió reemplazar el tener que establecer circuitos y terminarlos para tener comunicación entre los computadores.
En 1964, el informático Leonard Kleinrock publicó un libro sobre conmutación de paquetes, como su tesis doctoral en el MIT.

Paralelamente otros personajes estarían trabajando en la conmutación de paquetes: Paul Baran (trabajando en RAND Corporation) y Donald Davies (trabajando en NPL: National Physics Laboratory). Por una casualidad el estudio sobre paquetes siendo realizado en el MIT (Kleinrock), RAND (Baran) y NPL (Davies) se realizó de forma paralela sin tener conocimiento respecto del otro.

La idea compartida, que la comunicación entre ordenadores podía ser descompuesta en paquetes de datos,  daría paso a lo que es Internet.

## Conmutación de paquetes: 
Es un tipo de transmisión de información, en el cual el mensaje se descompone en un conjunto de paquetes, que poseen una dirección específica a la cual deben llegar. La red esta compuesta por las computadores y unos dispositivos llamados “routers” o enrutadores, dicho routers son utilizados para asegurarse que el paquete llegará a su destino de forma óptima (la más rápida posible), el modelo de la conmutación de paquetes se basa en que si existe un error con algún router, para dirigir al paquete a su destino, se hallarán todos los caminos posibles para que el paquete pueda llegar al destino.

Si existe algún error con alguno de los routers, pasará al siguiente hasta encontrar una manera de hallar el destino.
Los paquetes (descompuesto previamente) que componen el mensaje, se vuelve “arman” nuevamente o se componen en el computador del receptor, para que este pueda leer, ver o escuchar el mensaje.

Establecer las conexiones requiere inteligencia en medio de la red (telefónica), sea por parte de un operador humano o un equipo de conmutación digital. En el Internet, esta inteligencia se halla en cada uno de los usuarios, en sus computadoras, donde las comunicaciones entre si viajan de manera dinámica y rápidamente cambiante.

## TCP/IP.

El conjunto de protocolos para el control de transmisión e internet están en base a TCP/IP, es el lenguaje propiamente del Internet, es un estándar abierto, no propietario que conecta a las millones de computadoras actualmente.

Vincet Cerf y Robert Kahn desarrollaron este protocolo entre los años 1973-1974, aunque fue en 1975 que se realizaron los primeros experimentos exitosos, se considera que 1975 es la fecha en la que “nació” Internet, pues desde entonces el TCP/IP  ha sido la base principal para el desarrollo de internet.

El termino Internet fue concebido por primera vez en 1974 mediante el RFC 675, el cual fue el primer RFC en hablar respecto al TCP, escrito por Vinton Cerf, Yogen Dalal y Carl Sunshine, que por ese entonces trabajaban en la Universidad de Stanford, en dicho RFC se establece que el TCP  es un protocolo que permite transportar paquetes sobre diferentes medios físicos, permitiendo así la conexión múltiples de redes independientes entre sí. De ahí viene el término **Inter**connection of **Net**works.

Este fue un avance grandioso pues permitía la independencia de medios físicos: lo cual significaba que se podía establecer un canal de comunicación en base a cables de cobre, fibra óptica o inalámbrica, y este fue el hecho de su gran abarcamiento. También hay que destacar que tuvo un gran éxito debido a que dicho protocolo era de licencia libre o estándar abierto, lo que significaba que nadie debía pagar por usarlo.

La comercialización de routers, equipos de Ethernet de distintas marcas, su compatibilidad con todos los sistemas operativos, y la rigurosa estandarización del TCP/IP, fueron los factores del colosal éxito de Internet.

##World Wide Web (WWW)

Las aplicaciones y directrices básicas para implementar Internet fueron montadas décadas atrás del WWW, aunque aún esa red pertenecía a una comunidad algo pequeña y dedicada mayormente al ámbito académico. 

El desarrollo de HTML (Hyper Text Markup Language) y el protocolo HTTP (HyperText Transfer Protocol) fueron los pilares para la evolución de Internet, sus creados Sir Tom Berners Lee y Robert Cailliau. HTML sería el lenguaje de programación para representar contenido mediante navegadores web, y el protocolo HTTP permitiría la comunicación entre navegadores y servidores web. Todo esto se dio a inicios de 1990, y sentaron bases para la World Wide Web.

El CERN (Organización Europea para la Investigación Nuclear), organización para la cual trabajaba Lee, entregaría en 1993 el software que haría posible la World Wide Web al dominio público. El software “necesario para la operación de un servidor web [ahora estaba] disponible libremente, junto con un navegador básico y una biblioteca de código”.
Ese mismo año el Centro Nacional para Aplicaciones de Supercomputación de Illinois, crearon la versión 1.0 de Mosaic, el navegador al cual se le atribuye la popularización de la World Wide Web. Ya que poseía una interfaz innovadora y fácil de representar código HTML, la introducción de animaciones e imágenes, hicieron que Internet sea un ambiente muchísimo más amigable. 

En pocos años se crearon muchas paginas web, se desarrollaron nuevos navegadores y comenzó la revolución de la WWW, y el tráfico de información se volvió enorme.


