# Vídeo de la demo: plataforma del Radar de subvenciones

Unos 2 minutos y 45 segundos, grabado en local con `docker compose` (coste cero). Es para LinkedIn y
el README: la mayoría lo ve **sin sonido**, así que cada escena lleva un rótulo corto en pantalla y
el texto hablado va además en subtítulos.

Lo que se cuenta, en una frase: *el radar funciona en producción gratis; lo he reconstruido como lo
haría una empresa, y aquí se ve funcionando.*

## Antes de grabar

**Herramientas (vienen con Windows 11):**

- Grabar: Recortes (`Win + Mayús + R`) o la Barra de juegos (`Win + Alt + R`). Pantalla a 1920 × 1080.
- Montar, cortar, rótulos y subtítulos automáticos: Clipchamp.

**Preparar la pantalla:**

- Terminal con letra grande (unos 16 pt) y tema oscuro; navegador con zoom al 125 %.
- Cierra notificaciones (`Win + N` → No molestar) y quita marcadores y pestañas personales.
- No enseñes `.env.local`, ni la clave de Gemini, ni el secreto del realm (aunque sea el de local,
  mejor guardarlo en una variable antes de grabar).

**Dejar la plataforma lista (desde `subvenciones/plataforma`, en Git Bash):**

```sh
export GEMINI_API_KEY=…            # la del proyecto sin facturación
docker compose up --build -d
TOKEN=$(curl -s localhost:8180/realms/subvenciones/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=operaciones -d client_secret="$SECRETO" \
  | jq -r .access_token)
```

Haz antes, sin grabar, la secuencia de avisos del README (avisos → recogida → lectura → avisos) con
una suscripción confirmada, para que en Mailpit ya haya un correo de avisos de verdad. Y deja indexada
la convocatoria de la escena 4 (`POST /api/v1/indices`).

**Ensaya una vez entera.** Las escenas se graban por separado y se unen en Clipchamp: si algo tarda
(la recogida tarda un par de minutos por la pausa con la BDNS), se corta la espera.

## Escenas

### 1 · El radar en producción (0:00–0:12)

- **Pantalla:** subvenciones.felixcorcoran.es, el asistente respondiendo y la lista «Puedes pedirla».
- **Rótulo:** «En producción · coste cero»
- **Voz:** «Este es mi Radar de subvenciones: cada mañana recoge las ayudas nuevas de toda España y
  te dice a cuáles puede optar tu negocio. Funciona gratis, con una web estática y tareas
  programadas. Lo he reconstruido como lo llevaría una empresa.»

### 2 · La arquitectura (0:12–0:30)

- **Pantalla:** el diagrama «Cómo encaja todo» del README de `plataforma/`.
- **Rótulo:** «Spring Boot · Kafka · PostgreSQL · Keycloak · Kubernetes»
- **Voz:** «Cinco servicios Spring Boot con arquitectura hexagonal, unidos por Kafka: recogida,
  lectura con IA, encaje, avisos y preguntas. Cada uno con su base de datos, y una pasarela con
  OAuth2 delante.»

### 3 · Todo arrancado (0:30–0:40)

- **Pantalla:** `docker compose ps` con todo en marcha.
- **Rótulo:** «Todo en local con un comando»
- **Voz:** «Lo levanto entero con Docker. El mismo chart de Helm lo despliega en Kubernetes.»

### 4 · Recogida real y una traza de punta a punta (0:40–1:15)

- **Pantalla:**
  1. `curl -X POST localhost:8000/api/v1/recogidas -H "Authorization: Bearer $TOKEN"` y su resumen
     (cuántas encontró y guardó). Corta la espera.
  2. Grafana (localhost:3000) → Explore → Tempo → la traza de `POST /api/v1/recogidas`: pasarela →
     recogida → cada llamada a la BDNS → publicación por la outbox → consumo en la lectura.
- **Rótulo:** «Una petición, una traza: cruza Kafka y la outbox»
- **Voz:** «Lanzo una recogida contra la BDNS real. Cada convocatoria sale como evento por una outbox
  transaccional, así que no se pierde aunque el servicio caiga. Y con OpenTelemetry la sigo en una
  sola traza, de la pasarela hasta el servicio que la consume.»

### 5 · Pregunta a la convocatoria (1:15–1:40)

- **Pantalla:** dos preguntas a la misma convocatoria por la pasarela:
  1. Una que las bases responden → respuesta con la cita literal y su página.
  2. Una que las bases no dicen → «no consta».
- **Rótulo:** «IA con citas literales; si no consta, lo dice»
- **Voz:** «Puedes preguntar a las bases de una convocatoria. Responde solo con citas literales y su
  página, y el código comprueba que cada cita está de verdad en el documento. Si no consta, lo dice.
  En la evaluación con 20 preguntas reales no inventó ninguna respuesta.»

### 6 · El aviso por correo (1:40–1:52)

- **Pantalla:** Mailpit (localhost:8025) con el correo de avisos abierto.
- **Rótulo:** «Avisos: solo lo que encaja con tu negocio»
- **Voz:** «Cada mañana, a quien está apuntado le llega un correo con las ayudas nuevas que encajan
  con su negocio. El encaje se comprueba con 3.600 casos calculados por el código de la web.»

### 7 · Seguridad (1:52–2:02)

- **Pantalla:** `node herramientas/prueba-seguridad.mjs infra/keycloak/realm-subvenciones.json`,
  las 8 líneas «bien» (401 sin token, 403 sin rol).
- **Rótulo:** «OAuth2 con Keycloak, comprobado en cada servicio»
- **Voz:** «Sin token, 401; sin el rol de administrador, 403. Cada servicio valida el token por su
  cuenta, no solo la pasarela.»

### 8 · Algo falla y salta la alerta (2:02–2:22)

- **Pantalla:**
  1. Un mensaje roto al tópico `convocatorias.leidas` (como en la prueba del README).
  2. Mailpit: llega el correo de Grafana «Mensajes en una cola de errores». Tarda un par de minutos:
     córtalo.
  3. El panel *Subvenciones › Plataforma* en Grafana.
- **Rótulo:** «Si algo falla, me entero»
- **Voz:** «Si llega un mensaje que no se puede procesar, va a una cola de errores sin bloquear lo
  demás, y Grafana me avisa por correo. Tengo alertas también para la outbox atascada, los errores
  500 y un servicio que deja de responder.»

### 9 · En AWS, y apagado (2:22–2:38)

- **Pantalla:** las capturas de `subvenciones/plataforma/docs/capturas/`: terminal, EKS, RDS y ECR,
  unos 3 segundos cada una.
- **Rótulo:** «EKS + RDS con Terraform · levantado, probado y apagado»
- **Voz:** «Con Terraform lo desplegué en AWS: Kubernetes en EKS y PostgreSQL en RDS. Lo probé con
  datos reales y lo borré con un solo `terraform destroy`, para que no se quede nada costando dinero.»

### 10 · Cierre (2:38–2:48)

- **Pantalla:** el repositorio en GitHub (github.com/felixcorcoran/subvenciones, carpeta `plataforma`).
- **Rótulo:** «Félix Corcoran · desarrollador en Málaga · github.com/felixcorcoran»
- **Voz:** «El código, las pruebas y las decisiones técnicas están en GitHub. Busco trabajo como
  desarrollador en Málaga.»

## Después

- Exporta en 1080p y súbelo como vídeo nativo de LinkedIn (no un enlace a YouTube): se reproduce
  solo en el feed.
- Revisa los subtítulos automáticos: los nombres técnicos (Kafka, Keycloak, BDNS) suelen salir mal.
- Súbelo también al README de `plataforma/` (un enlace a YouTube sin listar o el archivo en el PR).
