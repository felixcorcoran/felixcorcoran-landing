# Chuleta de entrevista: la plataforma del Radar de subvenciones

Para estudiarla ahora (el mínimo) y repasarla antes de cada entrevista. Todo sale del README y de
las decisiones de `subvenciones/plataforma` (rama `plataforma-fase-5`).

---

## 1. El proyecto en dos minutos

> Tengo en producción un radar de subvenciones para pymes y autónomos
> (subvenciones.felixcorcoran.es). Funciona a coste cero: una web estática y tareas programadas.
>
> Para practicar cómo lo haría una empresa, lo reconstruí como una plataforma de cinco servicios
> en Spring Boot, con arquitectura hexagonal. Los servicios se comunican por Kafka, y cada uno tiene
> su propia base de datos PostgreSQL. Recogida baja las convocatorias de la BDNS. Lectura lee las
> bases con IA (Gemini). Encaje decide si un negocio puede pedirlas. Avisos manda los correos.
> Preguntas responde dudas sobre las bases citando el texto literal.
>
> Encima hay seguridad con Keycloak (OAuth2), trazas y métricas con OpenTelemetry y Grafana, un
> chart de Helm para Kubernetes y Terraform para AWS. Lo desplegué en EKS con RDS, lo probé y lo
> apagué, porque mantenerlo encendido cuesta dinero y la web real no lo necesita.
>
> Lo diseñé y lo dirigí yo, y el código lo escribí con Claude Code. Las reglas del encaje son las de
> la web real: una prueba compara 3.600 casos con el código de la web y tienen que dar lo mismo.

**Si te preguntan «¿lo programaste tú?»:** «Diseñé la arquitectura, tomé las decisiones y dirigí
el desarrollo con un asistente de IA. Lo revisé y lo probé, y sé explicar cada pieza y por qué está
así.» No digas más ni menos que eso.

---

## 2. El mapa

```
BDNS ─► recogida ──«convocatorias»──► lectura (Gemini) ──«convocatorias.leidas»──┬─► encaje ◄── REST
        (6:30)                          (cada hora)                               ├─► avisos ──► correo
                                                                                  └─► preguntas (pgvector)
Desde fuera: pasarela (8000) ─► servicios.   Identidad: Keycloak.   Observabilidad: Grafana.
```

- Las flechas con «» son **tópicos de Kafka**.
- La única llamada directa es de **avisos a encaje, por REST** (decisión 0005).
- Cada servicio tiene **su base de datos**: ninguno lee las tablas de otro.

---

## 3. Cada pieza explicada

### Arquitectura hexagonal (puertos y adaptadores)

**Qué es:** el código se separa en tres capas.
- `dominio`: las reglas del negocio en Java puro, sin Spring, sin JSON y sin base de datos.
- `aplicacion`: los casos de uso.
- `adaptadores`: lo que habla con el mundo exterior (REST, PostgreSQL, Kafka).

**Por qué aquí:** las reglas del encaje son el corazón del producto, y los datos le llegan por
caminos distintos: REST, Kafka o un JSON. Si cambia la entrada, solo se añade un adaptador. El
dominio no se toca.

**Cómo se garantiza:** `ArquitecturaTest` (ArchUnit) rompe el build si el dominio importa Spring,
Jackson o JDBC.

**Capa anticorrupción** (`adaptadores/radar`): traduce el JSON de la web, que trae textos como
`"si"` o `"no_consta"`, al modelo del dominio, que usa enumerados y fechas de verdad. Así el formato
de fuera no se mete en las reglas.

**Pega que debes reconocer:** hay más clases y más código de traducción que en un CRUD normal.
Compensa porque aquí hay lógica de negocio de verdad. Para un CRUD simple no lo usarías.

### Kafka (eventos entre servicios)

**Qué es:** un registro de mensajes. Un servicio publica un hecho («se ha leído la convocatoria
X») y los que estén interesados lo consumen cuando pueden.

**Por qué no REST entre todos:** cada paso va a su ritmo. La lectura depende del cupo gratuito de
Gemini y puede ir días por detrás. Con REST, si un servicio se cae, para a los demás. Con Kafka,
cada uno sigue a su ritmo.

**Detalles que te pueden preguntar:**
- **Clave = código de la convocatoria.** Todos los eventos de una misma convocatoria caen en la
  misma partición, y Kafka solo garantiza el orden dentro de una partición. Así una relectura nunca
  adelanta a la lectura anterior.
- **«Al menos una vez».** Kafka puede entregar un mensaje repetido. Por eso el consumidor es
  **idempotente**: apunta el `id` del evento en la tabla `eventos_procesados`, en la misma
  transacción que el cambio. Si el mensaje vuelve a llegar, no hace nada.
- **DLT (cola de errores, *dead letter topic*).** Un fallo pasajero se reintenta con espera
  creciente. Un mensaje que nunca se podrá procesar (por ejemplo, un JSON roto) va a
  `convocatorias.leidas.dlt` con el error en las cabeceras, y la partición sigue avanzando. Si no, un
  solo mensaje malo lo bloquearía todo.
- **Sobre con versión:** cada evento lleva `id`, `tipo`, `version`, `ocurrido` y los datos. Así
  el formato puede evolucionar sin romper a los consumidores.
- Kafka en modo **KRaft**, sin ZooKeeper.

### Outbox transaccional

**El problema:** la recogida guarda la convocatoria en PostgreSQL y luego tiene que avisar en
Kafka. Son dos sistemas distintos y no comparten transacción.
- Si guarda y el servicio se cae antes de publicar, el evento se pierde.
- Si publica y luego falla el guardado, ha anunciado algo que no existe.

**La solución:**
1. El evento se escribe en una tabla `outbox`, **en la misma transacción** que la convocatoria:
   quedan las dos cosas o ninguna.
2. Un proceso aparte (`RelevoOutbox`, cada segundo) lee lo pendiente en orden, lo envía a Kafka,
   espera la confirmación (`acks=all`) y lo marca como publicado.
3. Si el envío falla, se reintenta. Puede salir algún evento repetido, pero para eso los
   consumidores son idempotentes.
4. `FOR UPDATE SKIP LOCKED`: si hay dos copias del servicio, no publican la misma fila a la vez.

**Alternativa descartada: Debezium (CDC).** Lee el registro de cambios de PostgreSQL y evita el
sondeo cada segundo, pero añade Kafka Connect y otra pieza que mantener. Con decenas de eventos al
día no compensa.

> Frase para recordar: **outbox en el productor + idempotencia en el consumidor = ningún evento se
> pierde y ninguno se aplica dos veces.**

### Avisos pregunta al encaje por REST (la excepción)

Las reglas del encaje viven en un solo servicio. Avisos le pregunta por REST una vez por persona en
la pasada de las 9:00. La otra opción era que el encaje conociera los perfiles de todos los
suscriptores, pero entonces los datos personales estarían en dos sitios. **La pega:** es una
dependencia síncrona. Si el encaje no responde, la pasada se para sin marcar nada como enviado y se
repite en la siguiente.

### IA: lectura y preguntas (RAG)

**Lectura:** Gemini lee las bases del PDF y extrae qué financia, para quién, cuánto, el plazo y
los requisitos. Lo que no está en el documento queda como «no consta». La respuesta se valida antes
de guardarla. Además hay una cadena de modelos: si uno agota su cupo gratuito del día, se pasa al
siguiente.

**Preguntas = RAG** (*retrieval-augmented generation*):
1. El PDF se parte en pasajes, sin cruzar de página.
2. Cada pasaje se convierte en un vector (embeddings de Gemini, 768 dimensiones) y se guarda en
   PostgreSQL con **pgvector** (índice HNSW, para buscar rápido por parecido).
3. Ante una pregunta, se buscan los 6 pasajes más parecidos y Gemini responde solo con ellos.
4. **Comprobación en código:** cada cita tiene que aparecer tal cual en su pasaje. Si no queda
   ninguna cita válida, la respuesta es «no consta». Así se evita que la IA se invente cosas.

**Evaluación:** 20 preguntas reales con su respuesta esperada. En las 4 preguntas cuya respuesta
no está en las bases, no se inventó nada (0 de 4). Acertó si constaba o no en 18 de 20. Los fallos
fueron del lado prudente. En CI se pasa con respuestas grabadas, para no gastar cupo.

### Seguridad: Keycloak, OAuth2 y la pasarela

- **Keycloak** es el proveedor de identidad: emite los tokens (JWT).
- **Cada servicio es un *resource server*:** valida la firma, el emisor y la caducidad del token
  con las claves públicas de Keycloak. No hay sesiones ni cookies, y por eso tampoco hace falta CSRF.
- **Las reglas están en un módulo común** (`seguridad`). Cada servicio solo declara qué rutas son
  públicas y cuáles son de administración. **Lo que no está en ninguna lista pide un usuario
  autenticado**, así que nada queda abierto por olvido.
- **La pasarela** (Spring Cloud Gateway) es la única entrada: reparte las rutas, atiende CORS y
  limita peticiones por IP. **No valida tokens:** los pasa tal cual y valida cada servicio. Si la
  pasarela se configura mal, o alguien llega sin pasar por ella, no se abre nada. Eso es **defensa
  en profundidad**.
- **Clientes:** `operaciones` usa *client credentials* (máquina a máquina) y tiene el rol `admin`.
  `solo-lectura` no tiene el rol, y sirve para probar el 403.
- **401 frente a 403:** 401 = no sé quién eres (sin token o token inválido). 403 = sé quién eres,
  pero no tienes permiso.
- **Pega:** el límite por IP vive en la memoria de la pasarela. Con varias copias de la pasarela
  habría que llevarlo a un almacén compartido, como Redis.

### Observabilidad: OpenTelemetry y Grafana

- **Tres señales:** trazas (el recorrido de una petición), métricas (números a lo largo del tiempo)
  y logs. Aquí se exportan trazas y métricas por OTLP. Los logs llevan el id de la traza.
- **Una traza = una petición seguida de punta a punta**, por todos los servicios. Cada tramo es un
  *span*. El contexto viaja en la cabecera `traceparent`, también dentro de los mensajes de Kafka.
- **Métricas propias:** mensajes que acaban en una DLT, eventos pendientes en la outbox y
  antigüedad del evento más viejo.
- **Cuatro alertas por correo:** algún mensaje en una DLT, la outbox lleva más de 5 minutos sin
  publicar, más de 5 errores 5xx en 10 minutos, y un servicio que deja de mandar métricas. Se
  probaron rompiendo cosas a propósito.
- **Muestreo del 100 %**, porque hay poco tráfico. Con mucho tráfico se bajaría.

### Kubernetes y Helm

- **Kubernetes** ejecuta los contenedores y los mantiene vivos. Un *pod* es una copia de un
  servicio en marcha.
- **Helm** es como un gestor de paquetes: un *chart* es una plantilla con todos los ficheros de
  Kubernetes, y `values.yaml` es lo que cambia en cada entorno.
- **En el chart:** comprobaciones de arranque, de vida y de disponibilidad (*startup*, *liveness*,
  *readiness*), límites de memoria, contenedores sin privilegios y las contraseñas en un `Secret`.
- **Contenedor previo (*init container*):** antes de arrancar, cada servicio espera a PostgreSQL y
  crea su base si falta.
- **kind** = Kubernetes dentro de Docker, para probar en local.
- `infra.activada`: en local el chart también levanta PostgreSQL, Kafka y Keycloak. En AWS,
  PostgreSQL viene de RDS.

### AWS y Terraform

- **Terraform** describe la infraestructura en código. `apply` la crea y `destroy` la borra entera
  (aquí, 32 recursos).
- **EKS** es el Kubernetes gestionado de AWS. **RDS** es PostgreSQL gestionado. **ECR** guarda las
  imágenes Docker.
- **Decisiones para que salga barato:** sin NAT Gateway ni balanceador (cobran por hora aunque no
  se usen); se entra con `kubectl port-forward`. Kafka y Keycloak van dentro del clúster en vez de
  MSK o Cognito, que costarían más que todo lo demás junto. El código no cambia: los servicios solo
  reciben direcciones por variables de entorno.
- **Qué falta para producción** (sabértelo te hace parecer sénior): subredes privadas con NAT, MSK,
  RDS en varias zonas con copias, un Ingress con certificado TLS y el estado de Terraform en S3.

### Pruebas y CI

- **Testcontainers:** las pruebas levantan PostgreSQL, Kafka y Keycloak reales en Docker. Nada de
  bases de datos de mentira.
- **Prueba de contrato:** 3.600 casos (300 convocatorias × 60 negocios) calculados por el código
  TypeScript de la web. El servicio Java tiene que dar el mismo resultado y los mismos motivos.
- **GitHub Actions:** compila, pasa las pruebas, construye las imágenes, comprueba el chart y hace
  `terraform validate`. Si una prueba con Testcontainers se salta en CI, el build falla.

---

## 4. Tres historias para contar

Cuéntalas como «qué pasó, por qué y cómo se resolvió». No digas que lo depuraste tú solo si no
fue así.

**1. La traza que se cortaba en la outbox.**
La traza de una recogida terminaba al guardar en la base de datos, porque el evento lo publica más
tarde otro hilo (el relevo), sin contexto de traza. **Solución:** al guardar el evento en la outbox,
se guarda también el `traceparent` de la traza en curso (columna `traza`, migración
`V2__traza_en_outbox.sql`). Al publicar, el relevo abre un *span* hijo de ese contexto. Ahora una
recogida se ve en una sola traza: pasarela → recogida → llamadas a la BDNS → publicación → consumo
en la lectura. **Detalle extra:** en la primera prueba, las comprobaciones de salud y el sondeo del
relevo cada segundo llenaban Grafana de ruido, así que se dejaron de trazar.

**2. El grupo de nodos de EKS que se quedaba colgado.**
Con el plan gratuito de AWS, el grupo de nodos con `t3.large` se quedaba en «creando» para
siempre, sin ningún error. El motivo solo aparecía en **CloudTrail**: el plan gratuito solo deja
lanzar instancias de la capa gratuita. **Solución:** `m7i-flex.large`, la única de esa capa con
memoria suficiente. **Lección:** si AWS no da error, mira CloudTrail.

**3. La alerta de la cola de errores que nunca saltaba.**
El contador de mensajes en la DLT aparece por primera vez cuando llega el primer mensaje roto. Como
no tiene un valor anterior, `increase()` de Prometheus no ve ningún aumento. **Solución:** la
alerta compara el valor actual con el de hace 15 minutos. Se probó con un mensaje roto, y llegaron
los tres correos (de encaje, avisos y preguntas).

**De reserva:** en `terraform apply`, las credenciales de `aws login` caducan a los 15 minutos. Lo
creado queda marcado como *tainted* (dañado). Se le quita la marca con `terraform untaint` para no
recrear el clúster y se vuelve a lanzar con credenciales nuevas.

---

## 5. Preguntas que te pueden hacer

| Pregunta | Respuesta corta |
| --- | --- |
| ¿Por qué microservicios para algo tan pequeño? | Para la web real no hacen falta: funciona a coste cero sin ellos. Esto es un ejercicio para practicar cómo lo haría una empresa, y lo digo así. |
| ¿Qué pasa si Kafka se cae? | Los productores siguen guardando en la outbox, y el relevo publica cuando Kafka vuelve. No se pierde nada. |
| ¿Y si un consumidor recibe un evento dos veces? | Lo descarta por el `id` del evento (tabla `eventos_procesados`). |
| ¿Y un mensaje que no se puede procesar? | Va a la DLT, salta una alerta y la partición sigue. |
| ¿Cómo garantizas el orden? | Con la clave = código de la convocatoria: misma partición, mismo orden. |
| ¿Por qué validar el token en cada servicio y no solo en la pasarela? | Defensa en profundidad: si alguien se salta la pasarela, sigue sin entrar. |
| ¿Cómo evitas que la IA se invente cosas? | Las citas se comprueban en código, y sin cita válida la respuesta es «no consta». Se mide con una evaluación de 20 preguntas. |
| ¿Por qué no está desplegado? | Por coste: EKS, nodos y RDS se cobran por hora. Lo levanté, lo probé, lo grabé y lo borré con `terraform destroy`. La web real sigue a coste cero. |
| ¿Qué cambiarías para producción? | Subredes privadas con NAT, MSK, RDS en varias zonas, Ingress con TLS, el estado de Terraform en S3 y el límite por IP en Redis. |

---

## 6. Glosario rápido

- **Idempotente:** hacerlo dos veces da el mismo resultado que hacerlo una.
- **Partición (Kafka):** un trozo de un tópico. El orden solo se garantiza dentro de cada una.
- **Offset:** por dónde va leyendo un consumidor. Se confirma después de guardar el cambio.
- **Consumer lag:** cuántos mensajes lleva de retraso un consumidor. Sale en el panel.
- **JWT:** el token firmado que dice quién eres y qué roles tienes.
- **OIDC:** OAuth2 más la parte de identidad (quién es el usuario).
- **Client credentials:** el flujo de OAuth2 para máquinas, sin usuario.
- **PKCE:** protección para clientes públicos, como una web en el navegador.
- **Span:** un tramo de una traza.
- **p95:** el 95 % de las peticiones tarda menos que este valor.
- **Flyway:** migraciones de base de datos versionadas (`V1__…sql`, `V2__…sql`).
- **HNSW:** índice para buscar vectores parecidos rápidamente.

---

## Cómo estudiarla

1. Di el resumen de la sección 1 en voz alta hasta que te salga sin leer.
2. Por cada pieza de la sección 3, explica qué es y por qué está en una frase cada cosa.
3. Cuenta las tres historias en un minuto cada una.
4. Pídeme que te haga de entrevistador con las preguntas de la sección 5 y otras que no estén aquí.
