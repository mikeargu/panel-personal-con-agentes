[← Inicio](../README.md)

# Arquitectura y datos

Cómo se reparte el trabajo entre las piezas y qué se guarda en cada lugar.

> Los nombres de variables, tablas, rutas y herramientas son ejemplos inventados.
> Los límites los eliges tú.

## Principios

- **Una sola fuente de verdad por dato.** El contenido vive en Markdown; lo
  contable, en Postgres. Nada se guarda en los dos lados.
- **Un solo lugar decide.** Permisos, historial y aprobaciones están en una capa
  de reglas. Las pantallas y las herramientas de los agentes solo la llaman.
- **Ante la duda, cerrado.** Si falta una variable, falla un servicio o no se
  entiende una respuesta, no se abre nada.
- **Un dato que falta no es un cero.** Se muestra «—», nunca un número inventado.
- **Los agentes piden; tú decides.** Un agente no puede borrar ni aprobar.
- **Se desarrolla con datos falsos.** Pruebas y demos nunca tocan los reales.

## Las piezas

```text
Tú (web) ─────► páginas y acciones ──► exige tu sesión ────────┐
                                                               ▼
Tus agentes ──► puerta MCP ──► exige token de agente ──► capa de reglas
                                                            │      │
                                                            ▼      ▼
                                                     Postgres    notas Markdown
                                                                 (disco o repo privado)

Visitantes ───► página de citas ──► límite de intentos ──► calendario
```

Reglas que no se rompen:

1. Solo la capa de reglas decide permisos, historial y aprobaciones.
2. Solo la capa de datos habla con Postgres.
3. Un token de agente nunca vale como sesión web, y una sesión web nunca vale
   como token de agente. Si se mezclaran, un agente podría aprobar sus propias
   solicitudes.
4. Un espacio nuevo es invisible para todos los agentes hasta que tú lo permitas.
5. Si un agente pide algo que no puede ver, la respuesta es «no existe». Decir
   «prohibido» confirmaría que existe.

## Stack

La guía no depende de un proveedor. Los ejemplos usan TypeScript y SQL.

| Pieza | Qué necesitas |
|---|---|
| Web | Un framework de React con render y acciones en el servidor |
| Datos | Postgres administrado, con conexión TLS verificada |
| Identidad | Un proveedor con inicio de sesión social y servidor OAuth 2.1 |
| Agentes | El SDK oficial de MCP |
| Validación | Una librería de esquemas para toda entrada |
| Notas | Un lector de YAML que conserve lo que no cambias |
| Pruebas | Un corredor de pruebas, Postgres embebido y un navegador automatizado |
| Publicación | Un hosting con variables secretas y tareas programadas |

Fija las versiones y consulta la documentación de la que instalaste, sobre todo
si un agente escribe el código: su memoria puede ser de otra versión.

## Estructura del proyecto

```text
src/
  screens/          páginas y acciones; no contienen reglas
  components/       piezas visuales
  rules/            permisos, historial, aprobaciones y validación
  storage/          consultas a Postgres; nadie más las hace
  notes/            lectura y escritura de Markdown
  assistants/       puerta MCP: verificación del token y herramientas
  identity/         quién puede entrar
  links/            conexiones con servicios externos
  samples/          datos de muestra; no llegan a producción
collector/          recolector que corre en tu computadora
database/           migraciones
sample-notes/       notas falsas para desarrollar y probar
```

Conviene escribir también un archivo de instrucciones para agentes de código con
las reglas de «Las piezas», los comandos y lo que nunca deben tocar.

## Variables de entorno

Guarda un `.env.example` **sin valores** y los reales solo en tu computadora o en
el gestor de secretos del hosting.

| Variable de ejemplo | Para qué | ¿Secreta? |
|---|---|---|
| `NOTES_DRIVER` | `disk` en local, `remote` en la nube | no |
| `NOTES_FOLDER` | Carpeta de notas en local | no |
| `NOTES_REMOTE` | Repositorio privado de notas | no, pero no la publiques |
| `NOTES_REMOTE_KEY` | Acceso a **ese** repositorio y a ningún otro | **sí** |
| `PG_CONNECTION` | Conexión a Postgres | **sí** |
| `IDP_ISSUER` | Dirección del proveedor de identidad | no |
| `IDP_CLIENT_KEY` | Llave pública del proveedor; nunca la de administración | no |
| `ADMIN_SUBJECT` | Identificador de la única cuenta que entra | no, pero no la publiques |
| `PUBLIC_ORIGIN` | Dirección de tu panel, como `https://panel.example.com` | no |
| `LOCAL_LOGIN` | `off` apaga el inicio de sesión, solo en desarrollo | no |
| `HOME_TIMEZONE` | Zona horaria con la que se decide qué es «hoy» | no |
| `CALENDAR_ACCESS` | Credenciales del calendario | **sí** |
| `BUSY_FEEDS` | Enlaces privados de calendarios que bloquean horarios | **sí** |
| `MEETINGS_OPEN` | `yes` abre la página de citas; apagada por defecto | no |
| `VISITOR_DIGEST_KEY` | Llave para contar visitantes sin guardar quiénes son | **sí** |
| `LINKS_SEAL_KEY` | Llave que cifra los accesos a redes | **sí** |

Valida las variables al arrancar y falla con un mensaje claro si falta alguna.

## Modelo de datos

Los registros editables comparten dos ideas:

- `revision`: sube con cada cambio. Quien edita manda la que vio; si ya no es la
  actual, recibe un conflicto en vez de pisar un cambio ajeno.
- `removed_at`: borrar es marcar, no destruir. Así se puede deshacer.

Los registros propios de cada espacio guardan sus campos en `payload`, en JSON.
Los valida la capa de reglas, así que un tipo nuevo no necesita migración.

```sql
create table spaces (
  id uuid primary key default gen_random_uuid(),
  handle text not null unique,
  label text not null,
  revision integer not null default 1,
  removed_at timestamptz
);

create table initiatives (
  id uuid primary key default gen_random_uuid(),
  space_ref uuid not null references spaces (id),
  label text not null,
  phase text not null default 'active' check (phase in ('active', 'paused', 'finished')),
  revision integer not null default 1,
  removed_at timestamptz
);

create table todos (
  id uuid primary key default gen_random_uuid(),
  space_ref uuid not null references spaces (id),
  initiative_ref uuid references initiatives (id),
  label text not null,
  due_on date,
  done_at timestamptz,
  revision integer not null default 1,
  removed_at timestamptz
);

create table space_entries (
  id uuid primary key default gen_random_uuid(),
  space_ref uuid not null references spaces (id),
  entry_type text not null,
  entry_day date,
  payload jsonb not null,
  revision integer not null default 1,
  removed_at timestamptz
);

create table assistants (
  id uuid primary key default gen_random_uuid(),
  label text not null,
  oauth_ref text not null unique,
  disabled_at timestamptz
);

create table assistant_grants (
  assistant_ref uuid not null references assistants (id),
  space_ref uuid not null references spaces (id),
  access text not null check (access in ('view', 'edit')),
  primary key (assistant_ref, space_ref)
);

create table change_log (
  id uuid primary key default gen_random_uuid(),
  made_by text not null check (made_by in ('owner', 'assistant')),
  made_by_ref text not null,
  verb text not null,
  subject_type text not null,
  subject_ref uuid not null,
  space_ref uuid not null references spaces (id),
  old_state jsonb,
  new_state jsonb,
  happened_at timestamptz not null default now(),
  reverted_at timestamptz
);

create table removal_requests (
  id uuid primary key default gen_random_uuid(),
  assistant_ref uuid not null references assistants (id),
  subject_type text not null,
  subject_ref uuid not null,
  seen_revision integer not null,
  outcome text not null default 'waiting'
    check (outcome in ('waiting', 'accepted', 'declined', 'outdated')),
  asked_at timestamptz not null default now()
);

create table visit_counters (
  digest text primary key,
  opened_at timestamptz not null,
  hits integer not null
);

create table linked_services (
  service text primary key,
  state text not null check (state in ('linked', 'expired', 'unlinked')),
  sealed_access text,
  running_since timestamptz,
  last_success_at timestamptz
);
```

### Cierra las tablas

Muchos Postgres administrados publican una API automática sobre tus tablas. Si no
la usas, ciérrala en **la misma migración** que crea cada tabla:

```sql
do $$
declare t text;
begin
  foreach t in array array[
    'spaces', 'initiatives', 'todos', 'space_entries', 'assistants',
    'assistant_grants', 'change_log', 'removal_requests', 'visit_counters',
    'linked_services'
  ] loop
    execute format('alter table %I enable row level security', t);
    -- Repite el revoke con cada rol público que cree tu proveedor.
    execute format('revoke all on table %I from public', t);
  end loop;
end $$;
```

RLS sin políticas niega todo a los roles comunes, pero **no** al dueño de las
tablas, que suele ser quien usa tu servidor. Por eso los permisos de los agentes
los comprueba la capa de reglas. Agrega una prueba que falle si una tabla nueva
queda abierta.

Sigue con las [etapas](etapas.md).
