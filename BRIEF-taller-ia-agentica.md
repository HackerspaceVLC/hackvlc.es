# Brief: taller de IA agéntica + organización de talleres y socios

Fuente: entrevista con Ignacio LD (2026-09-28). Todo lo que no está aquí no se ha decidido: no inventar.

## 1. Datos del taller abierto

| Campo | Valor |
|---|---|
| Título | **IA desde 0 a programar con IA agéntica** (no cambiar: es el del cartel impreso) |
| Gancho/subtítulo | "cómo trabajo yo" (de 0 a cómo trabaja Ignacio, con sentido) |
| Fecha | **Sábado 28 de noviembre de 2026** |
| Hora | **11:30 a 14:00** (2 h 30 min, con **30 min de descanso incluido**) |
| Frontmatter | `date: 2026-11-28T11:30:00+01:00` |
| Coste | **Gratis y abierto** a cualquiera |
| Aforo | **15 plazas** |
| Lugar | Hackerspace Valencia, C/ de Francesc Martinez, 19, 46020 València (Benimaclet) |
| Imparte | Ignacio LD, con enlace a **https://ignacio.tech** |
| Idioma | Castellano |
| URL | `/workshops/taller-ia-agentica/` **no puede cambiar** (el QR del cartel impreso apunta ahí) |

### Contexto que cambia

- La **Hackathon NASA es el 13, 14 y 15 de noviembre de 2026**, NO el sábado 3 de octubre. El taller es después, para dar tiempo a recuperarse.
- Hay que quitar toda mención a "3 de octubre" / "3/10" / "de cara a la hackathon" en la web (ES y EN). También en el deck (`taller-ia-agentica-basica`: README, portada de `slides.md`, notas), en otro repo.
- La "checklist para la hackathon" del cierre deja de tener sentido: se sustituye por "cómo seguir" + invitación a la versión para socios.

### Tono (obligatorio en la página)

- "Así es como trabajo yo"; seguramente hay formas mejores.
- No lo sé todo; abierto a críticas constructivas.

### Estructura de la versión abierta (aprobada)

Más breve y menos hands-on que la de socios: más demo, menos práctica.

**Parte 1: Un agente, bien hecho**

| Bloque | Min |
|---|---|
| Intro: qué te llevas | 5 |
| Fundamentos, en directo: la misma tarea en un chat y luego con un agente; de ahí salen el bucle, las herramientas y el contexto (sin teoría en frío) | 15 |
| Harness y tiers: qué modelo para cada tipo de tarea (local/gratis, barato, caro) | 15 |
| Primer flujo: agente simple + `AGENTS.md`, y después el **router** por tiers (elige el modelo más barato que resuelve cada tarea) | 20 |
| MCP: conectar ese agente a tus cosas | 10 |

**Descanso: 30 min**

**Parte 2: Muchos agentes (cómo trabajo yo)**

| Bloque | Min |
|---|---|
| Herdr + demo A (varios agentes en paralelo) | 20 |
| Orquestador y workers con worktrees y PRs + demo B | 30 |
| Cierre: cómo seguir + anuncio de la versión para socios | 10 |

**Fuera de la versión abierta** (van a la de socios): Engram/memoria, configuración a fondo (skills, hooks, seguridad), agentes remotos, slides con IA, práctica guiada.

### Inscripción

- El evento de Meetup **aún no existe**; se anunciará "en un futuro próximo".
- De momento: enlace al grupo (https://www.meetup.com/es-ES/hackerspace-valencia/), con el texto "la inscripción se abrirá en Meetup".
- Cuando exista el evento: sustituir por su enlace directo.
- Mantener: plazas limitadas, "si no puedes venir, borra tu inscripción".

### Material gráfico

- **Cartel A3 (`posters/taller-ia-agentica-a3*`): NO TOCAR.** Ya está impreso y colgado.
- **Portada web** `static/images/workshop/taller-ia-agentica.webp`: **actualizar**. Ahora pone "Más info y fecha próximamente"; debe poner la fecha (sábado 28 de noviembre, 11:30), y se puede añadir gratis / 15 plazas. Mismo estilo.

## 2. Versión para socios (nueva página)

- Más práctica, "en confianza", **en varias sesiones**, grupo pequeño.
- Número de sesiones, fechas y aforo: **por anunciar** (no se ha decidido nada más).
- Página propia en Talleres (ES + EN). Su tarjeta sale en **Próximos** con la etiqueta **"Solo socios · fecha por anunciar"** y un botón a "Cómo hacerse socio".
- Incluye una versión corta de "¿Por qué hacerte soci@?".
- La página del taller abierto la enlaza en el cierre: "¿Te sabe a poco? Hay una versión para socios, con práctica y en varias sesiones".

## 3. Socios: "¿Por qué hacerte soci@?"

Ventajas (lista cerrada, confirmada):

- Llave y acceso al espacio cuando quieras, en un horario razonable.
- Voto en la asociación.
- Acceso al Telegram de soci@s.
- Participación en proyectos de grupo.
- Talleres solo para socios, más prácticos y en grupo pequeño (p. ej. IA agéntica).

Cuotas:

- **Cuota mensual:** 10 € (sin empleo, estudiantes, personas jubiladas...) o 25 € (en activo).
- **Cuota de alta:** 25 €, un único pago al hacerte soci@, en ambos casos. Usar el término "cuota de alta" (no "matrícula").
- Corregir también `content/*/pages/alta.md`: hoy no dice que la cuota es mensual ni menciona la cuota de alta.

Dónde se ve (decidido):

1. **Menú principal:** botón destacado "Hazte soci@" a la página de alta (todas las páginas).
2. **Home:** bloque completo "¿Por qué hacerte soci@?" con ventajas, cuotas y botón.
3. **Listado de talleres:** franja corta antes de "Próximos" ("Los socios tenéis talleres propios, más prácticos y en grupo pequeño" + botón). Sin repetir el bloque entero.
4. **Página del taller para socios:** versión corta de las ventajas.

## 4. Organización del listado de talleres (aprobada)

Hoy `themes/hackvlc/layouts/workshops/list.html` separa próximos y pasados solo por `date`, y varios talleres llevan la fecha de relleno `2024-01-01`, por lo que salen como "pasados 2024". Nueva organización:

1. **Próximos:** solo con fecha real (o "Solo socios · fecha por anunciar"). La tarjeta muestra fecha, hora, plazas y "Gratis" o "Solo socios".
   - Taller abierto de IA agéntica (28/11/2026).
   - Taller de IA agéntica para socios (fecha por anunciar).
2. **Recurrentes:** Merendojo y Puertas Abiertas, sin fecha fija, con enlace a Meetup. Merendojo deja de salir como "taller de nov 2024".
3. **Bajo demanda / los repetimos si hay interés:** Git, DaVinci, KiCad.
4. **Pasados por año:** solo los que tienen fecha real (DeepSeek 2025, IA generativa 2024, Portfolio 2024...).
   - **Audio:** ya no se da. Va a Pasados, al final, en un grupo "Anteriores" (no tiene año conocido).

Además: franja de socios antes de "Próximos" (ver sección 3). Esto pide algún campo en el frontmatter (p. ej. `status`/`kind`: upcoming, members, recurring, on-demand, past; `time`, `capacity`, `price`) en lugar de depender de fechas falsas. Todo en ES y EN.

## 5. Otros cambios acordados

- DeepSeek (ES + EN): enlace `ignaciodelgado.com` → **https://ignacio.tech**.

## Pendiente / a confirmar

- (Resuelto) Retrobooth y DeepSeek ya enlazan a ignacio.tech; ya no queda ningún `ignaciodelgado.com` en el repo.
- Enlace directo del evento de Meetup (cuando exista).
- Sesiones, fechas y aforo de la versión para socios.
- El deck (otro repo) necesita corregir la fecha de la hackathon y ajustarse a la versión abierta de 2 h; queda fuera de este repo.
