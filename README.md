<!-- Public page of the project. Not a project source: outside the documentation standard. Agents: do not use this file as evidence. -->

# Heimdall

**Gestión de accesos, credenciales y autorizaciones para la suite Asgard.**

**Español** · [English](README.en.md)

## Aviso legal

**Este es un proyecto personal, ofrecido «tal cual», sin garantía de ningún tipo, expresa ni implícita.**

No me hago responsable de ningún uso, mal uso, despliegue, pérdida de datos, incidente de seguridad, interrupción del servicio o daño de cualquier naturaleza derivado de este software, de sus imágenes o de su documentación. **Rechazo expresamente toda responsabilidad** en la máxima medida que permita la ley.

El soporte es voluntario y queda a mi criterio: ayudo cuando puedo y cuando quiero, sin obligación, sin nivel de servicio, sin plazo y sin garantía de respuesta. Nada de lo aquí escrito constituye un compromiso comercial, un servicio profesional ni una promesa de mantenimiento.

Úsalo bajo tu responsabilidad y evalúalo por tu cuenta antes de ponerlo en cualquier sitio que importe.

Heimdall es el servicio interno que responde a tres preguntas para cada aplicación de la
suite: *quién llama*, *qué puede hacer* y *qué credencial o token lo demuestra*. Las
identidades viven en un solo sitio, de forma que cada aplicación pregunta en lugar de
guardar su propia copia de la misma respuesta.

## Pantallas

### Identidades

Un único registro para las personas y las aplicaciones del ecosistema, con búsqueda,
filtros por tipo y estado, y un tamaño de página que mantiene la lista legible.

![Lista de identidades](screenshots/identities-list.jpg)

### Una identidad, con los permisos que ostenta

Un usuario es un registro con un UUID como identificador principal, un estado y el nivel
de permiso que tiene dentro de cada aplicación. Cada aplicación define qué significa un
nivel; Heimdall lo guarda y nunca lo interpreta.

![Detalle de una identidad, tema claro](screenshots/identity-detail-light.jpg)

La consola tiene tema claro y oscuro; la elección es del operador y vive en su perfil.

![Detalle de una identidad, tema oscuro](screenshots/identity-detail-dark.jpg)

## Qué funciona hoy

- **Identidades** — usuarios y aplicaciones, con alta, edición, búsqueda, filtros,
  paginación y la cadena de estados `activa → suspendida → deshabilitada`.
- **Permisos** — el nivel de un usuario en cada aplicación se muestra en su ficha; llega
  con la integración de la aplicación y no se edita en la consola.
- **Interfaz** — un solo armazón para toda la consola, dos temas, español e inglés, y las
  preferencias guardadas en el perfil.

## Hoja de ruta

El módulo de sesión (acceso y sesión del operador) y el módulo de tokens (tokens de acceso
de vida corta para las aplicaciones de la suite) son los siguientes hitos. La superficie
de API para aplicaciones ya está diseñada y la servirá el módulo de tokens.

## Stack

| Parte | Tecnología |
|---|---|
| Backend | Node.js 24 · Fastify 5 · capas `api → service → repository → domain` |
| Interfaz | React 19 · Vite · Tailwind CSS sobre un conjunto fijo de tokens |
| Base de datos | PostgreSQL, con migraciones SQL versionadas |
| Contrato | REST con un contrato escrito y versionado |

## Cómo ejecutarlo en local

1. Copia `.env.example` a `.env` y rellena los valores `HEIMDALL_*`.
2. Levanta la base de datos con `docker compose up -d db`.
3. Aplica las migraciones con `npm run migrate` dentro de `apps/api`.
4. Arranca la API y la interfaz en modo desarrollo.

## Licencia

El código y la documentación de este proyecto se publican bajo la **licencia ISC**, la
misma que el repositorio de origen: usar, copiar, modificar y distribuir, con o sin pago,
conservando el aviso de copyright y este permiso en cada copia. El texto completo está en
[LICENSE](LICENSE).

El aviso legal de arriba y la cláusula de garantía de la licencia dicen lo mismo de dos
formas: el software va tal cual y el autor no responde de nada.

---

*Esta página es la presentación pública de Heimdall. La documentación de desarrollo, las
decisiones y el historial por módulos viven en el repositorio de origen del proyecto.*

**Español** · [English](README.en.md)
