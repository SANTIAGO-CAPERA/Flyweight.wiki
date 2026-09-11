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

## 3. Diagrama de Clases UML

```mermaid
classDiagram
    namespace domain {
        class TipoGunter {
            <<enumeration>>
            NORMAL
            SOMBRERO
            -String descripcion
            +getDescripcion() String
        }
    }

    namespace flyweight {
        class Gunter {
            -TipoGunter tipo
            -String sonido
            +Gunter(TipoGunter tipo, String sonido)
            +hacerSonido() void
        }

        class FabricaGunter {
            -Map~TipoGunter, Gunter~ pool
            +obtenerGunter(TipoGunter tipo) Gunter
            +cantidadGuntersCreados() int
        }

        class PosicionGunter {
            -int x
            -int y
            -Gunter gunter
            +PosicionGunter(int x, int y, Gunter gunter)
            +activar() void
        }
    }

    namespace sinflyweight {
        class GunterCompleto {
            -String tipo
            -String sonido
            -int x
            -int y
            +GunterCompleto(String tipo, String sonido, int x, int y)
            +hacerSonido() void
        }
    }

    namespace util {
        class MemoryDisplay {
            +memoriaUsadaMB() long
        }
    }

    namespace app {
        class MainFlyweight {
            -int TOTAL_GUNTERS
            -int LIMITE_COORDENADA
            +main(String[] args) void
        }

        class MainSinFlyweight {
            -int TOTAL_GUNTERS
            -int LIMITE_COORDENADA
            +main(String[] args) void
        }
    }

    %% Relaciones
    Gunter --> TipoGunter : usa
    FabricaGunter "1" o-- "*" Gunter : gestiona pool
    PosicionGunter "1" --> "1" Gunter : estado intrínseco (compartido)

    MainFlyweight ..> FabricaGunter : usa
    MainFlyweight ..> PosicionGunter : crea arreglo
    MainFlyweight ..> MemoryDisplay : usa

    MainSinFlyweight ..> GunterCompleto : crea arreglo
    MainSinFlyweight ..> MemoryDisplay : usa
