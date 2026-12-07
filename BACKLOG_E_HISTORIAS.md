# Historias de Usuario y Backlog — CineUniajc (Caso A)

## Historias de Usuario

### HU-01: Menú interactivo continuo y control de salida
* **Como** usuario o administrador de **CineUniajc**,
* **Quiero** navegar por un menú principal repetitivo en consola y poder salir cuando termine,
* **Para** ejecutar varias operaciones en la misma sesión sin que el programa se cierre por error.

### HU-02: Registrar películas (mín. 3), ver cartelera y seleccionar función
* **Como** administrador de **CineUniajc**,
* **Quiero** registrar como mínimo 3 películas en la cartelera, consultarlas y elegir cuál se proyectará en la función,
* **Para** tener una programación definida antes o durante la venta de entradas.

### HU-03: Visualizar estado de la sala en matriz 5x5 (`D` y `O`)
* **Como** vendedor o cliente de **CineUniajc**,
* **Quiero** ver la distribución de los 25 asientos de la sala única en una cuadrícula de `5x5` con `'D'` (disponible) y `'O'` (ocupado),
* **Para** identificar de forma clara qué puestos están libres y cuáles ya están tomados.

### HU-04: Venta de entradas ($12.000 COP), confirmación y bloqueo de asientos ocupados
* **Como** cliente o cajero de **CineUniajc**,
* **Quiero** comprar entradas a una tarifa fija de **$12.000 COP**, elegir fila y columna (`1` a `5`), confirmar la separación y evitar comprar puestos ya ocupados,
* **Para** realizar ventas seguras, sin reventa de asientos y con total claridad antes de apartar cada puesto.

### HU-05: Consultar ingresos en COP y generar respaldo en archivo TXT
* **Como** administrador de **CineUniajc**,
* **Quiero** consultar el total de entradas vendidas, los asientos disponibles y los ingresos en pesos colombianos (`COP`), además de exportar un respaldo en archivo `.txt`,
* **Para** llevar el control financiero de la función y conservar un reporte legible del estado de ventas y de la sala.

---

## Backlog del Proyecto (Product Backlog)

| Identificador | Historia de Usuario | Requerimientos Asociados | Prioridad |
| :--- | :--- | :--- | :--- |
| **HU-01** | Menú interactivo continuo y control de salida | `RF-07`, `RNF-01`, `RNF-02` | Alta |
| **HU-02** | Registrar películas (mín. 3), ver cartelera y seleccionar función | `RF-01`, `RF-02`, `RNF-01` | Alta |
| **HU-03** | Visualizar estado de la sala en matriz 5x5 (`D` y `O`) | `RF-04`, `RNF-02`, `RD-01` | Alta |
| **HU-04** | Venta de entradas ($12.000 COP), confirmación y bloqueo de asientos ocupados | `RF-03`, `RNF-01`, `RD-01`, `RD-02` | Alta |
| **HU-05** | Consultar ingresos en COP y generar respaldo en archivo TXT | `RF-05`, `RF-06`, `RNF-01`, `RD-02` | Media |
