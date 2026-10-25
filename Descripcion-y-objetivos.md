
# 01. Descripción y objetivos del proyecto

## 1.1. Descripción general

El proyecto consiste en la implementación y mejora de un sistema distribuido basado en una arquitectura de tres capas: presentación, aplicación y datos. Su propósito es poner en práctica conceptos relacionados con el balanceo de carga, la replicación de información, la alta disponibilidad y la recuperación ante fallos.

Para su desarrollo tomamos como punto de partida el repositorio [distributedsystems](https://github.com/tuxtter/distributedsystems), proporcionado por el profesor. Este incluía una aplicación de catálogo de productos y reseñas, junto con los componentes necesarios para distribuir las solicitudes entre distintos servicios.

Nuestro trabajo no se limitó a ejecutar la infraestructura original. También analizamos su funcionamiento, identificamos dependencias que podían representar puntos únicos de fallo y realizamos modificaciones para mejorar la disponibilidad de los servicios.

La implementación se llevó a cabo mediante Docker Compose sobre una máquina virtual con Ubuntu Server 24.04 LTS, utilizando VirtualBox. Aunque los componentes se encuentran distribuidos entre diferentes contenedores y redes, todos se ejecutan dentro de una misma máquina virtual.

## 1.2. Objetivo general

Implementar y evaluar un sistema distribuido de tres capas mediante Docker Compose, incorporando mecanismos de balanceo de carga, replicación y recuperación ante fallos, con el propósito de mejorar la resiliencia, la disponibilidad y el comportamiento del sistema bajo diferentes condiciones de operación.

## 1.3. Objetivos específicos

1. Desplegar una arquitectura de tres capas que integre servidores web, servidores de aplicación y servicios de bases de datos.

2. Configurar HAProxy y Keepalived para distribuir las solicitudes y permitir la conmutación entre balanceadores principales y de respaldo.

3. Mejorar la disponibilidad de MongoDB mediante la implementación de un Replica Set.

4. Incorporar replicación y mecanismos de supervisión en Redis mediante Redis Sentinel.

5. Configurar un punto de acceso redundante para MariaDB Galera que permita a las aplicaciones comunicarse con el clúster sin depender de un único nodo.

6. Ejecutar pruebas funcionales, de rendimiento, alta disponibilidad e ingeniería del caos para evaluar el comportamiento de la infraestructura.

7. Registrar las configuraciones, los resultados, los problemas encontrados y las soluciones aplicadas, con el fin de documentar el proceso de implementación y las limitaciones del sistema.

## 1.4. Requisitos del proyecto

La actividad estableció como requisito construir un sistema distribuido con una arquitectura de tres capas, utilizando las siguientes tecnologías:

| Componente | Requisito |
|---|---|
| Capa de presentación | HAProxy principal y de respaldo con Keepalived |
| Servidores web | Tres nodos |
| Capa de aplicación | HAProxy principal y de respaldo con Keepalived |
| Servidores de aplicación | Tres nodos API |
| Base de datos relacional | Clúster MariaDB Galera de tres nodos |
| Base de datos documental | MongoDB |
| Caché | Redis |

Además de construir la infraestructura, se solicitó entregar:

- Diagrama de arquitectura en formato JPG.
- Documentación en Markdown dentro del repositorio de GitHub.
- Archivos de configuración de los componentes.
- Pruebas de carga utilizando herramientas como ApacheBench, Siege o JMeter.
- Pruebas de conmutación por error (*failover*).
- Pruebas de ingeniería del caos mediante herramientas de inyección de fallos.

Los objetivos principales establecidos para el sistema fueron la **resiliencia, la alta disponibilidad y la escalabilidad**.

## 1.5. Mejoras solicitadas sobre la arquitectura original

El profesor también indicó revisar el archivo [ToDo.md](https://github.com/tuxtter/distributedsystems/blob/main/ToDo.md) y trabajar específicamente en los apartados relacionados con MongoDB, Redis y MariaDB Galera.

### MongoDB — Apartado 2.1

La arquitectura original utilizaba una única instancia de MongoDB, por lo que su disponibilidad dependía directamente de ese contenedor.

Para atender este punto, configuramos un Replica Set denominado `rs0`, integrado por dos nodos de datos y un árbitro.

Con esta modificación buscamos permitir la elección de un nuevo nodo primario cuando el principal deje de estar disponible, reduciendo la dependencia de una sola instancia.

### Redis — Apartados 2.2 y 2.3

En la implementación inicial, Redis funcionaba como una instancia individual utilizada para almacenar temporalmente información del catálogo.

Incorporamos una réplica y tres instancias de Redis Sentinel para supervisar el estado del servicio y permitir la elección de un nuevo primario ante determinadas fallas.

También definimos que Redis funcionaría como una caché descartable, considerando que la información original del catálogo permanece almacenada en MariaDB Galera y puede volver a consultarse cuando sea necesario.

### MariaDB Galera — Apartado 3

El tercer apartado del ToDo plantea cuatro mejoras relacionadas con el acceso y la administración de conexiones al clúster Galera.

Estas consisten en:

1. Evitar que las aplicaciones dependan directamente de `galera1`.
2. Incorporar un proxy o punto de acceso que permita redirigir las conexiones entre los nodos disponibles.
3. Definir el comportamiento de las operaciones de lectura y escritura.
4. Revisar los límites de las conexiones a la base de datos conforme aumenta el número de aplicaciones.

Para atender estos puntos implementamos dos proxies HAProxy, acompañados de Keepalived, que proporcionan un punto de acceso mediante la dirección virtual `172.31.0.240:3306`.

También revisamos la configuración de los pools de conexiones de las aplicaciones y definimos una política de acceso al clúster.

Estas modificaciones permiten que las API no dependan de una conexión directa a un único servidor Galera. Sin embargo, la disponibilidad efectiva continúa dependiendo del estado de los nodos, del quórum y de los mecanismos de recuperación configurados.

## 1.6. Alcance de nuestra implementación

Para desarrollar el proyecto utilizamos una máquina virtual con Ubuntu Server 24.04 LTS, dentro de la cual desplegamos los servicios mediante contenedores Docker.

La infraestructura incluye tres capas de procesamiento, sistemas de replicación y herramientas de monitoreo. También incorporamos componentes adicionales que no formaban parte de la arquitectura inicial, como los proxies de Galera, Redis Sentinel y el Observatorio 995.

Como apoyo para las pruebas utilizamos otra computadora, desde la cual ejecutamos herramientas como JMeter y realizamos solicitudes HTTP para observar el comportamiento del sistema desde un cliente externo.

El alcance de nuestra implementación comprende:

- Despliegue y configuración de los servicios.
- Balanceo de solicitudes entre nodos web y API.
- Configuración de alta disponibilidad entre balanceadores.
- Replicación de datos en Galera y MongoDB.
- Replicación y supervisión de Redis mediante Sentinel.
- Monitoreo de servicios y recopilación de evidencias.
- Ejecución de pruebas funcionales, de rendimiento y de resiliencia.
- Análisis de fallas y aplicación de correcciones.

Es importante señalar que la infraestructura permanece alojada en una sola máquina virtual. Por esta razón, la redundancia implementada permite afrontar determinadas fallas de contenedores o servicios, pero no garantiza la continuidad ante la pérdida completa del equipo anfitrión.

## 1.7. Plan de pruebas

Para evaluar la infraestructura tomamos como referencia el archivo [TEST-PLAN.md](https://github.com/tuxtter/distributedsystems/blob/main/resilience-lab/TEST-PLAN.md), particularmente sus primeros cinco apartados.

| Apartado | Área de evaluación | Propósito |
|---|---|---|
| 1 | Pruebas funcionales | Comprobar la comunicación, disponibilidad y funcionamiento de los componentes. |
| 2 | Pruebas de rendimiento | Evaluar tiempos de respuesta, solicitudes por segundo y comportamiento bajo carga. |
| 3 | Alta disponibilidad y failover | Observar cómo responde el sistema cuando determinados servicios dejan de funcionar. |
| 4 | Ingeniería del caos | Introducir fallas controladas para analizar la resiliencia y los mecanismos de recuperación. |
| 5 | Monitoreo y observabilidad | Verificar la detección de incidentes y la disponibilidad de registros para analizar lo ocurrido. |

Durante las pruebas utilizamos herramientas como ApacheBench, JMeter, Pumba, Docker y Nagios.

También registramos el comportamiento del sistema antes, durante y después de diferentes fallas, considerando la disponibilidad de los servicios, los tiempos de respuesta y la recuperación de los componentes afectados.

## 1.8. Consideraciones del proyecto

Aunque incorporamos mecanismos de alta disponibilidad y replicación, debemos tener presente que estos no eliminan por completo las posibilidades de fallo.

Durante las pruebas identificamos situaciones en las que algunos componentes continuaban ejecutándose, pero no respondían correctamente a las solicitudes. Esto nos llevó a revisar las comprobaciones de salud y a modificar ciertas configuraciones, especialmente en la capa de presentación.

También observamos que el sistema puede experimentar interrupciones temporales durante una conmutación por error, aun cuando posteriormente consiga restablecer el servicio.

Por esta razón, consideramos importante evaluar la infraestructura a partir de los resultados obtenidos y no solamente de la cantidad de contenedores o tecnologías implementadas.

## 1.9. Organización de la documentación

Esta Wiki documenta el desarrollo del proyecto desde su arquitectura hasta los resultados de las pruebas.

En los siguientes capítulos explicamos la configuración de cada componente, las mejoras aplicadas, las verificaciones realizadas y los problemas que surgieron durante la implementación.

También incluimos referencias a los archivos del repositorio y a las evidencias recopiladas, con el propósito de que la documentación permita comprender tanto el funcionamiento del sistema como el proceso que seguimos para construirlo.

---

**Repositorio del proyecto:** [Sistemas Distribuidos — Tarea #995](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995)

**Referencia:** [ToDo.md](https://github.com/tuxtter/distributedsystems/blob/main/ToDo.md) | [TEST-PLAN.md](https://github.com/tuxtter/distributedsystems/blob/main/resilience-lab/TEST-PLAN.md)
