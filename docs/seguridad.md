[← Inicio](../README.md)

# Seguridad

Qué revisar antes de usar el panel en internet y antes de publicar tu versión.

> Los nombres de variables, tablas, rutas y herramientas son ejemplos inventados.
> Los límites los eliges tú.

## Antes de usarlo en internet

**Acceso**

- [ ] Solo entra una cuenta, y lo comprobaste con otra.
- [ ] Cada lectura y cada acción comprueban la sesión por su cuenta.
- [ ] Los agentes tienen el permiso mínimo y los revisas cada cierto tiempo.

**Secretos**

- [ ] Ninguno está en el código, el historial de git, los registros ni el navegador.
- [ ] Cada uno sirve para una sola cosa y sabes cómo cambiarlo.
- [ ] Desarrollo y producción usan secretos distintos.

**Entradas**

- [ ] Todo lo que llega se valida con un esquema y tiene un tamaño máximo.
- [ ] Las consultas usan parámetros.
- [ ] El Markdown se muestra sin HTML incrustado.
- [ ] Los enlaces guardados solo aceptan HTTPS.

**Operación**

- [ ] El análisis de dependencias y de secretos corre en cada cambio.
- [ ] Los errores públicos no dan detalles internos.
- [ ] Hay alertas para fallos del respaldo y de las tareas diarias.
- [ ] Las vistas previas del hosting no usan datos de producción.

La seguridad no debe depender de que nadie conozca tu arquitectura. Si algo que no
es una clave solo es seguro mientras sea secreto, corrígelo.

## Antes de publicar tu versión

- [ ] Empieza un repositorio **nuevo**. No hagas público el privado ni copies su
      carpeta `.git`: el historial conserva lo que ya borraste.
- [ ] Usa un correo privado en los commits.
- [ ] Cambia nombres, rutas, límites, horarios y dominios por ejemplos.
- [ ] No subas `.env`, notas, respaldos, exportaciones, registros ni capturas con
      datos reales.
- [ ] Quita los metadatos de las imágenes.
- [ ] Busca tu nombre, tus usuarios, tus dominios y tus identificadores.
- [ ] Corre un detector de secretos sobre los archivos y sobre el historial.
- [ ] Si una clave llegó a publicarse, cámbiala. Borrarla no basta.
- [ ] Pide a otra persona que lo lea buscando datos tuyos.
