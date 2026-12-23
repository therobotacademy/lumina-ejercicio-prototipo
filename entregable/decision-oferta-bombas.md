---
type: Decisión
estado: "Propuesta, pendiente de validar por Marta Rivas"
motivada por:
  - "[[req-03-temperatura-agua]]"
  - "[[req-04-nivel-de-ruido]]"
  - "[[req-06-repuestos-criticos]]"
  - "[[req-07-plazo-de-obra]]"
  - "[[req-08-parada-maxima]]"
---
# Decisión sobre la oferta de bombas EB-07

> **Propuesta pendiente de validar** por Marta Rivas, responsable de revisar la oferta frente a los requisitos ([[acta-reunion-arranque]], acciones).

## Contexto

Hidrotec Demo S.L. oferta la bomba VX-150/4 para la EB-07 (oferta HD-2026-0317, revisión 0, [[resumen-hoja-datos-bomba]]). Comparada con los requisitos del [[correo-cliente-requisitos]] y del [[acta-reunion-arranque]], el resultado es:

| Requisito | Exigido | Ofertado | Cumple |
|-----------|---------|----------|--------|
| [[req-01-caudal-por-bomba]] | 180 m³/h | 180 m³/h | sí |
| [[req-02-altura-manometrica]] | 45 m | 46 m | sí |
| [[req-03-temperatura-agua]] | Hasta 40 °C | Hasta +35 °C | no |
| [[req-04-nivel-de-ruido]] | Máximo 80 dB(A) a 1 m | 82 dB(A) a 1 m | no |
| [[req-05-motor]] | IE3 como mínimo, 400 V, 50 Hz | IE3, 400 V / 50 Hz | sí |
| [[req-06-repuestos-criticos]] | 48 horas | «Consultar disponibilidad» | no consta |
| [[req-07-plazo-de-obra]] | Obra en 6 semanas desde la orden de pedido | Entrega en 8 semanas desde pedido | no |
| [[req-08-parada-maxima]] | Máximo 48 horas seguidas | No consta | no consta |

## Opciones

- **Aceptar:** descartada. La oferta, tal como está, incumple la temperatura y el ruido.
- **Pedir aclaraciones:** elegida. Caudal, altura y motor cumplen, y el fabricante aún puede corregir o completar la oferta.
- **Rechazar:** descartada por ahora, por ese mismo motivo.

## Decisión propuesta

**Pedir aclaraciones** antes de aceptar o rechazar la oferta.

**A Hidrotec Demo:**

1. ¿Puede ofertar una bomba válida para agua a 40 °C y con 80 dB(A) como máximo a 1 m? ([[req-03-temperatura-agua]], [[req-04-nivel-de-ruido]])
2. ¿Garantiza el cierre mecánico y los rodamientos en 48 horas? ([[req-06-repuestos-criticos]])
3. ¿Puede acortar la entrega de 8 semanas? ([[req-07-plazo-de-obra]])
4. ¿Incluye la oferta las dos bombas de la configuración 1+1? La hoja de datos no dice cuántas. ([[acta-reunion-arranque]], punto 1; [[resumen-hoja-datos-bomba]])

**Al Consorcio de Aguas del Valle Norte:**

1. ¿Confirma las 6 semanas de obra y las 48 horas seguidas de parada máxima? ([[req-07-plazo-de-obra]], [[req-08-parada-maxima]])
2. ¿Admite cambios el plazo? ([[req-07-plazo-de-obra]])

## Consecuencias

- La oferta no se acepta ni se rechaza hasta tener las respuestas.
- Con ellas habrá que revisar los requisitos afectados y esta decisión.
- La fecha límite para recibir las respuestas no consta en las fuentes.
