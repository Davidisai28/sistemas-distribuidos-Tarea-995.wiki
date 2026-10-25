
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

Una vez implementada la arquitectura, realizamos diferentes pruebas para comprobar el funcionamiento de sus componentes y evaluar su comportamiento bajo distintas condiciones de operación.

Para organizar este proceso tomamos como referencia los primeros cinco apartados del archivo [TEST-PLAN.md](https://github.com/tuxtter/distributedsystems/blob/main/resilience-lab/TEST-PLAN.md), relacionados con las pruebas funcionales, el rendimiento, la alta disponibilidad, la ingeniería del caos y la observabilidad.

| Área de evaluación | Propósito |
|---|---|
| Pruebas funcionales | Verificar la comunicación entre las capas y el funcionamiento de los servicios. |
| Pruebas de rendimiento | Evaluar la capacidad de respuesta del sistema bajo diferentes niveles de carga. |
| Alta disponibilidad y failover | Comprobar el funcionamiento de los mecanismos de recuperación ante fallos. |
| Ingeniería del caos | Introducir fallas controladas para analizar el comportamiento de los componentes y su recuperación. |
| Monitoreo y observabilidad | Supervisar el estado de los servicios y registrar los eventos durante las pruebas. |

Durante esta etapa utilizamos herramientas como **ApacheBench, JMeter, Pumba y Nagios**, además de los registros y comandos de diagnóstico disponibles en Docker.

Las pruebas nos permitieron recopilar información sobre los tiempos de respuesta, el procesamiento de solicitudes, el balanceo de carga y el comportamiento de los servicios durante distintos escenarios de falla.

Los procedimientos, resultados y evidencias correspondientes se presentan detalladamente en los capítulos dedicados a las pruebas de rendimiento, alta disponibilidad e ingeniería del caos.

## 1.8. Mejoras y validación de la arquitectura

A lo largo del desarrollo realizamos diferentes ajustes para fortalecer el funcionamiento de la arquitectura original, principalmente en los servicios de datos y en los mecanismos de alta disponibilidad.

Entre las mejoras implementadas destacan la configuración de MongoDB Replica Set, la incorporación de Redis Sentinel y la implementación de un punto de acceso redundante para MariaDB Galera mediante HAProxy y Keepalived.

También revisamos el funcionamiento de los balanceadores y sus mecanismos de comprobación de salud. A partir de las pruebas realizadas, identificamos oportunidades de mejora y aplicamos correcciones para fortalecer la respuesta del sistema ante determinadas fallas.

Estas actividades nos permitieron complementar la implementación inicial con una etapa de evaluación y mejora, en la que no solamente verificamos que los servicios estuvieran en ejecución, sino también cómo se comportaban durante las pruebas.

De esta manera, el proyecto integra tanto la configuración de una infraestructura distribuida como la aplicación práctica de conceptos de resiliencia, replicación, balanceo de carga y recuperación ante fallos.

## 1.9. Organización de la documentación

Esta Wiki documenta el desarrollo del proyecto desde su arquitectura hasta los resultados de las pruebas.

En los siguientes capítulos explicamos la configuración de cada componente, las mejoras aplicadas, las verificaciones realizadas y los problemas que surgieron durante la implementación.

También incluimos referencias a los archivos del repositorio y a las evidencias recopiladas, con el propósito de que la documentación permita comprender tanto el funcionamiento del sistema como el proceso que seguimos para construirlo.

---

**Repositorio del proyecto:** [Sistemas Distribuidos — Tarea #995](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995)

**Referencia:** [ToDo.md](https://github.com/tuxtter/distributedsystems/blob/main/ToDo.md) | [TEST-PLAN.md](https://github.com/tuxtter/distributedsystems/blob/main/resilience-lab/TEST-PLAN.md)
