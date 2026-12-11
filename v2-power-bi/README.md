**Sistema Contable Personal — Fase 2 (Power BI)**

**Descripción del proyecto**

La Fase 2 representa la evolución del Sistema Contable Personal
desarrollado inicialmente en Excel.

El objetivo principal de esta etapa fue transformar el sistema de
información financiera creado en la Fase 1 en un modelo de análisis
interactivo utilizando Power BI, manteniendo la estructura de
movimientos y cuentas del sistema original.

Esta fase permitió separar de manera más clara la **base de datos**, el
**modelo de datos**, las **medidas financieras** y la **capa de
visualización**, creando un dashboard mucho más dinámico y escalable.

El sistema pasó de ser principalmente una herramienta de registro y
consulta en Excel a convertirse también en una herramienta de **análisis
financiero interactivo**.

**Objetivos de la Fase 2**

- Migrar la información financiera de Excel a Power BI.

- Construir un modelo de datos relacional.

- Crear una tabla calendario para el análisis temporal.

- Crear medidas utilizando DAX.

- Implementar filtros dinámicos por mes y año.

- Mantener correctamente la lógica financiera desarrollada en Excel.

- Diferenciar movimientos que representan ingresos/gastos reales de
  movimientos como préstamos y transferencias.

- Crear un dashboard financiero interactivo.

- Analizar ingresos y gastos por categoría.

- Analizar la distribución del dinero entre cuentas.

- Visualizar la evolución del balance a través del tiempo.

- Integrar información de tarjeta de crédito.

- Crear una estructura preparada para futuras ampliaciones del sistema.

**Tecnologías utilizadas**

- Microsoft Excel

- Microsoft Power BI

- Power Query

- DAX

- Modelo de datos relacional

- Tablas estructuradas

- Relaciones entre tablas

- Medidas calculadas

- Visualizaciones interactivas

**Arquitectura del sistema**

**1. Fuente de datos**

La información financiera continúa siendo registrada en el sistema
desarrollado en Excel.

La principal fuente de información corresponde a la tabla:

**tblMovimientos**

Esta tabla contiene los movimientos financieros registrados por el
usuario.

Entre sus principales campos se encuentran:

- Fecha

- Tipo

- Categoría

- Cuenta_Origen

- Cuenta_Destino

- Persona

- Valor

- Estado

- Descripción

La tabla funciona como fuente principal para el análisis financiero
realizado en Power BI.

**2. Modelo de datos**

Para mejorar el análisis temporal y estructurar correctamente la
información se creó un modelo de datos compuesto principalmente por:

**Calendario**

Tabla utilizada para controlar el análisis temporal.

Contiene información como:

- Fecha

- Año

- AñoMes

- Mes

- MesCorto

- MesNum

La tabla calendario mantiene una relación de tipo **1 a muchos** con
tblMovimientos, permitiendo filtrar los movimientos según el período
seleccionado.

**Cuentas**

Tabla utilizada para almacenar las cuentas financieras del sistema.

Contiene información como:

- ID

- Cuenta

- Tipo

- Saldo inicial

- Saldo actual

La tabla permite analizar la distribución del dinero disponible entre
las diferentes cuentas y excluir cuentas de tipo pasivo cuando
corresponde.

**tblMovimientos**

Tabla central del modelo financiero.

Relacionada con la tabla Calendario para permitir el análisis temporal
de los movimientos.

**3. Motor financiero**

El procesamiento financiero del sistema se trasladó progresivamente de
las fórmulas de Excel hacia medidas DAX.

Entre las principales medidas desarrolladas se encuentran:

- Dinero Total

- Deuda TC

- Dinero Neto

- Ingresos

- Gastos

- Balance

- Cupo Total

- Disponible

- % Uso TC

- % Participación

Estas medidas permiten que los indicadores respondan dinámicamente a los
filtros aplicados en el dashboard.

**4. Sistema de préstamos**

Se mantuvo la lógica desarrollada en la Fase 1.

Los movimientos de tipo **Préstamo** no son considerados automáticamente
como ingresos o gastos reales.

Se diferencian principalmente entre:

- Dinero prestado a otras personas.

- Dinero recibido en préstamo.

Esto permite que los préstamos afecten el movimiento de las cuentas sin
distorsionar los indicadores de ingresos y gastos.

**5. Tarjeta de crédito**

El sistema mantiene el control de la tarjeta de crédito mediante medidas
específicas.

Se implementaron indicadores para visualizar:

- Cupo total.

- Deuda utilizada.

- Cupo disponible.

- Porcentaje de utilización.

La deuda total se maneja de forma independiente al filtro mensual,
debido a que el ciclo de la tarjeta puede cruzar diferentes meses
calendario.

**6. Dashboard financiero**

Se construyó un dashboard interactivo como interfaz principal del
sistema.

El dashboard contiene diferentes secciones de análisis:

**Indicadores principales**

- Dinero total.

- Deuda total.

- Dinero neto.

- Balance del mes.

**Distribución de cuentas**

Gráfico de anillo utilizado para visualizar cómo se distribuye el dinero
total entre las diferentes cuentas activas.

También se incorporó una tabla complementaria con:

- Cuenta.

- Saldo.

- Porcentaje de participación.

**Resumen mensual**

Se muestran:

- Ingresos.

- Gastos.

- Balance.

Estos indicadores responden al período seleccionado.

**Ingresos por categoría**

Gráfico que permite analizar de dónde provienen los ingresos del período
seleccionado.

Las categorías pueden incluir, entre otras:

- Salario.

- Mensualidad.

- Regalo.

- Venta.

- Otros.

**Gastos por categoría**

Gráfico utilizado para analizar en qué categorías se concentra el gasto.

**Tendencia del balance**

Gráfico de línea que muestra la evolución del balance a través de los
meses del año.

Este gráfico utiliza la tabla Calendario y permite visualizar todos los
meses, incluso aquellos que no presentan movimientos.

La tendencia responde al año seleccionado, independientemente del mes
seleccionado para el resto del dashboard.

**Últimos movimientos**

Tabla utilizada para visualizar directamente los movimientos registrados
en el sistema.

Permite consultar información como:

- Fecha.

- Tipo.

- Categoría.

- Valor.

**7. Filtros interactivos**

Se implementó un sistema de selección temporal mediante filtros de:

- Año.

- Mes.

Los filtros permiten analizar dinámicamente la información financiera
correspondiente al período seleccionado.

No todos los indicadores responden de la misma manera al filtro
temporal.

Los indicadores correspondientes a información acumulada o actual, como:

- Dinero total.

- Deuda total.

se mantienen independientes del filtro mensual cuando corresponde.

Mientras que los indicadores propios del período, como:

- Ingresos.

- Gastos.

- Balance.

- Ingresos por categoría.

- Gastos por categoría.

responden al período seleccionado.

**Funcionalidades implementadas**

- Modelo de datos relacional.

- Tabla calendario.

- Relación Calendario → tblMovimientos.

- Medidas DAX.

- Filtros dinámicos por año y mes.

- Indicadores financieros.

- Distribución del dinero por cuenta.

- Participación porcentual de las cuentas.

- Ingresos por categoría.

- Gastos por categoría.

- Tendencia mensual del balance.

- Control de tarjeta de crédito.

- Porcentaje de utilización de la tarjeta.

- Visualización de últimos movimientos.

- Manejo correcto de préstamos.

- Separación entre indicadores mensuales e indicadores independientes
  del período.

**Resultado de la Fase 2**

La Fase 2 convirtió el sistema desarrollado inicialmente en Excel en una
herramienta de análisis financiero interactiva.

El proyecto actualmente permite no solamente registrar y almacenar
movimientos, sino también analizarlos mediante diferentes perspectivas
financieras y temporales.

La arquitectura desarrollada deja una base preparada para futuras etapas
del proyecto, incluyendo posibles integraciones con:

- SQL.

- Automatizaciones.

- Aplicaciones web.

- APIs.

- Inteligencia Artificial.

Con esta etapa se completa la migración y construcción de la capa
analítica del sistema mediante Power BI.
