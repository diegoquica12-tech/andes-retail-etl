# ANDES RETAIL SAS
## Guía de Entendimiento del Flujo 

Para garantizar que el tablero de control esté listo a las **06:00 AM** con datos confiables, el pipeline sigue esta secuencia lógica de ingeniería de datos:

### Paso 1: Ingesta Multi-Fuente y CDC (Capa Bronze)
El flujo comienza con la extracción de datos de 5 fuentes distintas. 
* **E-commerce:** Se utiliza **CDC (Change Data Capture)** para capturar solo las ventas nuevas desde las 23:59, evitando procesar toda la base de datos.
* **ERP y WMS:** Se ingesta la data del día anterior (Corte 00:30 y 01:00).
* **Control:** Cada carga registra un **Watermark** (marca de tiempo). Si el proceso se detiene, el pipeline sabe exactamente desde qué segundo reanudar sin duplicar registros (**Idempotencia**).

### Paso 2: Validación de Contratos y Calidad (Capa Silver)
Antes de transformar, el sistema actúa como un "filtro" de seguridad:
* **Data Contracts:** Se verifica que el esquema sea correcto (ej. que `net_total` sea numérico). Si el origen cambió el formato, el dato se aisla para evitar que el pipeline "rompa".
* **Reglas de Calidad:** Se ejecutan tests automáticos. Si la tabla de ventas llega con 0 registros (dataset vacío), el proceso se detiene y envía una alerta, evitando mostrar un "verde falso" en el tablero.

### Paso 3: Unificación de Identidad (MDM)
Dado que el CRM tiene clientes duplicados (ej. "Omar Otálora" vs "O. Otalora"), aplicamos **Master Data Management**. 
* El sistema busca el documento de identidad y crea un **Golden Record** (registro único), asegurando que el histórico de compras de una persona no esté fragmentado.

### Paso 4: Historización y Modelo Estrella (Capa Gold)
Aquí los datos se estructuran para el análisis:
* **SCD Tipo 2:** Si un cliente cambia de ciudad de residencia, guardamos la versión anterior y la nueva. Esto permite que las ventas pasadas sigan asociadas a la ciudad donde ocurrieron originalmente.
* **Hecho Separado:** Las devoluciones se cargan en una tabla distinta a las ventas para permitir un análisis de linaje claro sobre por qué se devuelven los productos.

* ##  Detalle del Modelo Estrella (Zona Gold)

Una vez que los datos han sido procesados y limpiados en la Zona Silver, se cargan en un **Modelo Estrella** optimizado para consultas analíticas rápidas y reportes de alta precisión. A continuación, se explica la función de cada componente del diagrama:

### 1. Tablas de Hechos (Fact Tables): El "Qué pasó"
El modelo utiliza dos tablas de hechos principales para separar procesos de negocio distintos:
* **Fact_Ventas:** Contiene el corazón de la operación. Aquí se registran las transacciones de tiendas físicas y e-commerce. Incluye las métricas de **Ingreso Bruto** y **Descuentos**.
* **Fact_Devoluciones:** *Decisión de diseño clave.* Se modela como un hecho separado para garantizar la trazabilidad total. Esto permite identificar qué productos o transportadoras generan más retornos sin afectar la sumatoria simple de ventas.
* **Métrica Calculada (Ingreso Neto):** Se obtiene mediante la fórmula `Ingreso Bruto - Descuentos - Devoluciones`, centralizada en la capa semántica.

### 2. Dimensiones (Dimension Tables): El "Contexto"
Las dimensiones rodean a los hechos y permiten filtrar y agrupar la información:
* **Dim_Cliente (SCD Tipo 2):** Almacena el "Golden Record" generado por el MDM. Gracias al SCD2, podemos saber dónde vivía el cliente al momento de la compra, incluso si se mudó después.
* **Dim_Producto:** Contiene la jerarquía del catálogo (Categoría, Subcategoría, SKU) y los precios vigentes provenientes del PIM.
* **Dim_Tiempo:** Crucial para medir la **Latencia**. Permite comparar la fecha de venta vs. la fecha de carga para asegurar que los datos estén disponibles antes de las 06:00 AM.
* **Dim_Logistica (OTIF):** Aquí se almacenan las fechas de promesa de entrega versus las fechas reales del WMS. Es la base para calcular si un pedido fue **On-Time** (a tiempo) e **In-Full** (completo).

### 3. Integridad Referencial y Claves Sustitutas (Surrogate Keys)
* **Claves Sustitutas (SK):** Notarás que las uniones no se hacen por el "ID de cliente" original del CRM, sino por una clave numérica generada por el Data Warehouse. Esto protege el modelo contra cambios en los sistemas de origen y facilita el manejo de históricos (SCD2).
* **Relaciones:** El modelo sigue una estructura de uno-a-muchos ($1:N$) desde las dimensiones hacia los hechos, garantizando que no haya duplicidad de datos al realizar agregaciones (sumas o promedios).

---

### Paso 5: Publicación y Seguridad (Capa Semántica)
Finalmente, los datos se exponen a las herramientas de BI:
* **Linaje:** Cada KPI (como el OTIF) tiene un rastro documentado desde la fuente hasta el reporte.
* **Seguridad (RLS):** Las reglas de quién puede ver qué (ej. gerentes por zona) se aplican aquí, centralizando la seguridad y evitando que se manipule en el reporte visual.




##  Impacto en el Negocio
Gracias a este diseño en la Zona Gold, Andes Retail S.A.S. logra:
1.  **Eliminar el "Verde Falso":** Solo se visualizan datos que han pasado por el control de calidad de la zona Silver.
2.  **Reporte OTIF Confiable:** Al tener las fechas de logística vinculadas directamente a la venta, el cálculo de cumplimiento es automático y auditable.
3.  **Análisis Omnicanal:** Se pueden comparar ventas físicas vs. e-commerce bajo un mismo estándar de cliente y producto.
