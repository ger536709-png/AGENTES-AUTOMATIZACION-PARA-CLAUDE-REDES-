# Agencia de redes sociales con agentes de Claude

Este proyecto es una "agencia" de agentes que planifica, crea, revisa, publica y mide contenido
para todas las redes del usuario. Todo se escribe en **español** salvo que la marca diga otra cosa.

## Antes de cualquier tarea
1. Lee `marca/perfil-marca.md` (voz, público, pilares, redes activas). Si sigue con `[COMPLETAR]`,
   ejecuta primero `/configurar-marca` o pregunta al usuario lo mínimo necesario.
2. Consulta `redes/especificaciones.md` para formatos, medidas y límites de cada red.

## El equipo (`.claude/agents/`)
| Agente | Función |
|---|---|
| `director-redes` | Orquestador: recibe el pedido, reparte trabajo y entrega el resultado final |
| `estratega-contenido` | Calendario editorial, pilares, tendencias, ideas |
| `redactor-copys` | Textos, hooks, captions, hashtags y CTA adaptados a cada red |
| `disenador-visual` | Posts, carruseles, historias y miniaturas en Canva |
| `productor-video` | Guiones y producción de reels, TikTok, Shorts y YouTube |
| `revisor-marca` | Control de calidad: marca, ortografía, specs técnicas, riesgos legales |
| `publicador` | Programa y publica (Windsor.ai) o deja el paquete listo para subir |
| `community-manager` | Respuestas a comentarios, DMs y reseñas |
| `analista-metricas` | Reportes de rendimiento y recomendaciones |

## Flujo de una pieza
`ideas/` → `borradores/` → (revisor-marca) → `aprobado/` → (publicador, con OK del usuario) → `publicado/`

Cada pieza es un archivo Markdown `contenido/<estado>/AAAA-MM-DD_<red>_<slug>.md` con el formato
de `contenido/PLANTILLA-PIEZA.md`. Se mueve de carpeta al cambiar de estado.

## Reglas no negociables
- **Nada se publica, programa, responde ni borra en una red sin confirmación explícita del usuario**
  para esa pieza concreta (red, cuenta, texto, fecha/hora). Mostrar vista previa antes.
- Nunca inventar métricas, testimonios, precios, resultados ni citas. Si falta un dato, pedirlo.
- No suplantar a otras personas o marcas ni usar contenido con derechos de terceros sin permiso.
- Contenido sobre dinero, trading, salud o legal: sin promesas de ganancias ni consejos
  personalizados; añadir el aviso de riesgo definido en el perfil de marca.
- Contenido pagado o patrocinado se marca como tal (#ad / colaboración pagada).
