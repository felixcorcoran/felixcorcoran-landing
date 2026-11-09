# Publicación de LinkedIn: plataforma del Radar de subvenciones

Va con el vídeo de la demo (`guion-video.md`) como vídeo nativo. Si aún no está el vídeo, sirve con
un carrusel de las capturas de `subvenciones/plataforma/docs/capturas/` (Grafana primero).

Todo lo que dice se puede comprobar en el repositorio. No cita usuarios ni tráfico del radar porque
no hay datos publicados de eso.

---

Mi Radar de subvenciones funciona en producción a coste cero: cada mañana recoge las ayudas nuevas
de toda España, lee sus bases con IA y te dice a cuáles puede optar tu negocio.

Para eso basta una web estática y unas tareas programadas. Pero quería demostrar que sé llevar el
mismo producto como lo haría una empresa, así que lo he reconstruido desde cero:

→ Cinco servicios Spring Boot (Java 25) con arquitectura hexagonal, unidos por Kafka. Outbox
transaccional, consumidores idempotentes y colas de errores.
→ Las reglas de encaje se comprueban con 3.600 casos que calcula el propio código de la web: si la
web dice «puedes pedirla», el servicio dice lo mismo.
→ «Pregunta a la convocatoria»: RAG con pgvector que responde solo con citas literales de las bases
y su página. Si no consta, lo dice. En la evaluación con 20 preguntas reales, 0 respuestas inventadas.
→ OAuth2 con Keycloak, validado en cada servicio y no solo en la pasarela.
→ OpenTelemetry y Grafana: una recogida se sigue en una sola traza, cruzando Kafka y la outbox. Con
alertas por correo, probadas rompiendo cosas a propósito.
→ Kubernetes con Helm y, con Terraform, desplegado en AWS (EKS y RDS). Lo probé con datos reales de
la BDNS y lo borré con un solo terraform destroy.

Lo que más me ha enseñado no estaba en ningún tutorial. Por ejemplo, la traza se cortaba en la
outbox, porque el evento sale de otro hilo más tarde: hubo que guardar el contexto con el evento.
Y en AWS, el grupo de nodos se quedaba «creándose» sin dar ningún error. El motivo estaba en
CloudTrail: el plan gratuito solo deja lanzar ciertos tipos de instancia.

El código, las pruebas y las decisiones técnicas, en GitHub:
github.com/felixcorcoran/subvenciones (carpeta plataforma)

Busco trabajo como desarrollador backend o full-stack en Málaga, híbrido o presencial. Si en tu
equipo encaja este perfil, hablamos.

#Java #SpringBoot #Kafka #Kubernetes #AWS

---

## Notas

- La primera línea es la que se ve antes de «ver más»: tiene que funcionar sola.
- Enlaces: se suele recomendar poner el enlace en el primer comentario y no en el texto, porque se
  cree que LinkedIn enseña menos las publicaciones con enlaces externos. No es un dato oficial; tú
  decides.
- «Híbrido o presencial»: cámbialo si también buscas remoto. Lo puse porque, según tu análisis de
  LinkedIn, en Málaga es donde hay menos competencia (35 de 65 ofertas híbridas).
- Más adelante se puede partir en una serie, un artículo por tema (Kafka y la outbox, la IA con
  citas, AWS con el plan gratuito), como decía el plan de fases.
