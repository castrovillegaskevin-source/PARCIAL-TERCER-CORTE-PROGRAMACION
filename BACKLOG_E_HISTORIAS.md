# 📋 Historias de Usuario y Backlog - CineUniajc (Caso A)

## 📌 Historias de Usuario

* **[HU-01] Menú Interactivo Continuo y Control de Salida**
  * **Como** operario del cine,
  * **Quiero** contar con un menú interactivo continuo de 7 opciones (Registrar película, Ver cartelera, Comprar entrada, Ver estado de la sala, Consultar ingresos, Generar respaldo TXT y Salir),
  * **Para** gestionar toda la operación de la jornada y finalizar el sistema de forma controlada incluso si no hay ventas.
  * **Requerimiento asociado:** RF-07, RNF-01

* **[HU-02] Gestión y Selección de Cartelera**
  * **Como** operario del cine,
  * **Quiero** registrar mínimo 3 películas, consultar la cartelera y seleccionar la película de la función,
  * **Para** mantener actualizada la programación de la única sala de CineUniajc.
  * **Requerimiento asociado:** RF-01, RF-02, RNF-02

* **[HU-03] Visualización del Estado de la Sala (Matriz 5x5)**
  * **Como** operario y cliente del cine,
  * **Quiero** visualizar la distribución de los 25 asientos en una cuadrícula de 5 filas por 5 columnas identificada con `D` (disponible) y `O` (ocupado),
  * **Para** conocer en tiempo real qué ubicaciones están libres u ocupadas antes y después de cada compra.
  * **Requerimiento asociado:** RF-04, RD-01

* **[HU-04] Venta de Entradas y Validación de Asientos**
  * **Como** cliente del cine,
  * **Quiero** indicar la cantidad de entradas a comprar ($12.000 COP cada una), elegir la posición de mis asientos, poder cambiar de opinión antes de confirmar y evitar que se vendan puestos ya ocupados (`O`),
  * **Para** asegurar mi ubicación exacta en la sala sin riesgo de doble venta.
  * **Requerimiento asociado:** RF-03, RNF-01, RD-01, RD-02

* **[HU-05] Consulta de Ingresos y Respaldo en Archivo TXT**
  * **Como** administrador de CineUniajc,
  * **Quiero** consultar las entradas vendidas, asientos disponibles, ingresos totales en pesos colombianos y generar un respaldo físico en un archivo `.txt`,
  * **Para** llevar el control financiero y conservar el registro de ventas al finalizar la jornada.
  * **Requerimiento asociado:** RF-05, RF-06, RD-02, RNF-02

---

## 📊 Backlog del Proyecto (Product Backlog)

| Identificador | Historia de Usuario | Prioridad |
| :--- | :--- | :--- |
| **HU-01** | Menú interactivo continuo y control de salida | Alta |
| **HU-02** | Registrar películas (mín. 3), ver cartelera y seleccionar función | Alta |
| **HU-03** | Visualizar estado de la sala en matriz 5x5 (`D` y `O`) | Alta |
| **HU-04** | Venta de entradas ($12.000 COP), confirmación y bloqueo de asientos ocupados | Alta |
| **HU-05** | Consultar ingresos en COP y generar respaldo en archivo TXT | Media |
