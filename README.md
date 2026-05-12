# local-leads-mcp

## 1. Resumen del proyecto

`local-leads-mcp` es un sistema de prospección de negocios locales basado en Google Places API, FastMCP y un dashboard web.

El objetivo del proyecto es buscar negocios locales, detectar oportunidades comerciales y generar leads accionables para ofrecer servicios digitales como:

- Página web institucional.
- Landing page simple.
- Botón de WhatsApp.
- Formulario de contacto.
- Menú online.
- Sistema de reservas.
- Optimización de Google Business Profile.
- SEO local.
- Automatizaciones simples de contacto.

El sistema debe poder usarse desde:

- ChatGPT, mediante MCP remoto compatible con Apps/Connectors.
- OpenCode, mediante configuración MCP local o remota.
- Otros clientes MCP como Claude Desktop, Cursor, Codex CLI u otros agentes.
- Un dashboard web propio que funcione como mini CRM.

La idea central es que Google Places API sea la fuente de datos, MCP sea la interfaz para agentes, y el dashboard sea la interfaz humana de gestión comercial.

---

## 2. Nombre tentativo

Nombre técnico recomendado:

```txt
local-leads-mcp
```

Nombres alternativos:

```txt
business-prospecting-mcp
local-business-finder
lead-finder-mcp
maps-leads-dashboard
```

Nombre recomendado:

```txt
local-leads-mcp
```

Porque comunica claramente:

- Local businesses.
- Leads.
- MCP-compatible.
- Uso desde agentes y desde dashboard.

---

## 3. Problema que resuelve

Muchos negocios locales aparecen en Google Maps pero tienen una presencia digital incompleta.

Ejemplos comunes:

- No tienen página web visible.
- No tienen teléfono cargado.
- Tienen pocas reseñas.
- No tienen una descripción clara.
- No tienen menú online.
- No tienen formulario de contacto.
- No tienen WhatsApp visible.
- No tienen una landing page para convertir consultas.
- Tienen un perfil débil frente a competidores cercanos.

Este proyecto permite encontrar esos negocios, analizarlos automáticamente y convertirlos en oportunidades comerciales.

---

## 4. Objetivo funcional

El sistema debe permitir hacer consultas como:

```txt
Buscá odontólogos en Caballito sin página web y generame mensajes de contacto.
```

O:

```txt
Encontrá restaurantes en Palermo que no tengan website y priorizá los que tengan teléfono.
```

O:

```txt
Listame los leads nuevos de alta prioridad y copiame el mensaje para contactar a cada uno.
```

El resultado esperado es una lista de negocios con:

- Nombre.
- Rubro.
- Dirección.
- Link a Google Maps.
- Website si existe.
- Indicador de si tiene website.
- Teléfono.
- Rating.
- Cantidad de reseñas.
- Qué le falta.
- Qué se le puede ofrecer.
- Prioridad comercial.
- Mensaje generado por IA o por reglas.
- Estado comercial.
- Fecha de creación.
- Última actualización.

---

## 5. Principio de diseño

El producto no debe ser simplemente un MCP de Google Maps.

El valor del proyecto no está en buscar lugares. Eso ya lo hace Google.

El valor real está en:

```txt
Buscar negocios locales
↓
Detectar debilidades digitales
↓
Priorizar oportunidades
↓
Generar una propuesta comercial
↓
Guardar el lead
↓
Permitir seguimiento desde dashboard
↓
Permitir uso desde ChatGPT, OpenCode y otros agentes
```

Por eso, la tool principal no debería ser una tool genérica como:

```txt
search_places
```

Sino una tool de negocio como:

```txt
find_leads
```

---

## 6. Arquitectura general

Arquitectura de alto nivel:

```txt
                    ┌────────────────────────────┐
                    │        ChatGPT             │
                    │   MCP remote connector     │
                    └─────────────┬──────────────┘
                                  │
                                  │ MCP HTTP / HTTPS
                                  │
┌──────────────────────┐          │
│       OpenCode        │          │
│  MCP local/remote     │──────────┤
└──────────────────────┘          │
                                  │
                                  ▼
                    ┌────────────────────────────┐
                    │      FastMCP Server        │
                    │      local-leads-mcp       │
                    └─────────────┬──────────────┘
                                  │
                                  │ usa servicios internos
                                  ▼
                    ┌────────────────────────────┐
                    │     Lead Service Layer     │
                    │ search/analyze/generate    │
                    └─────────────┬──────────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
              ▼                   ▼                   ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│ Google Places API    │ │     Database         │ │  Message Generator   │
│ Text Search / Details│ │ SQLite/PostgreSQL    │ │ Rules / AI provider  │
└──────────────────────┘ └──────────────────────┘ └──────────────────────┘
                                  ▲
                                  │
                                  │ REST API
                                  │
                    ┌─────────────┴──────────────┐
                    │       Dashboard Web        │
                    │      Mini CRM de leads     │
                    └────────────────────────────┘
```

---

## 7. Componentes principales

El proyecto tiene cuatro componentes principales:

```txt
1. FastMCP Server
2. Backend HTTP / FastAPI
3. Google Places Provider
4. Dashboard Web
```

### 7.1 FastMCP Server

Responsable de exponer tools MCP para agentes.

Clientes esperados:

- ChatGPT.
- OpenCode.
- Claude Desktop.
- Cursor.
- Codex.
- Otros clientes MCP.

Tools principales:

```txt
find_leads
list_leads
get_lead
generate_outreach_message
update_lead_status
reanalyze_lead
export_leads
```

El MCP no debe contener toda la lógica directamente. Debe delegar en servicios internos.

---

### 7.2 Backend FastAPI

Responsable de exponer una API HTTP para el dashboard web.

Endpoints esperados:

```txt
GET    /api/leads
GET    /api/leads/{lead_id}
POST   /api/leads/search
POST   /api/leads/{lead_id}/reanalyze
POST   /api/leads/{lead_id}/generate-message
PATCH  /api/leads/{lead_id}/status
DELETE /api/leads/{lead_id}
GET    /api/leads/export.csv
```

El dashboard web debe consumir esta API.

---

### 7.3 Google Places Provider

Responsable de comunicarse con Google Places API.

Debe encargarse de:

- Construir requests.
- Usar API key.
- Usar FieldMask.
- Normalizar datos.
- Controlar errores.
- Manejar paginación.
- Evitar pedir campos innecesarios.
- Separar Text Search de Place Details.

Proveedor principal recomendado:

```txt
GooglePlacesDirectProvider
```

Proveedor opcional futuro:

```txt
GoogleMapsMcpProvider
```

---

### 7.4 Dashboard Web

Responsable de mostrar los leads como mini CRM.

Debe permitir:

- Buscar nuevos leads.
- Ver leads guardados.
- Filtrar por estado.
- Filtrar por rubro.
- Filtrar por prioridad.
- Filtrar negocios sin website.
- Copiar mensajes.
- Regenerar mensajes.
- Actualizar estado comercial.
- Abrir Google Maps.
- Abrir website.
- Exportar CSV.

---

## 8. Stack tecnológico

Stack inicial recomendado:

```txt
Python 3.11+
FastMCP
FastAPI
Uvicorn
HTTPX
Pydantic v2
Pydantic Settings
SQLModel
SQLite para MVP
PostgreSQL para producción
Jinja2 o React para dashboard
Google Places API New
```

Para frontend hay dos opciones.

Opción simple:

```txt
FastAPI + Jinja2 + HTMX
```

Opción más escalable:

```txt
FastAPI backend + React/Vite dashboard
```

Para MVP, se recomienda:

```txt
FastAPI + Jinja2 + HTMX
```

Porque permite avanzar más rápido sin montar una arquitectura frontend pesada.

---

## 9. Estructura de carpetas recomendada

```txt
local-leads-mcp/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── main.py
│   ├── database.py
│   ├── mcp_server.py
│   ├── web_api.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── lead.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── places.py
│   │   ├── leads.py
│   │   └── messages.py
│   ├── providers/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── google_places.py
│   │   └── google_maps_mcp.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── lead_search_service.py
│   │   ├── lead_analyzer.py
│   │   ├── message_generator.py
│   │   ├── lead_repository.py
│   │   └── export_service.py
│   ├── dashboard/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   ├── templates/
│   │   │   ├── base.html
│   │   │   ├── leads.html
│   │   │   └── lead_detail.html
│   │   └── static/
│   │       ├── app.css
│   │       └── app.js
│   └── utils/
│       ├── __init__.py
│       └── errors.py
├── scripts/
│   ├── init_db.py
│   └── seed_demo_data.py
├── tests/
│   ├── test_lead_analyzer.py
│   ├── test_message_generator.py
│   ├── test_normalization.py
│   └── test_repository.py
├── docs/
│   ├── architecture.md
│   ├── mcp-tools.md
│   ├── dashboard.md
│   ├── opencode.md
│   └── chatgpt.md
├── .env.example
├── pyproject.toml
├── README.md
└── mcp.json.example
```

---

## 10. Flujo principal del sistema

Flujo cuando un agente llama a `find_leads`:

```txt
Usuario:
"Buscá odontólogos en Caballito sin página web"

↓ MCP Client

FastMCP tool:
find_leads(query="odontólogos en Caballito", max_results=20, save=true)

↓ LeadSearchService

GooglePlacesDirectProvider.search_text()

↓ Google Places API

Devuelve lugares crudos

↓ Normalizer

Convierte respuesta de Google a NormalizedPlace

↓ LeadAnalyzer

Detecta:
- sin website
- sin teléfono
- pocas reseñas
- perfil débil
- oportunidad comercial

↓ MessageGenerator

Genera:
- recommended_offer
- outreach_message

↓ Repository

Guarda o actualiza lead

↓ MCP Response

Devuelve JSON estructurado al agente

↓ Dashboard

El lead aparece en la tabla web
```

---

## 11. Google Places API

### 11.1 Por qué usar Google Places API

Se recomienda usar Google Places API en vez de scraping porque:

- Devuelve datos estructurados.
- Reduce fragilidad.
- Permite usar `place_id`.
- Permite pedir campos específicos.
- Es más mantenible.
- Es más compatible con términos de servicio.
- Facilita la trazabilidad de datos.

---

### 11.2 APIs a usar

Para búsqueda inicial:

```txt
Places API Text Search New
POST https://places.googleapis.com/v1/places:searchText
```

Para enriquecer un lugar específico:

```txt
Places API Place Details New
GET https://places.googleapis.com/v1/places/{place_id}
```

---

### 11.3 Campos requeridos para MVP

FieldMask recomendado para búsqueda:

```txt
places.id,
places.displayName,
places.formattedAddress,
places.googleMapsUri,
places.websiteUri,
places.nationalPhoneNumber,
places.internationalPhoneNumber,
places.businessStatus,
places.types,
places.primaryType,
places.rating,
places.userRatingCount
```

En formato header:

```txt
X-Goog-FieldMask: places.id,places.displayName,places.formattedAddress,places.googleMapsUri,places.websiteUri,places.nationalPhoneNumber,places.internationalPhoneNumber,places.businessStatus,places.types,places.primaryType,places.rating,places.userRatingCount
```

---

### 11.4 Datos importantes

Campos clave para el negocio:

```txt
places.id
```

Identificador estable del lugar.

```txt
places.displayName
```

Nombre visible del negocio.

```txt
places.formattedAddress
```

Dirección.

```txt
places.googleMapsUri
```

Link a Google Maps.

```txt
places.websiteUri
```

Website cargado en Google Maps. Este campo es central para detectar oportunidades.

```txt
places.nationalPhoneNumber
places.internationalPhoneNumber
```

Teléfono visible.

```txt
places.rating
places.userRatingCount
```

Calidad y volumen de reseñas.

```txt
places.primaryType
places.types
```

Rubro o categoría.

```txt
places.businessStatus
```

Estado del negocio.

---

## 12. Modelo de datos

Modelo principal:

```txt
PlaceLead
```

Campos recomendados:

```txt
id
place_id
name
category
description
address
google_maps_url
website_url
has_website
phone
rating
review_count
business_status
missing_items
recommended_offer
priority
contact_channel
ai_message
status
source_query
source_provider
last_analyzed_at
created_at
updated_at
```

---

### 12.1 Definición conceptual de campos

```txt
id
```

ID interno de la base de datos.

```txt
place_id
```

ID de Google Places.

```txt
name
```

Nombre del negocio.

```txt
category
```

Rubro principal.

```txt
description
```

Descripción generada por el sistema.

```txt
address
```

Dirección formateada.

```txt
google_maps_url
```

URL al perfil de Google Maps.

```txt
website_url
```

Website visible en Google Maps.

```txt
has_website
```

Booleano derivado de `website_url`.

```txt
phone
```

Teléfono nacional o internacional.

```txt
rating
```

Puntaje promedio.

```txt
review_count
```

Cantidad de reseñas.

```txt
business_status
```

Estado del negocio según Google.

```txt
missing_items
```

Lista serializada o JSON con faltantes detectados.

```txt
recommended_offer
```

Oferta recomendada.

```txt
priority
```

Prioridad comercial: `low`, `medium`, `high`.

```txt
contact_channel
```

Canal recomendado para contactar.

```txt
ai_message
```

Mensaje generado.

```txt
status
```

Estado comercial del lead.

```txt
source_query
```

Consulta que generó el lead.

```txt
source_provider
```

Proveedor usado: `google_places_direct`, `google_maps_mcp`, etc.

```txt
last_analyzed_at
```

Última vez que se analizó el lead.

```txt
created_at
updated_at
```

Timestamps internos.

---

## 13. Estados comerciales del lead

Estados recomendados:

```txt
new
contacted
replied
interested
not_interested
proposal_sent
closed_won
closed_lost
archived
```

Significado:

```txt
new
```

Lead encontrado pero todavía no contactado.

```txt
contacted
```

Ya se le envió mensaje.

```txt
replied
```

Respondió.

```txt
interested
```

Mostró interés.

```txt
not_interested
```

No mostró interés.

```txt
proposal_sent
```

Se le envió propuesta.

```txt
closed_won
```

Cliente cerrado.

```txt
closed_lost
```

Oportunidad perdida.

```txt
archived
```

Lead archivado.

---

## 14. Clasificación de prioridad

Regla inicial:

```txt
high:
  - no tiene website
  - tiene teléfono
  - tiene rating aceptable
  - tiene suficientes reseñas para validar que el negocio está activo

medium:
  - no tiene website
  - no tiene teléfono
  - o tiene pocas reseñas
  - o faltan datos comerciales importantes

low:
  - ya tiene website
  - o no hay datos suficientes
  - o no parece una oportunidad clara
```

Reglas más concretas:

```txt
Si no tiene website y tiene teléfono:
  priority = high

Si no tiene website y no tiene teléfono:
  priority = medium

Si tiene website pero tiene pocas reseñas:
  priority = medium

Si tiene website y buen perfil:
  priority = low
```

---

## 15. Detección de faltantes

El analizador debe detectar:

```txt
missing_website
missing_phone
low_review_count
missing_description
weak_profile
missing_online_booking
missing_menu
missing_whatsapp
unknown_digital_presence
```

Ejemplo de `missing_items`:

```json
[
  "No tiene página web visible en Google Maps",
  "Tiene pocas reseñas",
  "No tiene una descripción comercial clara"
]
```

---

## 16. Recomendación de oferta

La oferta debe depender del rubro.

Ejemplos:

### Odontólogos, médicos, abogados, contadores

```txt
Sitio institucional con servicios, formulario de consulta, WhatsApp y SEO local.
```

### Restaurantes, cafeterías, bares

```txt
Landing page con menú online, ubicación, horarios, WhatsApp y reservas.
```

### Peluquerías, barberías, estética

```txt
Landing page con servicios, precios desde, galería, WhatsApp y turnos.
```

### Gimnasios, estudios, academias

```txt
Página simple con planes, horarios, ubicación, WhatsApp y formulario de inscripción.
```

### Comercios minoristas

```txt
Catálogo web simple con productos destacados, WhatsApp y ubicación.
```

### Servicios técnicos

```txt
Página de servicios con zonas de atención, WhatsApp, formulario y reseñas destacadas.
```

---

## 17. Generación de mensajes

### 17.1 Versión MVP sin IA externa

Para el primer MVP, el generador de mensajes puede funcionar con templates.

Ejemplo:

```txt
Hola, ¿cómo estás? Vi el perfil de {business_name} en Google Maps y noté que no aparece una página web vinculada.

Trabajo ayudando a negocios locales a mejorar su presencia online. Para un negocio como {business_name}, creo que podría servir una propuesta de {recommended_offer}.

La idea sería que cualquier persona que los encuentre en Google pueda ver rápidamente qué ofrecen, dónde están, cómo contactarlos y escribirles por WhatsApp.

Si te interesa, puedo armarte una propuesta simple y concreta.
```

---

### 17.2 Versión con IA

Después se puede integrar un proveedor de IA.

Opciones:

```txt
OpenAI
Gemini
Claude
modelo local
otro proveedor compatible
```

La interfaz debería ser genérica:

```txt
MessageGenerator
├── RuleBasedMessageGenerator
├── OpenAIMessageGenerator
├── GeminiMessageGenerator
└── LocalModelMessageGenerator
```

El sistema debe tener fallback.

Si falla la IA, se usa el generador por reglas.

---

## 18. Tools MCP

### 18.1 Tool: find_leads

Descripción:

```txt
Busca negocios locales, analiza oportunidades comerciales, genera mensajes y opcionalmente guarda los leads.
```

Firma propuesta:

```python
async def find_leads(
    query: str,
    location: str | None = None,
    max_results: int = 20,
    save: bool = True,
    only_without_website: bool = False,
    min_priority: str | None = None
) -> list[LeadResult]:
    ...
```

Ejemplo de uso:

```txt
find_leads(
  query="odontólogos",
  location="Caballito, Buenos Aires",
  max_results=20,
  save=true,
  only_without_website=true
)
```

Respuesta esperada:

```json
[
  {
    "lead_id": 1,
    "name": "Consultorio Dental Ejemplo",
    "category": "dentist",
    "address": "Av. Rivadavia 5000, Buenos Aires",
    "google_maps_url": "https://maps.google.com/...",
    "website_url": null,
    "has_website": false,
    "phone": "011...",
    "rating": 4.7,
    "review_count": 38,
    "missing_items": [
      "No tiene página web visible en Google Maps"
    ],
    "recommended_offer": "Sitio institucional con servicios, formulario de consulta, WhatsApp y SEO local",
    "priority": "high",
    "contact_channel": "phone",
    "ai_message": "Hola, ¿cómo estás?...",
    "status": "new"
  }
]
```

---

### 18.2 Tool: list_leads

Descripción:

```txt
Lista leads guardados con filtros comerciales.
```

Firma propuesta:

```python
def list_leads(
    status: str | None = None,
    only_without_website: bool = False,
    priority: str | None = None,
    category: str | None = None,
    limit: int = 50
) -> list[LeadSummary]:
    ...
```

---

### 18.3 Tool: get_lead

Descripción:

```txt
Obtiene el detalle completo de un lead.
```

Firma propuesta:

```python
def get_lead(lead_id: int) -> LeadDetail:
    ...
```

---

### 18.4 Tool: generate_outreach_message

Descripción:

```txt
Genera o regenera un mensaje comercial para un lead.
```

Firma propuesta:

```python
def generate_outreach_message(
    lead_id: int,
    tone: str = "professional",
    overwrite: bool = False
) -> OutreachMessage:
    ...
```

Tonos posibles:

```txt
professional
friendly
direct
short
whatsapp
email
```

---

### 18.5 Tool: update_lead_status

Descripción:

```txt
Actualiza el estado comercial de un lead.
```

Firma propuesta:

```python
def update_lead_status(
    lead_id: int,
    status: str
) -> LeadDetail:
    ...
```

---

### 18.6 Tool: reanalyze_lead

Descripción:

```txt
Vuelve a analizar un lead usando los datos actuales.
```

Firma propuesta:

```python
async def reanalyze_lead(
    lead_id: int,
    refresh_from_google: bool = True
) -> LeadDetail:
    ...
```

---

### 18.7 Tool: export_leads

Descripción:

```txt
Exporta leads a CSV.
```

Firma propuesta:

```python
def export_leads(
    status: str | None = None,
    only_without_website: bool = False,
    priority: str | None = None
) -> ExportResult:
    ...
```

---

## 19. Dashboard web

### 19.1 Objetivo del dashboard

El dashboard debe funcionar como mini CRM.

Debe permitir que una persona vea rápidamente:

```txt
A quién contactar
Por qué contactarlo
Qué ofrecerle
Qué mensaje enviar
En qué estado está
```

---

### 19.2 Vista principal

Tabla de leads con columnas:

```txt
Nombre
Rubro
Dirección
Website
Teléfono
Rating
Reseñas
Faltantes
Oferta recomendada
Prioridad
Estado
Mensaje
Acciones
```

---

### 19.3 Filtros del dashboard

Filtros mínimos:

```txt
Texto libre
Estado
Prioridad
Tiene website / No tiene website
Tiene teléfono / No tiene teléfono
Rubro
Cantidad mínima de reseñas
Rating mínimo
Fecha de creación
```

---

### 19.4 Acciones por lead

Acciones:

```txt
Ver detalle
Copiar mensaje
Regenerar mensaje
Marcar como contactado
Marcar como interesado
Archivar
Abrir Google Maps
Abrir website
Eliminar lead
```

---

### 19.5 Vista detalle

La vista detalle debe mostrar:

```txt
Nombre del negocio
Rubro
Dirección
Google Maps URL
Website
Teléfono
Rating
Cantidad de reseñas
Estado comercial
Faltantes detectados
Oferta recomendada
Mensaje generado
Historial de cambios
Fecha de creación
Última actualización
```

---

### 19.6 Búsqueda desde dashboard

El dashboard debe tener un formulario:

```txt
Rubro o búsqueda:
[ odontólogos ]

Zona:
[ Caballito, Buenos Aires ]

Cantidad:
[ 20 ]

Solo sin website:
[ x ]

Botón:
[ Buscar leads ]
```

Al enviar, el dashboard llama a:

```txt
POST /api/leads/search
```

Este endpoint ejecuta el mismo pipeline que la tool MCP `find_leads`.

---

## 20. API HTTP para dashboard

### 20.1 Buscar leads

```txt
POST /api/leads/search
```

Body:

```json
{
  "query": "odontólogos",
  "location": "Caballito, Buenos Aires",
  "max_results": 20,
  "save": true,
  "only_without_website": true
}
```

---

### 20.2 Listar leads

```txt
GET /api/leads
```

Query params:

```txt
status
priority
only_without_website
category
limit
offset
```

---

### 20.3 Obtener lead

```txt
GET /api/leads/{lead_id}
```

---

### 20.4 Actualizar estado

```txt
PATCH /api/leads/{lead_id}/status
```

Body:

```json
{
  "status": "contacted"
}
```

---

### 20.5 Regenerar mensaje

```txt
POST /api/leads/{lead_id}/generate-message
```

Body:

```json
{
  "tone": "whatsapp",
  "overwrite": true
}
```

---

### 20.6 Reanalizar lead

```txt
POST /api/leads/{lead_id}/reanalyze
```

Body:

```json
{
  "refresh_from_google": true
}
```

---

### 20.7 Exportar CSV

```txt
GET /api/leads/export.csv
```

---

## 21. Compatibilidad con ChatGPT

### 21.1 Modo recomendado para ChatGPT

Para ChatGPT, el MCP debe exponerse por HTTPS.

Flujo:

```txt
FastMCP Server
↓
HTTP / Streamable HTTP
↓
HTTPS público
↓
ChatGPT Connector / App
```

En local se puede usar:

```txt
ngrok
Cloudflare Tunnel
localtunnel
```

Ejemplo:

```bash
uv run python -m app.mcp_server --transport http --host 0.0.0.0 --port 9000
ngrok http 9000
```

Luego en ChatGPT se registra el endpoint MCP remoto.

Endpoint esperado:

```txt
https://your-domain.example.com/mcp
```

---

### 21.2 Tools visibles en ChatGPT

ChatGPT debería ver tools como:

```txt
find_leads
list_leads
get_lead
generate_outreach_message
update_lead_status
reanalyze_lead
```

El usuario no debería tener que llamar manualmente a Google Places.

---

### 21.3 Ejemplos de prompts en ChatGPT

```txt
Buscá 20 peluquerías en Palermo que no tengan página web y generame mensajes de contacto cortos para WhatsApp.
```

```txt
Listame los leads nuevos de alta prioridad y mostrame solo los que tengan teléfono.
```

```txt
Marcá el lead 14 como contactado.
```

```txt
Regenerá el mensaje del lead 8 con tono más directo.
```

---

## 22. Compatibilidad con OpenCode

### 22.1 Objetivo

El proyecto debe poder usarse desde OpenCode como servidor MCP.

OpenCode debería poder llamar a las tools del proyecto para:

- Buscar leads.
- Ver leads guardados.
- Generar mensajes.
- Actualizar estados.
- Analizar resultados.
- Ayudar a iterar sobre el código del proyecto.

---

### 22.2 Modos de integración

Debe soportar dos modos:

```txt
1. MCP local por comando
2. MCP remoto por HTTP
```

---

### 22.3 Modo local para OpenCode

Configuración conceptual en `mcp.json`:

```json
{
  "mcpServers": {
    "local-leads-mcp": {
      "command": "uv",
      "args": [
        "run",
        "python",
        "-m",
        "app.mcp_server",
        "--transport",
        "stdio"
      ],
      "env": {
        "GOOGLE_MAPS_API_KEY": "your_google_maps_api_key",
        "DATABASE_URL": "sqlite:///./local_leads.db"
      }
    }
  }
}
```

Este modo es útil para desarrollo local.

---

### 22.4 Modo remoto para OpenCode

Configuración conceptual:

```json
{
  "mcpServers": {
    "local-leads-mcp": {
      "url": "https://your-domain.example.com/mcp",
      "headers": {
        "Authorization": "Bearer your_internal_token"
      }
    }
  }
}
```

Este modo es útil si el servidor está desplegado.

---

### 22.5 Consideraciones para OpenCode

Para que OpenCode pueda trabajar bien con el proyecto, conviene incluir documentación en:

```txt
README.md
AGENTS.md
docs/opencode.md
```

El archivo `AGENTS.md` debería explicar:

```txt
- Objetivo del proyecto
- Arquitectura
- Cómo correr tests
- Cómo correr MCP local
- Cómo correr dashboard
- Cómo agregar tools nuevas
- Qué archivos no tocar sin necesidad
- Convenciones de código
```

---

## 23. Archivo AGENTS.md recomendado

Contenido sugerido:

```txt
# AGENTS.md

## Project

This repository implements `local-leads-mcp`, a Python FastMCP server and dashboard for local business lead generation.

The system uses Google Places API to find local businesses, analyzes their digital presence, stores leads, and generates outreach messages.

## Architecture

Core layers:

- MCP layer: `app/mcp_server.py`
- HTTP API layer: `app/web_api.py`
- Dashboard routes/templates: `app/dashboard/`
- Providers: `app/providers/`
- Business services: `app/services/`
- Database models: `app/models/`
- Pydantic schemas: `app/schemas/`

MCP tools and dashboard endpoints must reuse the same service layer. Do not duplicate business logic in the MCP server or web routes.

## Development commands

Install dependencies:

uv sync

Run MCP server locally:

uv run python -m app.mcp_server --transport stdio

Run MCP server over HTTP:

uv run python -m app.mcp_server --transport http --host 0.0.0.0 --port 9000

Run dashboard/API:

uv run uvicorn app.web_api:app --reload --port 8000

Run tests:

uv run pytest

## Design rules

- Do not scrape Google Maps.
- Use Google Places API.
- Use explicit FieldMask.
- Do not request wildcard fields in production.
- Keep provider logic separate from lead analysis.
- Keep message generation replaceable.
- Keep dashboard and MCP tools using the same services.
- Prefer small, typed functions.
- Add tests for analyzer, generator, and normalization.
```

---

## 24. Configuración

### 24.1 Variables de entorno

Archivo `.env.example`:

```env
APP_ENV=development
APP_NAME=local-leads-mcp

GOOGLE_MAPS_API_KEY=your_google_maps_api_key

DATABASE_URL=sqlite:///./local_leads.db

MCP_HOST=127.0.0.1
MCP_PORT=9000
MCP_TRANSPORT=http

WEB_HOST=127.0.0.1
WEB_PORT=8000

AI_PROVIDER=rules
OPENAI_API_KEY=
GEMINI_API_KEY=

INTERNAL_API_TOKEN=change_me
```

---

## 25. pyproject.toml sugerido

```toml
[project]
name = "local-leads-mcp"
version = "0.1.0"
description = "FastMCP server and dashboard for local business lead generation using Google Places API."
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "fastmcp>=2.0.0",
    "fastapi>=0.115.0",
    "uvicorn>=0.30.0",
    "httpx>=0.27.0",
    "pydantic>=2.8.0",
    "pydantic-settings>=2.4.0",
    "sqlmodel>=0.0.22",
    "python-dotenv>=1.0.1",
    "jinja2>=3.1.4",
    "python-multipart>=0.0.9"
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0.0",
    "pytest-asyncio>=0.23.0",
    "ruff>=0.5.0",
    "mypy>=1.10.0"
]

[project.scripts]
local-leads-mcp = "app.mcp_server:main"
local-leads-web = "app.web_api:main"

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
```

---

## 26. Diseño interno de servicios

### 26.1 PlacesProvider

Interfaz base:

```python
from abc import ABC, abstractmethod
from app.schemas.places import NormalizedPlace

class PlacesProvider(ABC):
    @abstractmethod
    async def search_places(
        self,
        query: str,
        location: str | None = None,
        max_results: int = 20
    ) -> list[NormalizedPlace]:
        raise NotImplementedError

    @abstractmethod
    async def get_place_details(
        self,
        place_id: str
    ) -> NormalizedPlace:
        raise NotImplementedError
```

---

### 26.2 GooglePlacesDirectProvider

Responsabilidades:

```txt
- Construir query para Text Search.
- Enviar request HTTP.
- Aplicar FieldMask.
- Parsear respuesta.
- Normalizar datos.
- Manejar errores de API.
```

---

### 26.3 LeadAnalyzer

Responsabilidades:

```txt
- Detectar faltantes.
- Clasificar prioridad.
- Recomendar oferta.
- Elegir canal de contacto.
```

---

### 26.4 MessageGenerator

Responsabilidades:

```txt
- Generar mensaje comercial.
- Permitir distintos tonos.
- Soportar fallback por reglas.
- Permitir integración futura con IA externa.
```

---

### 26.5 LeadRepository

Responsabilidades:

```txt
- Guardar leads.
- Actualizar leads.
- Buscar por filtros.
- Evitar duplicados por place_id.
- Actualizar status.
- Exportar datos.
```

---

### 26.6 LeadSearchService

Responsabilidades:

```txt
- Orquestar el pipeline completo.
- Usar PlacesProvider.
- Usar LeadAnalyzer.
- Usar MessageGenerator.
- Usar LeadRepository.
- Devolver un resultado listo para MCP/API.
```

---

## 27. Pipeline interno

Pseudocódigo:

```python
class LeadSearchService:
    def __init__(
        self,
        places_provider,
        analyzer,
        message_generator,
        repository
    ):
        self.places_provider = places_provider
        self.analyzer = analyzer
        self.message_generator = message_generator
        self.repository = repository

    async def find_leads(
        self,
        query: str,
        location: str | None,
        max_results: int,
        save: bool,
        only_without_website: bool
    ):
        places = await self.places_provider.search_places(
            query=query,
            location=location,
            max_results=max_results
        )

        results = []

        for place in places:
            if only_without_website and place.has_website:
                continue

            analysis = self.analyzer.analyze(place)
            message = self.message_generator.generate(place, analysis)

            lead_result = build_lead_result(place, analysis, message)

            if save:
                saved_lead = self.repository.upsert_from_result(lead_result)
                lead_result.lead_id = saved_lead.id

            results.append(lead_result)

        return results
```

---

## 28. Compatibilidad con un MCP de Google Maps externo

Aunque el provider principal debe ser Google Places API directa, se puede agregar un provider opcional que use un MCP externo de Google Maps.

Arquitectura:

```txt
PlacesProvider
├── GooglePlacesDirectProvider
└── GoogleMapsMcpProvider
```

La variable de entorno definiría cuál usar:

```env
PLACES_PROVIDER=google_places_direct
```

O:

```env
PLACES_PROVIDER=google_maps_mcp
GOOGLE_MAPS_MCP_URL=https://mapstools.googleapis.com/mcp
```

Regla importante:

```txt
Aunque se use un MCP externo de Google Maps, el usuario final debe seguir usando find_leads.
```

No se debe obligar al usuario a hacer:

```txt
maps_search_places
↓
analyze_place
↓
generate_message
```

Eso debe estar encapsulado.

---

## 29. Seguridad

### 29.1 API keys

La API key de Google no debe exponerse al frontend.

Correcto:

```txt
Dashboard → Backend → Google Places API
```

Incorrecto:

```txt
Dashboard → Google Places API directamente con API key pública
```

---

### 29.2 Tokens internos

Si el MCP queda expuesto por HTTPS, debe protegerse.

Opciones:

```txt
Bearer token
OAuth futuro
API key interna
Allowlist de origen
```

Para MVP:

```txt
Authorization: Bearer INTERNAL_API_TOKEN
```

---

### 29.3 Datos guardados

Guardar solamente lo necesario.

Evitar guardar datos sensibles innecesarios.

Datos aceptables:

```txt
Nombre del negocio
Dirección pública
Teléfono público
Website público
Google Maps URL
Rating
Cantidad de reseñas
Análisis comercial propio
Mensaje generado
Estado comercial
```

---

## 30. Consideraciones de costos

Google Places API puede cobrar según:

```txt
Tipo de request
Campos solicitados
Cantidad de resultados
Uso de Place Details
```

Por eso:

```txt
- Usar FieldMask explícito.
- No pedir campos innecesarios.
- No usar wildcard "*".
- Limitar max_results.
- Cachear place_id.
- Evitar reanalizar sin necesidad.
- Separar búsqueda inicial de enriquecimiento detallado.
```

---

## 31. Consideraciones legales y de políticas

Reglas del proyecto:

```txt
- No scrapear Google Maps.
- Usar APIs oficiales.
- Respetar políticas de almacenamiento de datos.
- Guardar place_id como identificador principal.
- Implementar refresh de datos si se guardan datos de Places durante mucho tiempo.
- No enviar spam.
- Permitir marcar leads como descartados o archivados.
```

---

## 32. Roadmap

### 32.1 MVP 1

Objetivo:

```txt
Buscar leads desde MCP y dashboard.
```

Incluye:

```txt
- FastMCP funcionando.
- GooglePlacesDirectProvider.
- SQLite.
- Tool find_leads.
- Tool list_leads.
- Dashboard con tabla simple.
- Generador de mensajes por reglas.
```

---

### 32.2 MVP 2

Objetivo:

```txt
Mini CRM usable.
```

Incluye:

```txt
- Estados comerciales.
- Filtros.
- Vista detalle.
- Copiar mensaje.
- Regenerar mensaje.
- Export CSV.
- Reanálisis de leads.
```

---

### 32.3 MVP 3

Objetivo:

```txt
Mejor generación de mensajes.
```

Incluye:

```txt
- Integración con OpenAI/Gemini.
- Tono configurable.
- Mensajes para WhatsApp.
- Mensajes para email.
- Mensajes más personalizados por rubro.
```

---

### 32.4 MVP 4

Objetivo:

```txt
Deploy real.
```

Incluye:

```txt
- PostgreSQL.
- Auth básica.
- Deploy en Railway/Render/Fly.io.
- HTTPS.
- ChatGPT connector.
- OpenCode remote MCP.
```

---

### 32.5 MVP 5

Objetivo:

```txt
Producto más completo.
```

Incluye:

```txt
- Multiusuario.
- Campañas.
- Historial de contacto.
- Integración con email.
- Integración con WhatsApp.
- Scoring más avanzado.
- Comparación con competidores cercanos.
```

---

## 33. Comandos de desarrollo

### 33.1 Crear entorno

```bash
uv init local-leads-mcp
cd local-leads-mcp
uv add fastmcp fastapi uvicorn httpx pydantic pydantic-settings sqlmodel python-dotenv jinja2 python-multipart
uv add --dev pytest pytest-asyncio ruff mypy
```

---

### 33.2 Inicializar base

```bash
uv run python -m scripts.init_db
```

---

### 33.3 Correr MCP por stdio

```bash
uv run python -m app.mcp_server --transport stdio
```

---

### 33.4 Correr MCP por HTTP

```bash
uv run python -m app.mcp_server --transport http --host 0.0.0.0 --port 9000
```

---

### 33.5 Correr dashboard

```bash
uv run uvicorn app.web_api:app --reload --port 8000
```

---

### 33.6 Correr tests

```bash
uv run pytest
```

---

### 33.7 Lint

```bash
uv run ruff check .
```

---

## 34. Ejemplo de uso desde MCP

Prompt:

```txt
Buscá 15 restaurantes en Palermo sin página web y generame mensajes para WhatsApp.
```

Tool esperada:

```txt
find_leads(
  query="restaurantes",
  location="Palermo, Buenos Aires",
  max_results=15,
  save=true,
  only_without_website=true
)
```

Resultado conceptual:

```json
[
  {
    "lead_id": 1,
    "name": "Restaurante Ejemplo",
    "category": "restaurant",
    "address": "Palermo, Buenos Aires",
    "google_maps_url": "https://maps.google.com/...",
    "website_url": null,
    "has_website": false,
    "phone": "011...",
    "rating": 4.4,
    "review_count": 128,
    "missing_items": [
      "No tiene página web visible en Google Maps"
    ],
    "recommended_offer": "Landing page con menú online, ubicación, horarios, WhatsApp y reservas",
    "priority": "high",
    "contact_channel": "phone",
    "ai_message": "Hola, ¿cómo estás? Vi el perfil de Restaurante Ejemplo en Google Maps..."
  }
]
```

---

## 35. Criterios de aceptación

### 35.1 Búsqueda

```txt
Dado un rubro y una zona,
cuando se ejecuta find_leads,
entonces el sistema consulta Google Places API y devuelve negocios normalizados.
```

---

### 35.2 Detección de website

```txt
Dado un negocio sin websiteUri,
cuando se analiza,
entonces has_website debe ser false y missing_items debe incluir que no tiene página web visible.
```

---

### 35.3 Priorización

```txt
Dado un negocio sin website y con teléfono,
cuando se analiza,
entonces priority debe ser high.
```

---

### 35.4 Guardado

```txt
Dado un lead nuevo,
cuando save=true,
entonces se guarda en la base de datos.
```

---

### 35.5 Duplicados

```txt
Dado un lead con el mismo place_id,
cuando se vuelve a encontrar,
entonces se actualiza el registro existente y no se crea duplicado.
```

---

### 35.6 Dashboard

```txt
Dado que existen leads guardados,
cuando se abre el dashboard,
entonces se muestra una tabla con nombre, rubro, website, teléfono, faltantes, oferta, prioridad, estado y mensaje.
```

---

### 35.7 OpenCode

```txt
Dado que OpenCode tiene configurado el MCP,
cuando el usuario pide buscar leads,
entonces OpenCode puede llamar a find_leads.
```

---

### 35.8 ChatGPT

```txt
Dado que el MCP está expuesto por HTTPS,
cuando ChatGPT lo usa como conector,
entonces ChatGPT puede llamar a las tools principales.
```

---

## 36. Errores esperados y manejo

### 36.1 API key inválida

Respuesta esperada:

```txt
Google Places API authentication failed. Check GOOGLE_MAPS_API_KEY.
```

---

### 36.2 Cuota excedida

Respuesta esperada:

```txt
Google Places API quota exceeded. Try again later or reduce max_results.
```

---

### 36.3 Sin resultados

Respuesta esperada:

```txt
No places found for the given query and location.
```

---

### 36.4 Error de base de datos

Respuesta esperada:

```txt
Could not save lead. Database error.
```

---

### 36.5 Error de IA

Respuesta esperada:

```txt
AI provider failed. Falling back to rule-based message generator.
```

---

## 37. Testing

Tests mínimos:

```txt
test_normalize_google_place
test_analyze_place_without_website
test_analyze_place_with_phone_high_priority
test_analyze_place_with_website_low_priority
test_generate_message_without_website
test_upsert_lead_does_not_duplicate_place_id
test_list_leads_filters_without_website
test_update_lead_status
```

---

## 38. Convenciones de código

```txt
- Usar type hints.
- Usar Pydantic para schemas.
- Usar SQLModel para modelos persistentes.
- No mezclar lógica de Google API con lógica de negocio.
- No mezclar lógica del dashboard con lógica MCP.
- No duplicar reglas entre web y MCP.
- Mantener services testeables.
- Usar errores propios para casos de dominio.
```

---

## 39. Primera implementación recomendada

Orden de implementación:

```txt
1. Crear pyproject.toml.
2. Crear config.py.
3. Crear modelos SQLModel.
4. Crear database.py.
5. Crear schemas de Places y Leads.
6. Crear GooglePlacesDirectProvider.
7. Crear normalizador.
8. Crear LeadAnalyzer.
9. Crear MessageGenerator por reglas.
10. Crear LeadRepository.
11. Crear LeadSearchService.
12. Crear mcp_server.py.
13. Crear web_api.py.
14. Crear dashboard HTML simple.
15. Agregar tests.
16. Configurar OpenCode.
17. Exponer por HTTP para ChatGPT.
```

---

## 40. Definición final del producto

`local-leads-mcp` debe ser un sistema que permita a un agente o a una persona encontrar oportunidades comerciales locales a partir de datos públicos de Google Places.

La unidad central del sistema no es el lugar, sino el lead.

Un lugar se convierte en lead cuando el sistema puede responder:

```txt
Qué negocio es
Dónde está
Cómo contactarlo
Qué le falta
Qué puedo ofrecerle
Qué mensaje debería enviarle
Qué prioridad comercial tiene
En qué estado está
```

La arquitectura debe garantizar que:

```txt
- ChatGPT pueda usarlo como MCP remoto.
- OpenCode pueda usarlo como MCP local o remoto.
- El dashboard pueda usarse como CRM.
- Google Places API sea reemplazable mediante providers.
- La generación de mensajes sea reemplazable.
- La lógica de análisis esté centralizada.
- No haya duplicación entre MCP y web.
```

Frase guía del proyecto:

```txt
Google Places API es la fuente de datos.
FastMCP es la interfaz para agentes.
El dashboard es el CRM.
La lógica de leads es el producto.
```