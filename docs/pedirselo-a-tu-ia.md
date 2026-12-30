[← Inicio](../README.md)

# Pídeselo a tu IA

Mensajes listos para copiar y construir el panel con Claude Code o Codex. No
necesitas escribir código, pero sí leer lo que propone y probar cada etapa.

## Prepara tu proyecto

1. Crea una carpeta vacía para tu panel y copia ahí esta guía, dentro de `guia/`.
2. Guarda el archivo de instrucciones de abajo como `AGENTS.md`, en la raíz.
3. Abre la carpeta con tu IA y empieza por la etapa 0.

Claude Code y Codex leen `AGENTS.md` al empezar. Si tu proyecto ya tiene un
`CLAUDE.md`, Claude lee ese: agrégale una línea que diga `@AGENTS.md`.

```markdown
# Instrucciones del proyecto

Construimos un panel personal, de una sola persona, siguiendo `guia/docs/`.

- Antes de cada etapa lee su sección en `guia/docs/etapas.md` y lo que necesites de
  `guia/docs/arquitectura.md` y `guia/docs/seguridad.md`.
- Trabaja en una sola etapa. No adelantes partes de las siguientes.
- Los nombres de la guía son ejemplos. Propón otros para este proyecto.
- Consulta la documentación de las versiones instaladas; no confíes en tu memoria.
- Escribe primero la prueba y luego el código.
- Usa solo datos falsos en pruebas y demos.
- Nunca leas, muestres ni guardes en git claves, contraseñas o archivos `.env` con
  valores. Si falta una, dime su nombre y yo la pongo.
- Pregúntame antes de instalar algo de pago, publicar, borrar datos o tocar la base
  de producción.
- Si algo falla o no lo pudiste probar, dilo.
- Explícame todo en español sencillo.
```

## Claude Code o Codex

Los mensajes son los mismos. Solo cambia un comando:

| Para | Claude Code | Codex |
|---|---|---|
| Pedir un plan antes de cambiar nada | `/plan` | `/plan` |
| Ver qué cambió | `/diff` | `/diff` |
| Revisar los cambios | `/code-review` | `/review` |
| Empezar una conversación nueva | `/clear` | `/clear` |

Los comandos pueden cambiar con las versiones. Si uno no existe, pide lo mismo con
tus palabras.

## Repite este ciclo en cada etapa

**1. Pide el plan.** Escribe `/plan` y pega el mensaje de la etapa, que está más
abajo. Lee la propuesta y pregunta lo que no entiendas.

**2. Pide que lo construya.**

```text
El plan está bien. Constrúyelo en pasos pequeños, con pruebas. Al terminar, dime
qué hiciste, qué probaste y qué tengo que hacer yo.
```

**3. Pide una revisión.** Usa el comando de revisión, o este mensaje. Si tienes las
dos herramientas, deja que una revise lo que hizo la otra.

```text
Revisa los cambios de esta etapa como si los hubiera escrito otra persona. Busca
errores, accesos sin permiso y datos que se puedan filtrar. Compáralos con la lista
de la etapa en guia/docs/etapas.md y dime qué falta. No cambies nada todavía.
```

**4. Compruébalo tú.** Cada etapa termina con un «Listo cuando». Pruébalo con tus
manos antes de seguir.

```text
Dame los pasos exactos para comprobar yo mismo el «Listo cuando» de esta etapa.
```

**5. Guarda y empieza de nuevo.** Usa una conversación nueva en cada etapa, para que
la IA no arrastre lo anterior.

```text
Marca en guia/docs/etapas.md lo que quedó hecho y comprobado. Anota en AGENTS.md
solo lo que haga falta recordar. Revisa que no haya claves en los cambios y haz un
commit.
```

## Mensajes por etapa

### Etapa 0 · Preparación

```text
Vamos con la etapa 0 de guia/docs/etapas.md. Antes de proponer nada, hazme una por
una las preguntas necesarias para saber qué partes del panel quiero, qué espacios
tendrá, dónde lo voy a publicar y cuánto quiero gastar. Después propón las
herramientas concretas, con su costo, y qué etapas me puedo saltar.
```

### Etapa 1 · Contenido en Markdown

```text
Planea la etapa 1. Todo el acceso a las notas pasa por una sola interfaz, y al
editar una nota solo cambia su encabezado. Empieza por esa interfaz y sus pruebas,
con las notas de ejemplo. Las pantallas van después.
```

### Etapa 2 · Notas en la nube

```text
Planea la etapa 2. Usa la misma interfaz de la etapa 1, sin cambiar las pantallas.
Prueba con un repositorio de juguete. Dime qué token tengo que crear y con qué
permisos exactos; yo lo pongo en su lugar.
```

### Etapa 3 · Identidad

```text
Planea la etapa 3. Solo debe entrar mi cuenta. Si falta una variable o algo falla,
no entra nadie. Incluye pruebas de otra cuenta, de un token vencido y de un token de
agente usado como sesión web. Guíame paso a paso en lo que deba configurar yo.
```

### Etapa 4 · Datos y reglas

```text
Planea la etapa 4 con las tablas de guia/docs/arquitectura.md como punto de partida.
Los permisos y el historial van en una sola capa, sin pantallas. Muéstrame la
migración antes de aplicarla, y aplícala solo en la base local.
```

### Etapa 5 · Inicio, espacios y diseño

```text
Planea la etapa 5. Antes de programar, enséñame dos o tres propuestas de diseño para
el teléfono y la computadora, con datos inventados. Cuando elija una, constrúyela
bloque por bloque y enséñame cómo se ve cada uno.
```

### Etapa 6 · Agentes por MCP

```text
Planea la etapa 6. Empieza con una sola herramienta de prueba, para comprobar que mi
asistente se conecta. Cuando funcione, quítala y agrega las reales. Ninguna debe
aprobar, deshacer ni cambiar permisos. Prueba también con un agente sin permisos y
con uno revocado.
```

### Etapa 7 · Historial, deshacer y aprobaciones

```text
Planea la etapa 7. Un agente nunca borra: crea una solicitud. Incluye pruebas de lo
difícil: el registro cambió después de pedirlo, dos respuestas al mismo tiempo y un
agente revocado con solicitudes pendientes.
```

### Etapa 8 · Página pública de citas

```text
Planea la etapa 8. Cualquiera puede abrir esta página, así que empieza por cómo
podrían abusar de ella y cómo lo evitamos. Debe quedar apagada hasta que yo la
encienda. Si no se puede leer un calendario, no muestra horarios.
```

### Etapa 9 · Registros propios de cada espacio

```text
Planea la etapa 9 para mi espacio de [nombre]. Pregúntame qué anoto hoy, con qué
frecuencia y qué quiero ver de un vistazo. Lo planeado y lo hecho se guardan por
separado.
```

### Etapa 10 · Métricas de redes

```text
Planea la etapa 10 solo para [red social]. Lee primero su documentación oficial y
dime qué permisos pide, qué datos da y qué límites tiene. Quiero solo lectura. Prueba
con una o dos publicaciones y una copia de mis notas antes de traer todo.
```

### Etapa 11 · Recolector del estado del código

```text
Planea la etapa 11. El programa solo lee mis proyectos. Haz primero el modo de ensayo
que muestra lo que se enviaría, sin enviarlo. No sigas hasta que yo revise esa salida.
```

### Etapa 12 · Respaldo y operación

```text
Planea la etapa 12. Quiero un respaldo diario cifrado y una restauración ensayada en
una base vacía. Dime qué llave guardo yo y dónde. Después escribe una página con qué
hacer si el panel se cae, si pierdo un acceso o si se filtra una clave.
```

## Cuando algo no sale bien

**Da un error**

```text
Esto hice: […]. Esto esperaba: […]. Esto pasó: […]. Encuentra la causa antes de
cambiar algo y explícamela. Luego escribe una prueba que falle por ese error y
arréglalo.
```

**Lleva varios intentos sin resolverlo**

```text
Detente. Resume qué probaste, qué descartaste y qué no sabes todavía. Propón dos
caminos distintos y dime cuál recomiendas.
```

**Cambió más de lo que pediste**

```text
Enséñame qué cambios no hacían falta para lo que pedí. Déjalos fuera, sin perder el
resto.
```

**No entiendes lo que propone**

```text
Explícamelo sin términos técnicos: qué gano, qué arriesgo y qué pasa si no lo hago.
```

## Antes de abrirlo a internet

```text
Recorre guia/docs/seguridad.md punto por punto. En cada uno dime si se cumple, con
qué archivo o prueba lo comprobaste y qué falta. Si no lo pudiste comprobar, dilo;
no lo des por bueno. No cambies nada todavía.
```

La revisión de una IA ayuda, pero no garantiza que todo sea seguro. Las pruebas de
acceso, como entrar con otra cuenta, hazlas tú.

## Lo que te toca a ti

- **Las claves.** Escríbelas tú en `.env` o en el hosting. No las pegues en el chat.
  Si pegaste una, cámbiala.
- **Las cuentas y los pagos.** Crea tú las cuentas y acepta tú los términos.
- **Los permisos.** Lee cada comando antes de aprobarlo. No quites todas las
  confirmaciones para ir más rápido.
- **Las decisiones sin vuelta atrás.** Publicar, borrar y tocar producción pasan por
  ti.
