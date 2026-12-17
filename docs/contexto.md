# Contexto · Sitio web MuCY

**Museo de la Canción Yucateca, A.C.** · Mérida, Yucatán
Última revisión: 16 de diciembre de 2026

Este documento explica *para quién* y *por qué* existe el sitio. El *cómo está construido* vive en [`ESTADO-DEL-PROYECTO.md`](./ESTADO-DEL-PROYECTO.md), y la operación diaria (deploys, respaldos) en [`operacion.md`](./operacion.md).

---

## 1. Qué es este sitio

No es un sitio institucional de museo: es un **escaparate de agenda**.

El museo no tiene una estrategia de contenido editorial en curso. Su motor digital es la programación de conciertos, sobre todo el ciclo semanal *Miércoles de Trova*, más eventos especiales ocasionales (galas, inauguraciones, certámenes). La programación suele confirmarse con poca antelación.

El canal principal de llegada son **códigos QR impresos** repartidos en hoteles, tiendas y comercios de Mérida, que apuntan a `mucy.mx/qr` (ver §3.1 del estado del proyecto).

### Usuario objetivo

Un turista en su cuarto de hotel, con el celular en la mano, decidiendo qué hacer hoy o mañana. No conoce el museo; está resolviendo un plan. De ahí salen las reglas de diseño:

- La respuesta a "¿qué hay?" debe verse sin hacer scroll.
- Mobile first de verdad, no responsive como concesión.
- Fecha, hora y precio pesan más que el nombre del artista (que al turista no le dice nada).
- La página debe seguir siendo útil aunque nadie la actualice en dos meses.

### Quién lo administra

La administración del museo captura eventos desde `/admin` (desde el celular). El desarrollo y la consultoría digital los lleva un consultor externo. El alcance comercial (Fase 1 entregada, Fase 2 cotizada: Talleres con pre-registro y Exposiciones bilingües) vive fuera del repo, en la documentación del consultor.

---

## 2. Programa: Miércoles de Trova

- Recurrente semanal, miércoles, típicamente a las 20:00 (hora de Mérida, UTC−6 todo el año).
- Precio variable: entrada libre, $50, $100, $200, 2 × $100 o "por confirmar".
- El artista a menudo se confirma pocos días antes; la información llega informal e incompleta ("y reconocidos intérpretes").
- A cada evento se le produce un **póster estático** para redes sociales; por eso el sitio permite compartir el póster como imagen (WhatsApp) además del enlace.

---

## 3. Datos del museo (fuente: lo publicado hoy en el sitio)

Viven en la sección "Visítanos" de `src/app/page.tsx` y en `src/components/Footer.tsx`.

| | |
|---|---|
| Horario | Martes a viernes 9:00–17:00 · Sábados 9:00–15:00 · Domingos y lunes cerrado |
| Entrada al museo | General $50 MXN · Estudiantes e INAPAM $25 MXN |
| Dirección | Calle 57 x 48, Centro Histórico, Mérida, Yucatán |
| Teléfono | (999) 923-7224 |
| Email | info@mucy.mx |
| WhatsApp | +52 999 323 8589 |
| Redes | facebook.com/MCYUCAC · instagram.com/mcancionyucatecaac |

### Dominios

- **`mucy.mx`**: canónico. Es el que va impreso en los QR: corto y fácil de dictar.
- **`www.mucy.mx`**: redirige a `mucy.mx` (308).
- **`museodelacancionyucateca.com`** (con y sin `www`): redirige a `mucy.mx`, para radio, prensa y menciones habladas. *Hoy está en 307 en Vercel aunque la intención documentada era 308.*
- **`api.mucy.mx`**: API PHP/MySQL en Hostinger (no lo sirve Vercel).
- **`museo.duch.mx`**: deploy de prueba, rama `prepre`. No es producción.

---

## 4. Pendientes de contenido (decisiones del museo, no de código)

1. **El concierto ocurre fuera del horario del museo.** *Miércoles de Trova* es a las 20:00 y el museo cierra a las 17:00. La página debería aclarar que el concierto es un acceso nocturno independiente del horario regular.
2. **Dos precios que se confunden.** Entrada al museo ($50) y entrada a un concierto ($50/$100) son cobros distintos. Nunca mostrar un precio suelto sin decir a qué corresponde. Falta definir si el boleto del concierto incluye acceso al museo.
3. **Mapa impreciso.** El enlace usa una búsqueda genérica de Google Maps; sustituir por coordenadas o Place ID.
4. **Agenda vacía.** El último evento capturado fue el 28 de octubre de 2026; desde entonces la portada muestra la diapositiva institucional. Es responsabilidad manual de la administración mantenerla.

---

## 5. Identidad de marca

El brandbook completo está en [`public/brandbook.html`](../public/brandbook.html) (también publicado en `mucy.mx/brandbook.html`). Resumen operativo:

**Color:** proporción 60% cremas / 30% verdes / 10% dorado.
- Verde profundo `#1A4A2E` · Verde institucional `#2D6A4F` · Verde medio `#40916C`
- Crema base `#F5F0E8` · Crema cálida `#EDE8DC`
- Dorado `#B8860B`: **solo acento** (línea, borde, botón, etiqueta), nunca fondo amplio
- Carbón `#1C1C1A`

**Tipografía:** Playfair Display (títulos, citas) · EB Garamond (párrafos) · Jost (navegación, botones, UI).

**Legibilidad** (público mayor): cuerpo mínimo 16px, meta de UI 14px.

**Voz:** culta, apasionada, orgullosa, accesible. Sin exclamaciones ni informalidad excesiva. Una versión en inglés debe ser adaptación cultural, no traducción literal.
