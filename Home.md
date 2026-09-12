# Wiki del Proyecto: Simulación Flyweight (Rey Helado - Gunters)

# Eddie Santiago Rondón Capera — Código: 20251020108

**Asignatura:** Modelos de Programación — Grupo 020-81

---

## 1. Explicación del Patrón Flyweight en el Código

El patrón **Flyweight** se utilizó para optimizar el consumo de memoria RAM al simular un gran ejército de 100,000 pingüinos *Gunter*. La optimización se logra dividiendo el estado de los objetos en dos componentes:

* **Estado Intrínseco (Compartido):** Propiedades inmutables que no cambian entre instancias (el tipo de Gunter y su sonido `"Wenk"`). Estas instancias son administradas y reutilizadas por la clase `FabricaGunter`.
* **Estado Extrínseco (Contextual):** Propiedades variables únicas para cada individuo, representadas en `PosicionGunter` mediante las coordenadas de ubicación `(x, y)`.

Al desacoplar estos estados, el sistema evita instanciar 100,000 objetos pesados e independientes. En su lugar, únicamente crea **2 objetos Flyweight** compartidos en el pool de la fábrica.

---

## 2. Tabla de Comparación de Memoria RAM

A continuación se detallan los resultados obtenidos al ejecutar las dos variantes del sistema (`MainFlyweight` vs `MainSinFlyweight`):

| Métrica / Enfoque | Con Flyweight (`MainFlyweight`) | Sin Flyweight (`MainSinFlyweight`) |
| :--- | :---: | :---: |
| **Gunters simulados** | 100,000 | 100,000 |
| **Objetos creados en memoria** | **2 objetos** (compartidos) | **100,000 objetos** (independientes) |
| **Memoria usada antes (MB)** | 0 MB | 0 MB |
| **Memoria usada después (MB)** | 3 MB | 4 MB |
| **Memoria consumida (MB)** | **3 MB** | **4 MB** |

---

