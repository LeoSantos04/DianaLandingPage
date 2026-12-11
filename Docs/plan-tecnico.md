# Plan técnico · Landing de seguros

Complemento técnico de `Landing de seguros - Plan de la semana.pdf` (lunes 14 a viernes 18 de diciembre de 2026). Recoge las decisiones tomadas en la sesión de grilling y el borrador de tickets para GitHub.

## Decisiones

### Arquitectura
- **Hexagonal solo en el módulo de cotización** (`src/modules/quote-request/`). Las secciones de la landing son componentes de presentación fuera del hexágono.
  - Dominio: `QuoteRequest` y sus reglas.
  - Aplicación: caso de uso `SubmitQuoteRequest` y puertos `QuoteRequestRepository`, `Notifier` y `HumanVerifier`.
  - Infraestructura: `DrizzleQuoteRequestRepository`, `ResendNotifier`, `TurnstileVerifier` y fakes.
  - Adaptador de entrada: Server Action `submitQuote`.
  - `composition.ts` elige los adaptadores según el entorno.
- El contenido de la clienta vive en `src/content/`, en objetos TS tipados **organizados por idioma**. El helper `placeholder("…")` marca el texto provisional y el script `content:pending` lista lo que falta sin hacer fallar CI.
- Si falla el correo, la solicitud igual se guarda y el cliente ve éxito; el error queda en los logs de Vercel.

### Estructura
```
src/app/                      rutas (home, privacidad, términos) + actions/submit-quote.ts
src/components/ui/            shadcn
src/components/sections/      secciones de la landing
src/content/                  contenido tipado por idioma
src/modules/quote-request/    domain/ application/ infrastructure/ composition.ts
db/                           schema Drizzle + migraciones
tests/e2e/                    Playwright
infra/                        Pulumi (TypeScript)
.github/workflows/ci.yml
docker-compose.yml
```

### Stack y herramientas
- Next.js + TypeScript + Tailwind + shadcn/ui. **npm**, **Node 22** fijado en `.nvmrc`, en `engines` y en CI.
- **Biome** para formato y lint.
- **Drizzle ORM** con el driver `postgres` (postgres.js), que funciona igual contra Neon y contra Postgres local.
- **Neon** aloja Postgres en la nube, **Pulumi** lo crea y configura, y **Drizzle** aplica el esquema.
- Resend para correos, Turnstile como antispam y GA4 + Search Console para analítica.
- Sentry queda para la fase 2; esta semana se usan los logs de Vercel.
- Código, tablas y variables en **inglés neutro**. Tickets, PRs y commits en **español**.

### Entornos y flujo de trabajo
| Rama | Despliegue | Base de datos |
|---|---|---|
| `main` | Vercel producción (dominio de la clienta) | Neon branch `production` |
| `development` | Vercel staging (`staging.<dominio>`) | Neon branch `staging` |
| `feat/<n>-<slug>` (salen de `development`) | sin despliegue: se prueba en local | Docker local |

- Cada ticket se trabaja en su rama, se prueba en local y entra a `development` por PR. Cuando hay varias funcionalidades probadas, sale un release PR `development → main`. Los hotfix salen de `main` (`hotfix/*`) y vuelven a `development`.
- `main` y `development` están protegidas: solo se entra por PR y con el check `verify` en verde. El repo pasa a ser **público** para poder usar la protección de ramas en el plan Free.
- **CD con Vercel**: despliega solo `main` y `development`, con los previews desactivados en `vercel.json`. El build corre `npm run db:migrate && next build`, y Vercel inyecta la `DATABASE_URL` de cada entorno.
- **Pulumi esta semana**, ejecutado a mano desde local (`pulumi up`), con stacks `staging` y `prod` y el estado en Pulumi Cloud. Gestiona Neon (branches con `protect: true`), el proyecto de Vercel y sus variables de entorno, el dominio, el DNS de Cloudflare y Turnstile. El workflow de Pulumi queda para la fase 2.

### Docker local
- `docker-compose.yml` con `postgres:17` en el **puerto 5433** del host, porque en Windows un Postgres instalado en la máquina toma el 5432 (lección de apolo).
- Un script de init crea `landing_dev` y `landing_test`.
- Scripts `db:up`, `db:down` y `db:reset`. Docker Desktop tiene que estar abierto.

### CI (calcado de `anagram-us-tech/apolo`)
`.github/workflows/ci.yml`:
- Corre en cada push a `main` y `development`, y en cada `pull_request`. Usa `concurrency` con cancelación.
- Un único job `verify` con Postgres 17 como service en el puerto 5433. Las actions van **fijadas a SHA**.
- Pasos: `npm ci` → Biome → typecheck → migraciones a `landing_test` → Vitest (unit + integración) → build → Playwright e2e con axe.
- En CI se usan `NOTIFIER=fake` y las test keys de Turnstile.

### Tests
- **Unit (Vitest)**: dominio y caso de uso con fakes de los puertos.
- **Integración (Vitest)**: `DrizzleQuoteRequestRepository` contra `landing_test`.
- **E2E (Playwright)**: home y secciones, menú, formulario (caso feliz y errores), páginas legales, y **@axe-core/playwright (WCAG 2.1 AA)** en cada página.
- Resend real: una prueba manual en staging.

### Modelo `quote_requests`
`id` uuid · `full_name` · `email` · `phone` · `insurance_type` (texto validado en el dominio contra la lista de la clienta) · `message` (opcional) · `privacy_consent_at` (obligatorio) · `contact_consent_at` (opcional, TCPA) · `consent_text_version` · `status` (`new` / `contacted` / `closed`) · `created_at`.
No se guardan IP ni user agent.

### Marco legal (sede en Newark, NJ; licencia solo en NJ)
- Nunca se piden SSN, fecha de nacimiento ni datos médicos. El campo de mensaje muestra un aviso para que no se incluyan, y la regla queda fijada en un test.
- El formulario lleva dos checkboxes:
  - Privacidad, obligatorio.
  - Contacto por llamada, SMS o WhatsApp (TCPA), opcional. Se guarda la versión del texto aceptado.
- El pie de página lleva el aviso del productor (N.J.A.C. 11:17A): nombre legal, licencia NJ y aseguradoras. También el enlace «Tus opciones de privacidad».
- Páginas de **Política de privacidad** (NJDPA, GLBA, TCPA, GPC, encargados de datos: Vercel, Neon, Resend y Google) y **Términos de uso**.
- GA4 con Google Signals y la personalización de anuncios desactivados, sin Google Ads, y **sin cargarse si el navegador envía GPC**. No hay banner de cookies.
- Accesibilidad WCAG 2.1 AA verificada en CI.
- El abogado o compliance de la agencia revisa la política, los términos y los textos de consentimiento antes de producción.

### Idioma
El 18 de diciembre el sitio sale **solo en inglés**, con todos los textos de cara al usuario en inglés, incluidas las páginas legales y los correos. El español llega en la fase 2 (rutas `/en` y `/es` más selector de idioma). Como `src/content/` ya está organizado por idioma, agregar el español no implica reescribir componentes.

## Etiquetas
- **Día:** `start`, `lunes`, `martes`, `miercoles`, `jueves`, `viernes`
- **Área:** `front`, `db` (todo lo que va del formulario a la base: dominio, caso de uso, adaptadores y Server Action), `infra`, `ops` (tareas que no son código)
- **Tipo:** `test`

Milestone: **Lanzamiento 18 dic**. Cada ticket indica en su cuerpo **Bloqueado por** y **Bloquea**.

## Borrador de tickets

Los IDs son provisionales. Al publicar se convierten en `#N` y las dependencias se reescriben con esos números.

### start: lo que necesitamos de la clienta
| ID | Ticket | Área | Bloquea |
|---|---|---|---|
| S01 | Aprobación del plan y del presupuesto (~$21/mes) | ops | L02 |
| S02 | Tarjeta de la empresa para dominio y Vercel | ops | L01, L02 |
| S03 | Nombre de dominio deseado y dos alternativas | ops | L02 |
| S04 | Definir si tendrá correo con dominio propio (Google Workspace) | ops | J05 |
| S05 | Correo que recibirá las solicitudes de cotización | ops | J05 |
| S06 | Logo en alta calidad y colores de la empresa | ops | M01 |
| S07 | Fotos, biografía corta y LinkedIn de cada persona del equipo | ops | W03 |
| S08 | Textos de «Quiénes somos» y de servicios (en inglés) | ops | M07 |
| S09 | Tipos de póliza que vende la agencia | ops | W02, J01 |
| S11 | Teléfono, WhatsApp, dirección y correo de contacto | ops | M04, W04, J09 |
| S12 | Nombre legal de la agencia y número de licencia de NJ | ops | W05 |
| S13 | Aseguradoras que representa | ops | W05 |
| S14 | Datos para la política de privacidad (plazo de retención y contacto para solicitudes de privacidad) | ops | W06 |
| S15 | Revisión de política, términos y textos de consentimiento por abogado o compliance | ops | V06 |
| S16 | Agendar 1 h con la clienta el viernes a media mañana para la revisión | ops | V04 |

### lunes: base lista
| ID | Ticket | Área | Bloqueado por |
|---|---|---|---|
| L01 | Crear cuentas: Vercel Pro, Neon, Resend, Cloudflare, Pulumi Cloud y Google (GA/Search Console) | ops | S02 |
| L02 | Comprar el dominio en Cloudflare Registrar | ops | S01, S02, S03 |
| L03 | Hacer público el repo y crear la rama `development` | ops | — |
| L04 | Proyecto base Next.js + TS + Tailwind + shadcn/ui con npm y Node 22 | front | L03 |
| L05 | Configurar Biome y el script de typecheck | infra | L04 |
| L06 | Docker Compose con Postgres 17 (5433), `landing_dev`, `landing_test` y scripts `db:*` | db | L04 |
| L07 | Configurar Drizzle: cliente postgres.js, `db:migrate` y primera migración | db | L06 |
| L08 | Configurar Vitest (unit + integración con globalSetup que migra `landing_test`) | test, db | L07 |
| L09 | Configurar Playwright + axe con un smoke e2e de la home | test, front | L04 |
| L10 | Workflow `ci.yml` calcado de apolo | infra | L05, L08, L09 |
| L11 | Protección de `main` y `development` con check `verify` obligatorio | infra | L03, L10 |
| L12 | Pulumi: proyecto TS en `infra/`, stacks staging/prod, Neon con branches protegidas | infra, db | L01 |
| L13 | Pulumi: proyecto Vercel, variables por entorno, deploy solo de `main`/`development`, build con migraciones | infra | L04, L12 |
| L14 | Pulumi: DNS en Cloudflare y dominios en Vercel (apex, www, staging) | infra | L02, L13 |
| L15 | Pulumi: widget Turnstile con claves por entorno | infra | L01 |
| L16 | Página «Próximamente» en el dominio con HTTPS | front | L14 |

### martes: diseño y primeras secciones
| ID | Ticket | Área | Bloqueado por |
|---|---|---|---|
| M01 | Paleta, tipografía y tokens de diseño a partir del logo | front | S06, L04 |
| M02 | Capa de contenido tipada por idioma (`en` en el lanzamiento) + `placeholder()` + script `content:pending` | front | L04 |
| M03 | Layout base y estructura de la home (orden de secciones y anclas) | front | M01 |
| M04 | Encabezado con menú, teléfono y menú móvil | front | M02, M03, S11* |
| M05 | Portada con botones de acción | front | M03 |
| M06 | Tres pilares de valor | front | M03 |
| M07 | Sección «Quiénes somos» | front | M03, S08* |
| M08 | Ajustes para celular y tableta de las secciones del día | front | M04–M07 |
| M09 | E2E: navegación del menú, presencia de secciones y axe | test, front | M08 |

\* Si el dato no llega, el ticket avanza con `placeholder()` y no se bloquea.

### miercoles: landing completa
| ID | Ticket | Área | Bloqueado por |
|---|---|---|---|
| W01 | Tarjetas por etapa de vida (llevan al formulario) | front | M03 |
| W02 | Tipos de póliza que vende la agencia | front | M03, S09* |
| W03 | Equipo con fotos y LinkedIn | front | M03, S07* |
| W04 | Llamado a la acción y contacto con mapa | front | M03, S11* |
| W05 | Pie de página: aviso del productor, enlaces legales y «Tus opciones de privacidad» | front | M03, S12, S13 |
| W06 | Página de Política de privacidad (borrador NJDPA/GLBA/TCPA/GPC) | front | M02, S14* |
| W07 | Página de Términos de uso | front | M02 |
| W08 | E2E: páginas legales, enlaces del pie y axe | test, front | W05–W07 |

### jueves: formulario y avisos
| ID | Ticket | Área | Bloqueado por |
|---|---|---|---|
| J01 | Dominio `QuoteRequest`: validación, consentimientos y prohibición de datos sensibles + tests unitarios | db, test | L08, S09* |
| J02 | Caso de uso `SubmitQuoteRequest`, puertos y fakes + tests unitarios (incluye «si el Notifier falla, devuelve éxito») | db, test | J01 |
| J03 | Tabla `quote_requests` + `DrizzleQuoteRequestRepository` + test de integración | db | L07, J02 |
| J04 | `TurnstileVerifier` + widget (test keys en dev y CI) | front | J02, L15 |
| J05 | Verificar el dominio en Resend (SPF/DKIM vía Pulumi) | infra | L14, S04 |
| J06 | `ResendNotifier`: aviso a la clienta y confirmación al cliente | db | J02, J05, S05 |
| J07 | `composition.ts` + Server Action `submitQuote` | db | J03, J04, J06 |
| J08 | UI del formulario: validación, dos checkboxes, aviso de datos sensibles, estados de éxito y error | front | J07 |
| J09 | E2E del formulario: caso feliz (fila en BD + correo en el fake), errores, consentimiento obligatorio y axe | test | J08 |
| J10 | Botón de WhatsApp | front | M03, S11* |
| J11 | GA4 sin Signals ni anuncios, que no se carga con GPC | front | L01, W05 |
| J12 | Verificar el dominio en Search Console | ops | L14 |
| J13 | Prueba completa del formulario en staging con Resend real | test, ops | J09 |

### viernes: revisión y salida
| ID | Ticket | Área | Bloqueado por |
|---|---|---|---|
| V01 | Pruebas manuales en celular y computadora (checklist de navegadores) | test | J13 |
| V02 | SEO: metadatos, Open Graph, `sitemap.xml` y `robots.txt` | front | W08 |
| V03 | Rendimiento: Lighthouse ≥ 90 e imágenes optimizadas | front | W08 |
| V04 | Revisión del sitio con la clienta en staging | ops | S16, V01 |
| V05 | Correcciones de la revisión | front | V04 |
| V06 | Release PR `development → main` con la lista de `content:pending` | ops | V05, S15 |
| V07 | Verificación en producción: HTTPS, formulario real, GA contando visitas y sitemap en Search Console | test, ops | V06, J12 |
