
# Tarea #995 — Sistema distribuido de tres capas

**Documentación del proyecto de Sistemas Distribuidos**

## Presentación

En este proyecto desarrollamos un sistema distribuido con una arquitectura de tres capas: presentación, aplicación y datos. Partimos del repositorio base proporcionado por el profesor y trabajamos en su despliegue y mejora, principalmente en los mecanismos de balanceo de carga, replicación y recuperación ante fallos.

Nuestra implementación utiliza **Docker Compose sobre una máquina virtual con Ubuntu Server**, ejecutada en VirtualBox. Durante el desarrollo configuramos los servicios, comprobamos su comunicación y realizamos pruebas para observar cómo responde el sistema cuando aumenta la carga o cuando alguno de sus componentes deja de estar disponible.

En esta Wiki reunimos la documentación técnica del proyecto, las decisiones que tomamos, los cambios realizados respecto a la base original y las evidencias de las pruebas. También señalamos los problemas encontrados y las limitaciones que identificamos.

## Arquitectura implementada

El sistema está organizado de la siguiente manera:

| Capa | Componentes principales | Función |
|---|---|---|
| **Presentación** | `presentation-entry`, HAProxy principal y de respaldo, Keepalived y tres servidores Nginx (`web1`, `web2`, `web3`) | Recibir las solicitudes HTTP y distribuirlas entre los nodos web. |
| **Aplicación** | HAProxy principal y de respaldo, Keepalived y tres API Node.js (`app1`, `app2`, `app3`) | Procesar las solicitudes y comunicarse con los servicios de datos. |
| **Datos** | MariaDB Galera de tres nodos, dos proxies SQL con Keepalived, MongoDB Replica Set y Redis con réplica y tres Sentinel | Gestionar el catálogo, las reseñas y la caché, con mecanismos de redundancia. |

Además, utilizamos **Nagios** y el **Observatorio 995** para revisar el estado de los servicios, consultar eventos y apoyar las pruebas de resiliencia.

> **Nota:** El despliegue está concentrado en una sola máquina virtual. La redundancia entre contenedores nos permite afrontar determinadas fallas parciales, pero no protege frente a la caída completa del servidor anfitrión.

## Mejoras y pruebas

Una parte importante del trabajo consistió en revisar los puntos pendientes de `ToDo.md` y aplicar mejoras a los servicios de datos. Entre los cambios realizados se encuentran la configuración de **MongoDB Replica Set**, la incorporación de **Redis Sentinel** y la creación de una ruta de acceso redundante a **Galera mediante HAProxy y Keepalived**.

También corregimos el mecanismo de comprobación de HAProxy en la capa de presentación después de detectar un problema durante las pruebas de failover.

Para evaluar el sistema realizamos pruebas funcionales, de carga, estrés, picos de tráfico, ejecución sostenida, conmutación por error e inyección de fallos. Utilizamos herramientas como **ApacheBench, JMeter y Pumba**, además de las herramientas incluidas en el laboratorio del repositorio.

En los resultados distinguimos las pruebas satisfactorias de aquellas en las que se presentaron errores o interrupciones temporales.

## Contenido de la documentación

La Wiki se organizará en los siguientes capítulos:

1. **Descripción y objetivos del proyecto.** Requisitos de la actividad, alcance y criterios de evaluación.
2. **Arquitectura y redes.** Diagrama definitivo, distribución de contenedores, VIP y recorrido de las solicitudes.
3. **Entorno y despliegue.** Ubuntu Server, VirtualBox, Docker, Compose y verificaciones de funcionamiento.
4. **Capa de presentación.** HAProxy, Keepalived, Nginx y punto de entrada HTTP.
5. **Capa de aplicación.** API Node.js, balanceo de carga y comunicación con los datos.
6. **MariaDB Galera.** Replicación, proxies SQL, Keepalived y conexiones de la API.
7. **MongoDB Replica Set.** Miembros del conjunto, elecciones y pruebas de recuperación.
8. **Redis y Sentinel.** Caché, réplica, quórum y conmutación del primario.
9. **Pruebas de rendimiento.** Metodología, cargas ejecutadas, métricas y resultados.
10. **Alta disponibilidad e ingeniería del caos.** Escenarios de falla, experimentos y recuperación.
11. **Monitoreo y observabilidad.** Nagios, DockGraph y Observatorio 995.
12. **Problemas encontrados y soluciones.** Diagnósticos, ajustes y pruebas repetidas.
13. **Evidencias y resultados.** Registros, capturas, tablas y archivos de respaldo.
14. **Cumplimiento y conclusiones.** Comparación con `ToDo.md`, `TEST-PLAN.md` y los requisitos del profesor.

*Los enlaces a cada capítulo se incorporarán conforme publiquemos las páginas correspondientes.*

## Repositorio y archivos de configuración

El código fuente y los archivos de configuración están disponibles en nuestro repositorio:

**[Sistemas Distribuidos — Tarea #995](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995)**

La Wiki complementa al `README.md` y a los archivos Markdown del directorio `docs/`. Procuramos que todas las explicaciones correspondan con el código, las configuraciones utilizadas y los resultados que efectivamente obtuvimos.
