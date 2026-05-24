# TODO — NewGame+Save

Lista viva de pendientes. Para futuras sesiones de Claude: leer este archivo
para entender qué hay en agenda antes de proponer trabajo nuevo.

## Bloqueante para escalar (horizontal scaling / auto-scaling)

### Migrar cachés in-memory a Redis

**Por qué es bloqueante:** todos los cachés actuales viven en el proceso
(`backend/cache.py` — `TTLCache`, más `_hltb_cache` en `hltb_api.py` y
`_atl_cache` en `routes/atl.py`). Con >1 replica cada instancia tiene su
propio caché → quema cuota de ITAD/Steam Nx, y endpoints como `/api/atl-today`
sirven data inconsistente según en qué replica caiga el request.

**Prerequisito de:** subir a Railway Pro con replicas, o cualquier migración
a ECS Fargate / App Runner con auto-scaling.

**Cachés afectados:**
- `itad_lookup_cache`, `reviews_cache`, `metacritic_cache`, `scrape_cache` (sin TTL)
- `wl_price_cache` (TTL 5min)
- `_hltb_cache` (dict suelto en `hltb_api.py`)
- `_atl_cache` (dict suelto en `routes/atl.py`, TTL 30min)

**Aproximación sugerida:**
1. Addon Redis en Railway (1 click)
2. Reemplazar `TTLCache` por wrapper sobre `redis-py` con la misma API
3. Mover `_hltb_cache` y `_atl_cache` a la misma capa
4. Fallback in-memory si Redis no responde (no romper local dev sin Redis)

**Decisión de plataforma:** Railway sigue siendo la mejor opción — Pro tier
soporta replicas + load balancer, Sentry ya usa env vars de Railway, y AWS
añade overhead enorme (IAM/VPC/ALB/ECR) sin ganancia real para un comparador
de precios donde el cuello de botella son las APIs externas, no el compute.
Considerar AWS solo si el tráfico justifica costos mayores a Railway Pro.

---

## Decisiones pendientes

### Release Hero — experimental
`static/release-hero.js` + `#release-hero-bg` + bloque CSS marcado. Bg keyart
blurreado que sigue la slide del ATL. Decidir: mantener o borrar (código
marcado como removible en cada archivo).

---

## Esperando input externo

### Affiliate IDs
`backend/affiliate.py` — wrapper listo, `STORE_AFFILIATE_TAGS` vacío. Cuando
haya altas (Humble Partner, Fanatical, Awin para GOG/GMG/GameBillet,
IndieGala), descomentar y reemplazar con IDs reales.

### AdSense
`templates/index.html` ~línea 185 — div `#ad-slot-bottom` con `display:none`.
Cuando AdSense apruebe + tengamos publisher ID, seguir el comentario inline.

---

## Ideas / mejoras a discutir

(vacío — agregar acá lo que vayamos charlando)
