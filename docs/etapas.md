[← Inicio](../README.md)

# Etapas

El orden para construirlo, con listas para marcar. Las etapas 1 a 5 ya dan un
panel útil; las demás se agregan cuando hagan falta.

¿Lo vas a construir con Claude o Codex? Aquí están los
[mensajes para cada etapa](pedirselo-a-tu-ia.md).

> Los nombres de variables, tablas, rutas y herramientas son ejemplos inventados.
> Los límites los eliges tú.

Cada etapa termina con algo que se puede usar y comprobar. No empieces la
siguiente con la anterior a medias.

## Etapa 0 · Preparación

- [ ] Crea un repositorio privado y un `.gitignore` que excluya los `.env` con
      valores, las copias de trabajo y los datos exportados.
- [ ] Prepara `sample-notes/` con datos falsos, marcados como falsos.
- [ ] Agrega un comando que copie esas notas a una carpeta desechable.
- [ ] Escribe qué va a hacer el panel y qué **no**.

**Listo cuando:** el proyecto arranca en `localhost` y sus pruebas pasan.

## Etapa 1 · Contenido en Markdown

Cada pieza es una nota con sus datos en el encabezado YAML:

```yaml
---
stage: drafting        # idea, drafting, planned, live
go_live:               # vacío hasta tener una fecha real
outlets: [example]
permalink:
numbers: {}
---
```

Todo acceso a las notas pasa por una sola interfaz. Así, pasar del disco a la nube
no cambia las pantallas:

```ts
export interface NoteShelf {
  list(folder: string): Promise<readonly string[]>;
  open(path: string): Promise<string>;
  /** Cambia solo el encabezado; el texto queda igual, byte por byte. `seen`: lo que leíste antes de editar. */
  patchHeader(path: string, changes: Record<string, unknown>, seen: string): Promise<void>;
  add(path: string, content: string): Promise<void>;
  relocate(from: string, to: string): Promise<void>;
}
```

- [ ] Rechaza rutas absolutas y `..` antes de tocar el disco.
- [ ] Tablero por etapa, calendario con bandeja «sin fecha» y hoja de resultados.
- [ ] Al publicar, la nota cambia de carpeta y conserva nombre y texto.
- [ ] El historial de números solo agrega filas; nunca reescribe.
- [ ] Todo lo que se arrastra también se puede hacer con el teclado.

**Listo cuando:** editar una fecha cambia una sola línea del archivo.

## Etapa 2 · Notas en la nube

- [ ] Implementa la misma interfaz sobre un repositorio **privado**.
- [ ] Usa un token limitado a ese repositorio, solo con permiso de contenido.
- [ ] Haz de cada cambio un commit completo. Nunca fuerces la rama: si alguien
      escribió antes, recalcula sobre lo nuevo.
- [ ] Guarda lecturas en memoria por commit para no descargar todo cada vez.
- [ ] Prueba contra un repositorio de juguete, nunca contra el real.

**Listo cuando:** un cambio hecho en la web aparece en tu editor de notas.

## Etapa 3 · Identidad

Solo entra una persona. Los nombres de los campos del token cambian según el
proveedor; la idea es esta:

```ts
type Claims = Readonly<Record<string, unknown>>;
export type Visitor = "owner" | "assistant" | "nobody";

/** `claims` ya pasó la verificación de firma, emisor, audiencia y vencimiento. */
export function whoIs(claims: Claims, adminSubject: string | undefined): Visitor {
  if (!adminSubject || claims.sub !== adminSubject) return "nobody";
  // Un token emitido para un cliente OAuth es de un agente, aunque lo hayas autorizado tú.
  if ("client_id" in claims) return typeof claims.client_id === "string" && claims.client_id ? "assistant" : "nobody";
  return "owner";
}

/** Solo el desarrollo local puede apagar el inicio de sesión. Un error de escritura no lo apaga. */
export function needsLogin(mode: string | undefined, localLogin: string | undefined): boolean {
  return !(mode === "development" && localLogin === "off");
}
```

- [ ] Confirma cómo distingue tu proveedor un token de agente de una sesión web.
- [ ] Fija el algoritmo de firma que aceptas; no uses el que diga el token.
- [ ] Comprueba la sesión en el proxy **y** otra vez en cada lectura y acción. El
      proxy solo es la primera barrera.
- [ ] Lista las rutas públicas por coincidencia exacta.
- [ ] Deja un solo método de acceso y apaga el registro de cuentas nuevas después
      de entrar por primera vez.
- [ ] Agrega una política de contenido (CSP) con nonce por petición, y cabeceras
      contra iframes y contra adivinar tipos de archivo.

**Listo cuando:** una segunda cuenta real no puede entrar.

## Etapa 4 · Datos y reglas

Cada función de reglas recibe quién la llama y comprueba el permiso ella misma:

```ts
export type Caller =
  | { readonly kind: "owner" }
  | { readonly kind: "assistant"; readonly grants: ReadonlyMap<string, "view" | "edit"> };

export class RuleError extends Error {
  constructor(readonly reason: "missing" | "denied" | "outdated" | "invalid" | "slow_down") {
    super(reason);
  }
}

export function requireAccess(caller: Caller, spaceRef: string, need: "view" | "edit"): void {
  if (caller.kind === "owner") return;
  const access = caller.grants.get(spaceRef);
  if (!access) throw new RuleError("missing"); // no revela que el espacio existe
  if (need === "edit" && access !== "edit") throw new RuleError("denied");
}
```

Guardar compara la revisión en la misma instrucción que escribe:

```sql
update todos
set label = $1, revision = revision + 1
where id = $2 and revision = $3 and removed_at is null
returning *;
-- Sin filas: alguien lo cambió antes. Responde «conflicto», no reintentes a ciegas.
```

- [ ] El cambio y su línea del historial van en la misma transacción.
- [ ] Al mover algo entre espacios, exige permiso en el origen **y** en el destino.
- [ ] Bloquea los permisos mientras lees, para que una revocación simultánea no
      deje pasar una lectura.
- [ ] Traduce los errores internos: afuera, un mensaje genérico; el detalle, al
      registro del servidor y sin secretos.

**Listo cuando:** las reglas tienen pruebas sin abrir ninguna pantalla.

## Etapa 5 · Inicio, espacios y diseño

- [ ] Navegación lateral en escritorio y barra inferior en el teléfono.
- [ ] Inicio con lo atrasado, lo de hoy, lo que viene y lo que espera respuesta.
- [ ] Un botón y un atajo de teclado para capturar un pendiente desde donde sea.
- [ ] Cada bloque carga y falla por su cuenta: uno roto no tumba la página.
- [ ] Temas claro y oscuro con una prueba automática de contraste.
- [ ] El color nunca es la única señal de un estado.
- [ ] Un modo de muestra con datos inventados y avisados en pantalla. Solo
      funciona en desarrollo, sin base remota, y no entra en el build final.
- [ ] Si usas una foto de fondo, quítale los metadatos y recuerda que en una
      página pública la ve cualquiera.

**Listo cuando:** puedes usarlo un día completo desde el teléfono.

## Etapa 6 · Agentes por MCP

| Herramienta de ejemplo | Hace | Permiso |
|---|---|---|
| `browse_spaces` | Lista los espacios que ese agente puede ver | ver |
| `whats_due` | Devuelve lo atrasado y lo de hoy | ver |
| `add_todo` | Crea un pendiente | editar |
| `edit_todo` | Cambia un pendiente, con su revisión | editar |
| `ask_removal` | Pide borrar; no borra | editar |
| `check_request` | Consulta una solicitud propia | la propia |

- [ ] Usa OAuth y registra cada cliente a mano; apaga el registro dinámico.
- [ ] Verifica firma, emisor, audiencia, vencimiento, cuenta y cliente.
- [ ] En cada llamada, busca al agente en tu propia lista. Un token puede seguir
      vigente después de revocarlo; tu lista corta el acceso al instante.
- [ ] Identifica al agente y cuenta la llamada **antes** de leer sus argumentos.
- [ ] Limita las llamadas por agente y el tamaño de textos y listas.
- [ ] No crees herramientas para aprobar, deshacer o cambiar permisos.
- [ ] Trata lo que escribe un agente como texto, nunca como HTML o instrucciones.

**Listo cuando:** un agente sin permisos conecta y no ve ningún dato.

## Etapa 7 · Historial, deshacer y aprobaciones

```text
agente pide borrar ─► solicitud «en espera» ─► tú respondes
                                               ├─ rechazas ─► no pasa nada
                                               └─ aceptas ──► ¿sigue en la revisión que vio?
                                                              ├─ sí ─► se marca como borrado
                                                              └─ no ─► la solicitud caduca
```

- [ ] Solo tú apruebas y deshaces.
- [ ] Deshacer solo funciona con el último cambio de cada registro.
- [ ] Bloquea la solicitud al resolverla: dos clics simultáneos son una respuesta.
- [ ] Revocar a un agente caduca lo que tenía pendiente.
- [ ] Pedir dos veces lo mismo devuelve la misma solicitud.

**Listo cuando:** puedes revertir lo último que hizo un agente.

## Etapa 8 · Página pública de citas

Cualquiera puede abrirla sin sesión, así que merece su propia revisión.

- [ ] Empieza apagada; se abre con una variable explícita.
- [ ] Muestra solo horarios libres, nunca títulos ni detalles de tus eventos.
- [ ] Cuenta los intentos **antes** de crear la reserva: por red, por correo y en
      total. Si no puedes contar, no reserves.
- [ ] Guarda un resumen con llave (HMAC) de la red y del correo, nunca el valor.
- [ ] Toma la dirección del visitante solo de la cabecera que escribe tu hosting.
- [ ] Vuelve a comprobar que el horario esté libre al confirmar.
- [ ] Si un calendario no responde o no se entiende, no ofrezcas horarios.
- [ ] Al descargar calendarios externos: solo HTTPS, solo dominios permitidos
      (también en cada redirección), con límite de tamaño y de tiempo.
- [ ] No escribas en los registros los enlaces privados de tus calendarios.
- [ ] Agrega un límite de visitas en el firewall del hosting.

**Listo cuando:** automatizar cien reservas no crea cien eventos.

## Etapa 9 · Registros propios de cada espacio

Cada tipo de registro es un esquema en código. Un ejemplo con un espacio de lectura:

| Tipo | Campos | Significa |
|---|---|---|
| `reading_plan` | día, título, páginas, indicaciones | lo que piensas leer |
| `reading_done` | día, título, páginas, nota | lo que leíste |
| `reading_season` | nombre, inicio, fin, objetivo | una etapa hacia algo |

- [ ] Guarda lo planeado y lo hecho por separado; nunca los sumes.
- [ ] Deduce «cumplido» comparando ambos; no lo guardes como un estado.
- [ ] Copiar una semana es todo o nada y no escribe sobre una que ya tenga plan.
- [ ] Para planes largos, ofrece una vista previa y un guardado que usen **las
      mismas reglas**. Con un solo conflicto, no se guarda nada.
- [ ] Mandar dos veces el mismo plan no lo duplica.

**Listo cuando:** agregar un tipo nuevo no pide una migración.

## Etapa 10 · Métricas de redes

- [ ] Usa las API oficiales y pide solo permisos de lectura.
- [ ] Antes de guardar un acceso, comprueba qué permite y de qué cuenta es.
      Rechaza el que traiga permisos de más, si la API te deja saberlo.
- [ ] Si el servicio no ofrece un acceso de solo lectura, limita en tu código las
      operaciones que se pueden llamar.
- [ ] Protege la conexión con `state` y, si el servicio lo admite, con PKCE.
- [ ] Cifra los accesos con una llave que no esté en la base:

```ts
import { createCipheriv, createDecipheriv, randomBytes } from "node:crypto";

/** `key`: 32 bytes aleatorios. `account`: un acceso copiado a la fila de otra cuenta no abre. */
export function seal(secret: string, key: Buffer, account: string): string {
  const nonce = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", key, nonce).setAAD(Buffer.from(account));
  const body = Buffer.concat([cipher.update(secret, "utf8"), cipher.final()]);
  return Buffer.concat([nonce, cipher.getAuthTag(), body]).toString("base64url");
}

/** Lanza un error si cambió la llave, la cuenta o el contenido. */
export function unseal(box: string, key: Buffer, account: string): string {
  const raw = Buffer.from(box, "base64url");
  const decipher = createDecipheriv("aes-256-gcm", key, raw.subarray(0, 12), { authTagLength: 16 })
    .setAAD(Buffer.from(account))
    .setAuthTag(raw.subarray(12, 28));
  return Buffer.concat([decipher.update(raw.subarray(28)), decipher.final()]).toString("utf8");
}
```

- [ ] Sincroniza una vez al día con una tarea que no tenga dirección pública. Si
      debe tenerla, exige un secreto.
- [ ] Usa un candado para que no corran dos a la vez.
- [ ] Relaciona cada publicación con su nota por identificador, no por título. Si
      hay duda, pregunta en pantalla en vez de crear otra nota.
- [ ] No pises los números que capturaste a mano.
- [ ] Desconectar anula el acceso en el servicio, no solo en tu base.

**Listo cuando:** sincronizar dos veces seguidas no duplica nada.

## Etapa 11 · Recolector del estado del código

Un programa en tu computadora lee tus repositorios y manda un resumen al panel.

- [ ] Solo lee: no cambia nada en tus proyectos.
- [ ] Envía títulos, ramas, fechas y conteos. No envía código ni conversaciones.
- [ ] Antes de enviar, quita claves, rutas locales y direcciones con credenciales.
- [ ] Incluye un modo de ensayo que muestre lo que se enviaría.
- [ ] Guarda su acceso en el llavero del sistema, no en un archivo.
- [ ] Entra como un agente más, con permiso en un solo espacio.
- [ ] Si una fuente falla, dilo; no la muestres como vacía.

**Listo cuando:** el modo de ensayo no enseña nada que no pondrías en un correo.

## Etapa 12 · Respaldo y operación

- [ ] Respalda la base cada día, cifrada con una llave **pública**. El volcado no
      debe tocar el disco sin cifrar.
- [ ] Guarda la llave privada fuera del servidor y del repositorio.
- [ ] Ensaya la restauración en una base vacía. Un respaldo sin probar no cuenta.
- [ ] Haz que restaurar en una base remota pida una confirmación explícita.
- [ ] Verifica el certificado y el nombre del servidor en cada conexión.
- [ ] Aplica la migración antes de publicar el código que la necesita.
- [ ] Prepara cómo volver atrás antes de cada publicación.

**Listo cuando:** restauraste un respaldo y el panel funcionó con él.

## Pruebas

| Nivel | Qué cubre |
|---|---|
| Unidad | Fechas, estados, validación y lectura de notas |
| Reglas | Permisos, conflictos, historial y aprobaciones con Postgres embebido |
| Concurrencia | Candados y dobles envíos con conexiones reales |
| Integración | La puerta MCP con el cliente oficial y servicios simulados |
| Navegador | Entrar, capturar, aprobar y reservar |

Pruebas que más valen:

- Un token de agente no abre ninguna página, y una sesión web no abre la puerta MCP.
- Un agente sin permiso recibe la misma respuesta que si el dato no existiera.
- Ninguna tabla queda abierta.
- Quitar cualquier variable obligatoria cierra el acceso; no lo abre.
- Editar el encabezado de una nota no cambia su texto.
- Un build de producción no contiene los datos de muestra.

## Lecciones aprendidas

- **Separar notas y base de datos funciona.** Las notas siguen siendo tuyas y
  legibles sin el panel; lo que necesita permisos y transacciones va en Postgres.
- **Prueba la conexión de los agentes muy pronto.** Hazlo con una herramienta de
  juguete antes de diseñar las reales. Cada aplicación maneja OAuth a su manera.
- **Algunas aplicaciones guardan la lista de herramientas.** Si cambias una y el
  agente no la ve, actualiza el conector antes de buscar el error en tu servidor.
- **No anuncies funciones que no usas.** Ofrecer avisos de cambios por MCP puede
  dejar peticiones abiertas hasta que el hosting las corte.
- **Los calendarios son más raros de lo que parecen.** Hay repeticiones,
  excepciones y zonas horarias viejas. Si no puedes leer un evento con certeza, no
  ofrezcas horarios.
- **Dos copias de las notas se separan.** Antes de una sincronización que crea
  archivos, comprueba que la copia local y la remota estén iguales.
- **Las métricas de cada red no son comparables.** Muestra de dónde viene cada
  número y cuándo se midió.
- **Etapas pequeñas, una revisión por etapa.** Es más fácil revisar y revertir.

Antes de abrirlo a internet, revisa la [seguridad](seguridad.md).
