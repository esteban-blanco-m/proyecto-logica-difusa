# Proyecto Lógica Difusa

**Lógica difusa: cálculo de la propina**

## Diagrama del sistema

```mermaid
flowchart LR
    A[Atención del personal<br/>0 – 10] --> F[Fusificación]
    T[Tiempo de espera<br/>0 – 60 min] --> F
    F --> R["Evaluación de reglas<br/>Y = min"]
    R --> G["Agregación<br/>max por etiqueta"]
    G --> D[Defusificación<br/>centro de gravedad]
    D --> P[Propina %]
```

Sistema de inferencia difusa tipo Mamdani que sugiere el porcentaje de propina en un restaurante.

## Variables

| Variable | Rango | Conjuntos |
|----------|-------|-----------|
| Atención del personal (entrada) | 0 – 10 | Muy mala, Mala, Regular, Buena, Excelente |
| Tiempo de espera (entrada) | 0 – 60 min | Muy corto, Corto, Medio, Largo, Muy largo |
| Propina (salida) | 0 – 25 % | Muy baja, Baja, Media, Alta, Muy alta |

## Matriz de reglas

| Atención \ Tiempo | Muy corto | Corto | Medio | Largo | Muy largo |
|---|---|---|---|---|---|
| Muy mala | Baja | Muy baja | Muy baja | Muy baja | Muy baja |
| Mala | Media | Baja | Baja | Muy baja | Muy baja |
| Regular | Alta | Media | Media | Baja | Muy baja |
| Buena | Muy alta | Alta | Media | Media | Baja |
| Excelente | Muy alta | Muy alta | Alta | Media | Media |

## Proceso

1. **Fusificación** de las entradas con las funciones de pertenencia.
2. **Inferencia:** cada regla se evalúa con `min` (operador Y) y las salidas iguales se combinan con `max`.
3. **Defusificación** por centro de gravedad.

El ejemplo completo (atención 7, espera 35 min) está en [presentacion.pdf](presentacion.pdf).


---

Proyecto del curso de Inteligencia Artificial, Pontificia Universidad Javeriana.
**Grupo Axiom:** Sophie Mejía · Santiago Ibáñez · Joel Martínez · Esteban Blanco
