  
  
El proyecto Bicitools está diseñado y construido por módulos independientes entre sí con el objetivo de construir componentes desacoplados, soportar un alto nivel de interoperabilidad y permitir el desarrollo continuo del proyecto final.

El Software del Back-End está construido en Java bajo la herramienta Maven que permite desplegar aplicaciones modulares con dependencias simples.

El código de las aplicaciones del Back-End corresponde a una serie de ejecutables Java divididos en War’s, EJB’s y JAR’s con funciones y responsabilidades asignadas de acuerdo a cada módulo funcional del core de Bicitools. Cada uno de los componentes  mencionados se desplegará como una aplicación independiente en el servidor Glassfish, debido a las restricciones propias de la herramienta Maven , los siguientes son los contextos asociados a cada módulo.

http://localhost:8080/

* /bicitoolsgu (Usuarios - Redes)  
* /bicitoolsre (Reportes)  
* /bicitoolsmb (Mi Bici)
* /bicitoolsru (Desplazamientos)  
* /bicitoolsco (Mensajería - Red Bicitools )  
* /bicitoolsdo (Domicilios)

La interconexión entre cada uno de los módulos se establece a través de servicios REST; Para la etapa inicial de diseño del proyecto se cuenta con un total de 58 servicios Rest, de estos se implementan 45 servicios en el core de Bicitools.

![](https://raw.githubusercontent.com/MISO4204-201520/bicitools/master/docs/Tabla%20de%20servicios.png)

El Front End del proyecto  Bicitools está construido bajo el framework AngularJs de Google utilizando el patrón MVC para realizar el consumo de los servicios REST con gran eficiencia y sencillez. Este aplicativo se integra con el intérprete NodeJs que complementa la funcionalidad del cliente REST mejorando los niveles de integración con librerías externas.

## Tecnologías

![](https://raw.githubusercontent.com/MISO4204-201520/bicitools/master/docs/Tecnologias.png)
* Java V1.7
* Glasfish V4.1
* EJB V2.0
* MySQL
* AngularJs
* NodeJs

## Archivos Config
Adicionalmente, el proyecto bicitools cuenta con una serie de archivos de configuración propios de cada módulo los cuales tienen como objetivo formar parte vital de las condiciones sobre constantes del software final.

