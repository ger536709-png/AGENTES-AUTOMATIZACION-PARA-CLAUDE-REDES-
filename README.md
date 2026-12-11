# Agentes de Claude para redes sociales

Un equipo de 9 agentes de Claude Code que planifica, crea, revisa, publica y mide contenido para
todas tus redes (Instagram, TikTok, YouTube, Facebook, LinkedIn, X, Threads, Pinterest y Google
Business).

## Puesta en marcha (5 minutos)
1. Abre este proyecto con Claude Code.
2. Ejecuta `/configurar-marca` → Claude te entrevista y rellena `marca/perfil-marca.md`.
3. Conecta en claude.ai (Configuración → Conectores) los que vayas a usar:
   - **Windsor.ai** → publicar, responder y leer métricas (conecta dentro de Windsor tus cuentas
     de Instagram, Facebook, TikTok, YouTube, LinkedIn, Google Business).
   - **Canva** → diseños, carruseles, miniaturas y video.
   - Opcionales: Google Calendar (recordatorios), Google Sheets / Notion (calendario y reportes).
4. Ejecuta `/plan-semanal` y listo.

## Comandos
| Comando | Qué hace |
|---|---|
| `/configurar-marca` | Entrevista para crear tu perfil de marca |
| `/plan-semanal [tema]` | Calendario + todas las piezas de la semana, revisadas |
| `/crear-post <idea>` | Una idea adaptada a todas tus redes |
| `/reciclar <video o pieza>` | Convierte una pieza madre en contenido para cada red |
| `/publicar [pieza]` | Publica o programa (te pide confirmación por pieza) |
| `/responder-comunidad` | Propone respuestas a comentarios, DMs y reseñas |
| `/reporte [periodo]` | Reporte de métricas con recomendaciones |

También puedes hablar normal: *"Usa el director-redes para preparar el lanzamiento de mi curso"*.

## El equipo
| Agente | Rol |
|---|---|
| `director-redes` | Orquestador: reparte y entrega |
| `estratega-contenido` | Calendario, pilares, tendencias, campañas |
| `redactor-copys` | Hooks, captions, hilos, títulos, hashtags |
| `disenador-visual` | Diseños en Canva con tu marca |
| `productor-video` | Guiones de Reels/TikTok/Shorts/YouTube |
| `revisor-marca` | Control de calidad antes de aprobar |
| `publicador` | Publica/programa vía Windsor.ai o deja paquete manual |
| `community-manager` | Comentarios, DMs, reseñas, crisis |
| `analista-metricas` | Reportes y aprendizajes |

## Estructura
```
.claude/agents/      agentes
.claude/commands/    comandos /
marca/               perfil de marca (y respuestas-tipo)
redes/               especificaciones por red
contenido/           ideas → borradores → aprobado → publicado (+ calendarios)
reportes/            reportes de métricas
```

## Seguridad
Ningún agente publica, responde, borra ni gasta dinero en tus cuentas sin tu confirmación explícita
de cada acción.
