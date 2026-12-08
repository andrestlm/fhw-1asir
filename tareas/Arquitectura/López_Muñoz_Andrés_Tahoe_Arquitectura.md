# Arquitectura moderna

**Alumno/a:** Andrés Tahoe López Muñoz

**Grupo:** 1ºASIR

**Arquitectura elegida:** Intel Foveros

---

## A) Básico — Qué es y para qué sirve

- Es una tecnologia incluida en los chips de Intel. Lo que hace es apilar y juntar "chiplets", que son trozos de silicio en un mismo paquete. Estos chiplets hace más completos de manera física a los procesadores. Los hace más densos, pero no más grandes.
- Sirve para tener procesadores más potentes, eficientes y pequeños. Ya que la combinación de chips dentro una misma base mejora el rendimiento, eficiencia energética y es más barato de hacer.
- Se utiliza en ordenadores, portátiles y centros de datos con procesadores de Intel modernos como Meteor Lake o Lakefield.
- La arquitectura de los chiplets se basa en una unión cara a cara (face-to-face bonding) con "microbumps" muy finos, lo que mejora la latencia y señal. Todo va montado bajo la misma base. Tienen distintas versiones, la última es "Foveros 3D", contando con bastantes mejoras respecto "Foveros 2.5D".

### Representación visual

![Diagrama](img/diagrama.png)

**O1. Lista de bloques**

1. Chips superiores
2. Microsoldaduras (Face-To-Face)
3. Thru-Silicon Vias
4. Active Interposer
5. Solder Bumps
6. Package

### CAPTURA 1 — Búsqueda avanzada

![busqueda](img/01_busqueda.png)
![busqueda](img/01.1_busqueda.png)

---

## B) Intermedio — Problema que mejora + comparativa

**Problema que mejora**
Lo que mejora es la baja eficiencia y alto coste de los chips monolíticos cuando crece la densidad de transistores.
Las arquitecturas con chiplets, como el foveros, solucionan esto dividiendo el chip en piezas más pequeñas (chiplets), reduciendo errores, mejorando el rendimiento de fabricación y combinando distintos tipos de componentes de forma mas flexible y económica.

**Tabla comparativa**


| Aspecto                                  | PC clásico monolítico                                                                              | Arquitectura Foveros                                                                                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Rendimiento de fabricación (Yield Rate) | Poco rendimiento en chips grandes                                                                    | Más alto gracias a troqueles más pequeños y reutilizables                                                                           |
| Personalización                         | Es limitada, ya que es mas dificil de rediseñar y añadir caracteristicas                           | Es muy modulable, pudiendose usar los chiplets respecto a su función.                                                                 |
| Integración con la tecnologia           | Todos los bloques deben usar el mismo nodo y es difícil escalar.                                    | Se puede combinar con distitnos nodos de distintos tamaños, haciendolo más adaptable.                                                |
| Ciclo de diseño                         | Menos flexible, cambios costosos y lentos, ya que cada chip se rehace enteramente                    | Más rapido, pudiendose reutilizar. Dando modularidad, combinar distintos bloques,creando una mayor adaptabilidad gracias a su diseño |
| Coste de fabricación                    | Costes altos por oblea grande, más defectos al aumentar tamaño y hay que hacer una gran inversión | Posibilidad de probar y reemplazar módulos individuales, reduce el desperdicio                                                        |

### CAPTURA 2 — Fuente oficial/técnica

![fuente](img/02_fuente.png)`

---

## C) Curioso — Dato/cifra + evidencia

**Dato/cifra (1 frase):**
La arquitectura de Foveros 2.5D permite un microbump pitch (la separación del módulo) de 36 µm, habilitando una unión chip-a-chip, cara a cara (F2F) para alta densidad de interconexión.

### CAPTURA 3 — Dato/diagrama señalado

![dato](img/03_dato.png)

---

## Fuentes

[Tabla especificaciones](https://chiplet-marketplace.com/pdf/20250822-proteantec.pdf)

[PDF de Intel foveros 2.5D](https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2025-07/foveros-25d-product-brief.pdf)

[Diagrama](https://www.geeknetic.es/Noticia/16683/Intel-reinventa-el-empaquetado-de-sus-CPUs-cosiendo-los-chiplets-Foveros-unos-a-otros-con-Co-EMIB.html)

[Geeknetic](https://www.geeknetic.es/Noticia/28659/Foveros-3D-sera-la-tecnologia-de-empaquetado-que-utilizaran-los-Intel-Core-Meteor-Lake.html)

[Geeknetic](https://www.geeknetic.es/Editorial/2738/Intel-Core-Ultra-Asi-aprovecha-la-arquitectura-Meteor-Lake-para-mejorar-rendimiento-en-GPU-e-IA.html)