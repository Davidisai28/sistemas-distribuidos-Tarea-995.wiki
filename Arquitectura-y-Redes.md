
# 02. Arquitectura del sistema

## 2.1. Descripción general de la arquitectura

Para desarrollar la Tarea #995 implementamos una arquitectura distribuida de **tres capas: presentación, aplicación y datos**, utilizando contenedores Docker. Partimos del proyecto base proporcionado por el profesor y realizamos modificaciones para mejorar la disponibilidad de los servicios, incorporar mecanismos de replicación y fortalecer la recuperación ante fallos.

Desplegamos la infraestructura mediante **Docker Compose sobre Ubuntu Server 24.04 LTS**, dentro de una máquina virtual de VirtualBox. Para organizar la comunicación entre los componentes utilizamos redes Docker, balanceadores HAProxy y direcciones IP virtuales (VIP) administradas mediante Keepalived.

Cada capa cumple una responsabilidad específica:

| Capa | Función | Componentes principales |
|---|---|---|
| **Presentación** | Recibir las solicitudes HTTP, proporcionar la interfaz web y dirigir las peticiones hacia la aplicación. | HAProxy, Keepalived y tres servidores Nginx. |
| **Aplicación** | Procesar las solicitudes y establecer comunicación con los servicios de datos. | HAProxy, Keepalived y tres API Node.js. |
| **Datos** | Almacenar y administrar el catálogo, las reseñas y la memoria caché. | MariaDB Galera, MongoDB Replica Set y Redis Sentinel. |

También incorporamos herramientas de monitoreo para supervisar el estado de los componentes y observar el comportamiento de la infraestructura durante las pruebas.

Aunque los servicios funcionan en contenedores independientes, **toda la implementación se ejecuta dentro de una misma máquina virtual**. Por ello, la redundancia corresponde principalmente a los servicios y contenedores, no a servidores físicos independientes.

## 2.2. Diagrama de arquitectura

Para representar la organización de la infraestructura elaboramos un diagrama que incluye las tres capas, los contenedores, las redes, los balanceadores, las direcciones IP virtuales y los mecanismos de replicación.

### 2.2.1. Diagrama general

**Figura 2.1. Arquitectura del sistema distribuido de tres capas.**

[Consultar el diagrama completo de arquitectura en JPG](https://drive.google.com/file/d/1sI5Dp3NwlU4gy8nI4_6b2D2HGa9ZFN5X/view)

El diagrama presenta la estructura real implementada y permite identificar los principales puntos de comunicación, las relaciones entre los componentes y los mecanismos de respaldo utilizados.

Además del diagrama gráfico, incluimos una representación mediante Mermaid para facilitar su consulta y mantener una versión editable dentro de la documentación.

### 2.2.2. Diagrama Mermaid

El siguiente esquema muestra el recorrido de las solicitudes, los pares HAProxy/Keepalived, los nodos de aplicación, los servicios de almacenamiento y las herramientas auxiliares.

```mermaid
flowchart TB

    %% CLIENTES Y AUXILIARES
    browser["Cliente<br/>Navegador Windows"]
    load["Equipo de pruebas<br/>JMeter / curl / ab / Siege"]

    subgraph AUX["Monitoreo y herramientas auxiliares"]
        direction TB
        nagios["Nagios<br/>:8088<br/>15 hosts / 15 servicios"]
        observ["monitor-995<br/>:7800<br/>Observatorio 995"]
        cataloginit["catalog-init<br/>Inicializador<br/>Exited (0)"]
    end

    %% CAPA 1 - PRESENTACION
    subgraph P["01 PRESENTACIÓN · red edge"]
        direction TB

        entry["presentation-entry<br/>HAProxy TCP · puerto 80 del host<br/>Punto de entrada"]
        pvip["VIP presentación<br/>172.30.0.250:80"]

        subgraph PHA["Alta disponibilidad de presentación"]
            direction LR

            subgraph PM["Par master"]
                direction TB
                pkm["presentation-keepalived-master"]
                plbm["presentation-lb-master<br/>HAProxy HTTP"]
                pkm -. "Comprobación HTTP" .-> plbm
            end

            subgraph PB["Par backup"]
                direction TB
                pkb["presentation-keepalived-backup"]
                plbb["presentation-lb-backup<br/>HAProxy HTTP"]
                pkb -. "Comprobación HTTP" .-> plbb
            end
        end

        web1["web1<br/>Nginx"]
        web2["web2<br/>Nginx"]
        web3["web3<br/>Nginx"]
    end

    %% CAPA 2 - APLICACION
    subgraph A["02 APLICACIÓN · red application"]
        direction TB

        avip["VIP aplicación<br/>172.31.0.250:8080"]

        subgraph AHA["Alta disponibilidad de aplicación"]
            direction LR

            subgraph AM["Par master"]
                direction TB
                akm["application-keepalived-master"]
                albm["application-lb-master<br/>HAProxy HTTP"]
                akm -. "Comprobación TCP" .-> albm
            end

            subgraph AB["Par backup"]
                direction TB
                akb["application-keepalived-backup"]
                albb["application-lb-backup<br/>HAProxy HTTP"]
                akb -. "Comprobación TCP" .-> albb
            end
        end

        app1["app1<br/>API Node.js :8080"]
        app2["app2<br/>API Node.js :8080"]
        app3["app3<br/>API Node.js :8080"]
    end

    %% CAPA 3 - DATOS
    subgraph D["03 DATOS · redes application / database / redis-ha"]
        direction LR

        subgraph SQL["SQL / Catálogo"]
            direction TB

            sqlvip["VIP SQL / Galera<br/>172.31.0.240:3306"]

            subgraph SQLHA["Alta disponibilidad SQL"]
                direction LR

                subgraph GM["Par master"]
                    direction TB
                    gkm["galera-keepalived-master"]
                    gp1["galera-proxy<br/>HAProxy SQL"]
                    gkm -. "Comprobación TCP" .-> gp1
                end

                subgraph GB["Par backup"]
                    direction TB
                    gkb["galera-keepalived-backup"]
                    gp2["galera-proxy-backup<br/>HAProxy SQL"]
                    gkb -. "Comprobación TCP" .-> gp2
                end
            end

            g1[("galera1<br/>MariaDB Galera")]
            g2[("galera2<br/>MariaDB Galera")]
            g3[("galera3<br/>MariaDB Galera")]

            gkm -. "Gestiona VIP" .-> sqlvip
            gkb -. "VRRP respaldo" .-> sqlvip

            sqlvip -->|"Activo habitual"| gp1
            sqlvip -. "Failover" .-> gp2

            gp1 --> g1
            gp1 --> g2
            gp1 --> g3

            gp2 -. "Respaldo" .-> g1
            gp2 -. "Respaldo" .-> g2
            gp2 -. "Respaldo" .-> g3

            g1 <--> g2
            g2 <--> g3
            g3 <--> g1
        end

        subgraph MONGO["MongoDB / Reseñas"]
            direction TB

            rs0["Replica Set rs0<br/>Roles dinámicos"]

            m1[("mongodb<br/>PRIMARY observado")]
            m2[("mongodb2<br/>SECONDARY observado")]
            m3["mongodb-arbiter<br/>ARBITER · sin copia de datos"]

            rs0 -. "Miembro de datos" .-> m1
            rs0 -. "Miembro de datos" .-> m2
            rs0 -. "Miembro árbitro" .-> m3

            m1 -. "Replicación observada" .-> m2
            m3 -. "Voto en elecciones" .-> rs0
        end

        subgraph REDIS["Redis / Caché"]
            direction TB

            rha["Redis HA + Sentinel<br/>Agrupación lógica"]

            r1[("redis<br/>MASTER observado")]
            r2[("redis-replica<br/>REPLICA observada")]

            s1["redis-sentinel-1"]
            s2["redis-sentinel-2"]
            s3["redis-sentinel-3"]

            rha -.-> r1
            rha -.-> r2
            rha -.-> s1
            rha -.-> s2
            rha -.-> s3

            r1 -. "Replicación observada" .-> r2

            s1 -. "Supervisión" .-> r1
            s2 -. "Supervisión" .-> r1
            s3 -. "Supervisión" .-> r1
        end
    end

    %% FLUJO PRINCIPAL
    browser -->|"HTTP :80"| entry
    load -->|"HTTP :80"| entry

    entry --> pvip

    pkm -. "Gestiona VIP" .-> pvip
    pkb -. "VRRP respaldo" .-> pvip

    pvip -->|"Activo habitual"| plbm
    pvip -. "Failover" .-> plbb

    plbm --> web1
    plbm --> web2
    plbm --> web3

    plbb -. "Respaldo" .-> web1
    plbb -. "Respaldo" .-> web2
    plbb -. "Respaldo" .-> web3

    web1 -->|"/api/ vía VIP"| avip
    web2 -->|"/api/ vía VIP"| avip
    web3 -->|"/api/ vía VIP"| avip

    akm -. "Gestiona VIP" .-> avip
    akb -. "VRRP respaldo" .-> avip

    avip -->|"Activo habitual"| albm
    avip -. "Failover" .-> albb

    albm --> app1
    albm --> app2
    albm --> app3

    albb -. "Respaldo" .-> app1
    albb -. "Respaldo" .-> app2
    albb -. "Respaldo" .-> app3

    %% APP -> DATOS
    app1 -->|"Catálogo SQL"| sqlvip
    app2 -->|"Catálogo SQL"| sqlvip
    app3 -->|"Catálogo SQL"| sqlvip

    app1 -->|"Reseñas"| rs0
    app2 -->|"Reseñas"| rs0
    app3 -->|"Reseñas"| rs0

    app1 -->|"Caché / Sentinel"| rha
    app2 -->|"Caché / Sentinel"| rha
    app3 -->|"Caché / Sentinel"| rha

    %% MONITOREO / AUXILIARES
    nagios -. "Sondeos HTTP / TCP" .-> P
    nagios -. "Sondeos HTTP / TCP" .-> A
    nagios -. "Sondeos HTTP / TCP" .-> D

    observ -. "Estados / topología" .-> P
    observ -. "Estados / trazas" .-> A
    observ -. "Estados / topología" .-> D

    cataloginit -. "Inicializa catálogo" .-> sqlvip
    cataloginit -. "Prepara reseñas" .-> rs0
```

El esquema representa la arquitectura lógica. Las conexiones discontinuas se utilizan para distinguir los mecanismos de respaldo, supervisión y replicación de las rutas habituales de las solicitudes.

Los componentes `rs0` y `Redis HA + Sentinel` representan agrupaciones lógicas, no contenedores adicionales. Asimismo, los roles PRIMARY y SECONDARY de MongoDB, así como MASTER y REPLICA de Redis, corresponden al último estado observado y pueden cambiar durante una elección o un proceso de recuperación.

## 2.3. Distribución de los contenedores

En la última verificación registrada, nuestra infraestructura contaba con **31 contenedores activos del despliegue principal**, distribuidos entre las tres capas y el sistema de monitoreo.

| Grupo | Componentes | Cantidad |
|---|---|---:|
| Presentación | Un proxy de entrada, dos HAProxy, dos Keepalived y tres Nginx | 8 |
| Aplicación | Dos HAProxy, dos Keepalived y tres API Node.js | 7 |
| Datos | Tres Galera, dos proxies SQL, dos Keepalived SQL, tres MongoDB y cinco componentes Redis/Sentinel | 15 |
| Monitoreo | Nagios | 1 |
| **Total** | **Contenedores activos del despliegue principal** | **31** |

Adicionalmente, utilizamos `monitor-995`, un contenedor independiente para el Observatorio 995.

También contamos con `catalog-init`, encargado de preparar el catálogo y los datos iniciales de MongoDB. Su ejecución termina normalmente con código de salida `0`, por lo que no necesita permanecer activo como un servicio continuo.

### 2.3.1. Presentación

Esta capa está formada por `presentation-entry`, dos balanceadores HAProxy, dos Keepalived y tres servidores Nginx (`web1`, `web2` y `web3`).

El proxy de entrada publica el puerto `80` de Ubuntu y dirige las conexiones hacia la VIP de presentación. El balanceador activo distribuye las solicitudes entre los servidores Nginx mediante **round-robin**, verificando su disponibilidad a través de peticiones HTTP.

Los nodos web proporcionan la interfaz del catálogo y reenvían las solicitudes `/api/` hacia la capa de aplicación.

Como parte de las mejoras realizadas, configuramos una comprobación HTTP específica para los balanceadores de presentación. Esta permite a Keepalived comprobar que HAProxy continúa respondiendo, en lugar de verificar únicamente que su puerto TCP permanece abierto.

Su configuración y las pruebas de recuperación se explicarán en el capítulo **04. Capa de presentación**.

### 2.3.2. Aplicación

La segunda capa está integrada por dos HAProxy, dos Keepalived y tres instancias Node.js (`app1`, `app2` y `app3`).

Los balanceadores distribuyen las solicitudes mediante **round-robin** y comprueban el endpoint `/health` de cada API antes de enviarle nuevas peticiones.

Las tres instancias comparten la misma lógica y se comunican con los servicios de datos según la operación solicitada.

Entre sus funciones se encuentran la consulta del catálogo, la administración de reseñas y la utilización de la caché Redis.

La implementación de estas funcionalidades se detallará en el capítulo **05. Capa de aplicación**.

### 2.3.3. Datos

Esta capa integra tres tecnologías de almacenamiento con funciones diferentes.

**MariaDB Galera** administra la información del catálogo mediante un clúster de tres nodos con replicación multiprimario. Para evitar la dependencia de un único servidor, incorporamos dos proxies SQL y dos Keepalived que proporcionan la VIP `172.31.0.240:3306`.

**MongoDB** almacena las reseñas mediante el Replica Set `rs0`, integrado por dos miembros de datos y un árbitro. Esta configuración permite realizar elecciones cuando el conjunto necesita establecer un nuevo PRIMARY.

**Redis** funciona como memoria caché del catálogo. Implementamos dos instancias Redis y tres Sentinel, encargados de supervisar el primario y coordinar su recuperación cuando corresponde.

La configuración, replicación y recuperación de estas tecnologías se documentará individualmente en los capítulos **06. MariaDB Galera**, **07. MongoDB Replica Set** y **08. Redis y Sentinel**.

## 2.4. Redes Docker

Para separar la comunicación entre los componentes configuramos **cuatro redes Docker**, cada una con una función dentro de la arquitectura.

| Red | Subred | Uso principal |
|---|---|---|
| `edge` | `172.30.0.0/24` | Entrada HTTP, balanceadores de presentación y servidores Nginx. |
| `application` | `172.31.0.0/24` | Comunicación entre Nginx, balanceadores de aplicación, API y proxies SQL. |
| `database` | Asignada por Docker | Comunicación interna con Galera, MongoDB, Redis y otros componentes de datos. |
| `redis-ha` | `172.29.95.0/24` | Comunicación adicional entre Redis, su réplica y los tres Sentinel. |

Las redes `application`, `database` y `redis-ha` están configuradas como internas, mientras que `edge` contiene el punto de entrada HTTP utilizado por los clientes.

### 2.4.1. Comunicación entre redes

Los servidores `web1`, `web2` y `web3` están conectados a `edge` y `application`. Esto les permite recibir solicitudes desde presentación y reenviar las peticiones correspondientes a las API.

Las instancias `app1`, `app2` y `app3` pertenecen a las redes `application` y `database`, lo que permite comunicarse tanto con los balanceadores como con los servicios de almacenamiento.

Los proxies SQL también participan en ambas redes: reciben conexiones desde las API y las dirigen hacia los nodos MariaDB Galera.

Redis y sus Sentinel utilizan la red `database` y la red adicional `redis-ha`. Las API pueden comunicarse con Sentinel mediante los nombres de servicio disponibles en `database`, sin necesitar una conexión directa a `redis-ha`.

### 2.4.2. Direccionamiento de Redis HA

En la red adicional configuramos las siguientes direcciones:

| Servicio | Dirección IP |
|---|---|
| `redis` | `172.29.95.10` |
| `redis-replica` | `172.29.95.11` |
| `redis-sentinel-1` | `172.29.95.21` |
| `redis-sentinel-2` | `172.29.95.22` |
| `redis-sentinel-3` | `172.29.95.23` |

Estas direcciones corresponden a los contenedores y permanecen independientes del rol que desempeñe cada servidor Redis durante un proceso de failover.

Para acceder a Ubuntu desde Windows utilizamos la dirección `192.168.56.101`, correspondiente a la interfaz Host-Only de VirtualBox. Esta dirección no debe confundirse con las IP internas de Docker ni con las VIP de la arquitectura.

## 2.5. Direcciones IP virtuales y balanceo

Para mantener puntos de acceso estables entre las capas utilizamos tres VIP administradas mediante Keepalived.

| Capa | VIP | Principal | Respaldo |
|---|---|---|---|
| Presentación | `172.30.0.250:80` | `172.30.0.11` | `172.30.0.12` |
| Aplicación | `172.31.0.250:8080` | `172.31.0.11` | `172.31.0.12` |
| SQL / Galera | `172.31.0.240:3306` | `172.31.0.21` | `172.31.0.22` |

Cada par dispone de dos HAProxy y dos Keepalived. Los balanceadores están preparados para atender solicitudes, pero normalmente el tráfico ingresa por el que mantiene la VIP.

Keepalived utiliza VRRP con prioridades nominales de **110 para el principal y 100 para el respaldo**, junto con comprobaciones periódicas del balanceador correspondiente.

| Capa | Comprobación de Keepalived |
|---|---|
| Presentación | HTTP mediante `/__haproxy_alive_995`. |
| Aplicación | TCP sobre el puerto `8080`. |
| SQL / Galera | TCP sobre el puerto `3306`. |

Los contenedores Keepalived comparten el espacio de red de su HAProxy correspondiente mediante `network_mode: service:...`. Por ello, las VIP se asignan a la interfaz compartida y no a un contenedor independiente.

Es importante distinguir las funciones de estas herramientas: **HAProxy distribuye las conexiones entre servidores disponibles, mientras que Keepalived administra la titularidad de la VIP y su posible transferencia al respaldo**.

Durante el desarrollo comprobamos el funcionamiento de estos mecanismos mediante pruebas controladas de failover. Los procedimientos, interrupciones observadas y resultados obtenidos se explicarán en el capítulo **10. Alta disponibilidad y caos**.

## 2.6. Recorrido de las solicitudes

Para comprender cómo se comunican los componentes, identificamos el recorrido de una solicitud desde el cliente hasta los servicios de datos.

### 2.6.1. Acceso a la aplicación

Cuando un usuario accede al sistema, su solicitud llega al puerto `80` de Ubuntu.

El contenedor `presentation-entry` dirige la conexión hacia la VIP de presentación y el HAProxy activo selecciona uno de los tres servidores Nginx.

El servidor seleccionado proporciona los archivos correspondientes a la interfaz web.

### 2.6.2. Consulta del catálogo

Cuando el navegador solicita información del catálogo mediante una ruta `/api/`, Nginx reenvía la petición hacia la VIP `172.31.0.250:8080`.

El balanceador de aplicación selecciona una de las tres instancias Node.js, que intenta consultar primero Redis.

Si la información está disponible en caché (*cache hit*), puede devolverla directamente. En caso contrario (*cache miss*), la API consulta Galera mediante la VIP SQL `172.31.0.240:3306` y posteriormente intenta almacenar el resultado en Redis.

La clave `store:products:cheapest` tiene una vigencia configurada de **60 segundos**.

Con este mecanismo buscamos reutilizar consultas recientes y disminuir los accesos repetidos a la base de datos SQL.

### 2.6.3. Consulta y registro de reseñas

Las operaciones relacionadas con las reseñas utilizan MongoDB.

La API consulta los documentos correspondientes desde la colección `product_reviews` del conjunto réplica `rs0`.

Cuando se registra una nueva reseña, la aplicación valida la información recibida y comprueba en Galera que el producto exista. Posteriormente, inserta el documento en MongoDB.

De esta manera, Galera mantiene el catálogo y MongoDB administra las reseñas asociadas a los productos.

### 2.6.4. Identificación de los componentes

Durante las verificaciones utilizamos la cabecera HTTP `X-Request-Trace`, que permite reconocer los componentes lógicos que participaron en determinadas solicitudes.

También se utilizan encabezados como `X-Presentation-LB`, `X-Web-Node` y `X-Application-LB`, con los cuales identificamos los balanceadores y nodos involucrados.

Esta información fue útil para comprobar la distribución del tráfico y observar el recorrido de las solicitudes durante las pruebas.

Las trazas representan información lógica generada por la aplicación, no una captura completa del tráfico de red.

## 2.7. Monitoreo y servicios auxiliares

Para supervisar el funcionamiento del sistema utilizamos diferentes herramientas.

**Nagios** forma parte del despliegue principal y publica su interfaz mediante el puerto `8088` de Ubuntu. Su configuración incluye comprobaciones HTTP y TCP para 15 hosts y 15 servicios definidos en el laboratorio.

**Observatorio 995** se ejecuta mediante el contenedor independiente `monitor-995`. Nos permitió visualizar el estado de la infraestructura, los roles de las bases de datos, las VIP y las trazas lógicas generadas por las solicitudes.

En nuestro entorno, su interfaz utiliza el puerto local `7800` de Ubuntu, al que accedimos desde Windows mediante un túnel SSH.

**DockGraph** se utilizó para visualizar los contenedores y sus relaciones con las redes Docker.

También realizamos comprobaciones desde la terminal mediante herramientas como `docker ps`, `docker logs`, `docker stats` y consultas HTTP.

Estas herramientas complementan las pruebas de funcionamiento y disponibilidad, pero no forman parte del recorrido habitual de las solicitudes de los usuarios.

Su configuración y utilización se explicarán en el capítulo **11. Monitoreo y observabilidad**.

## 2.8. Archivos de configuración y alcance

La arquitectura implementada se encuentra definida principalmente en los siguientes archivos del repositorio:

| Archivo o directorio | Contenido |
|---|---|
| [`docker-compose.yml`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/docker-compose.yml) | Servicios base, redes y volúmenes. |
| [`docker-compose.override.yml`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/docker-compose.override.yml) | Mejoras de Galera, MongoDB y Redis. |
| [`docker-compose.redis-ha.yml`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/docker-compose.redis-ha.yml) | Red y direccionamiento de Redis HA. |
| [`haproxy/`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/tree/main/haproxy) | Configuraciones de los balanceadores. |
| [`keepalived/`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/tree/main/keepalived) | Configuraciones VRRP y scripts de comprobación. |
| [`web/nginx.conf`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/web/nginx.conf) | Configuración web y reenvío de las solicitudes `/api/`. |
| [`application/index.js`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/application/index.js) | Lógica de la API y comunicación con los datos. |
| [`application/init-db.js`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/application/init-db.js) | Inicialización del catálogo y de los datos de reseñas. |
| [`docs/GALERA-ROUTING-POOLS.md`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/docs/GALERA-ROUTING-POOLS.md) | Acceso SQL, distribución de conexiones y pools. |
| [`docs/REDIS-HA.md`](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995/blob/main/docs/REDIS-HA.md) | Replicación y supervisión de Redis. |

Para comprender correctamente la infraestructura debemos considerar **los tres archivos Compose en conjunto**, ya que el principal conserva parte de la configuración original y los adicionales incorporan las mejoras que implementamos.

Con esta arquitectura buscamos mantener separadas las responsabilidades de cada capa, distribuir las solicitudes entre varias instancias y proporcionar mecanismos de recuperación adecuados para los servicios del laboratorio.

Su implementación nos permitió comprobar la comunicación entre los componentes, evaluar el balanceo, estudiar la replicación y observar el comportamiento del sistema ante determinadas fallas.

Sin embargo, es importante considerar que todos los contenedores comparten una misma máquina virtual. Además, `presentation-entry` permanece como un único punto de entrada. Por lo tanto, **la arquitectura no proporciona tolerancia frente a la pérdida completa del host ni garantiza que todas las solicitudes terminen sin interrupciones durante un failover**.

Estas condiciones forman parte del alcance de nuestra implementación y se tendrán en cuenta en la interpretación de los resultados.

En los siguientes capítulos documentaremos el entorno de instalación, la configuración específica de cada servicio, las pruebas realizadas y las evidencias obtenidas.

---

**Repositorio del proyecto:** [Sistemas Distribuidos — Tarea #995](https://github.com/Davidisai28/sistemas-distribuidos-Tarea-995)

**Siguiente capítulo:** 03. Entorno e instalación.

[Volver al inicio de la Wiki](Home)
