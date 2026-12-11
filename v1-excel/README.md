**Sistema Contable Personal — Fase 1 (Excel)**

**Descripción del proyecto**

Este proyecto nace como una solución personal para administrar mis
finanzas de manera más organizada, visual y automatizada, inspirado
inicialmente en aplicaciones como Budge, pero adaptado completamente a
mis necesidades reales.

La idea principal no era únicamente crear un Excel de gastos, sino
construir un sistema financiero escalable que más adelante pudiera
evolucionar hacia:

- Power BI

- SQL

- Automatizaciones

- Aplicaciones web

- Integraciones con IA

Esta primera fase representa el MVP (Producto Mínimo Viable)
completamente funcional del sistema.

**Objetivos de la Fase 1**

- Centralizar todos los movimientos financieros.

- Automatizar cálculos de saldos y balances.

- Tener control sobre:

  - ingresos,

  - gastos,

  - préstamos,

  - transferencias,

  - tarjeta de crédito.

- Crear una experiencia de uso sencilla y rápida.

- Separar interfaz visual y base de datos.

- Preparar la estructura para futuras tecnologías.

**Tecnologías utilizadas**

- Microsoft Excel 2019

- VBA (Visual Basic for Applications)

- Tablas estructuradas

- Fórmulas avanzadas de Excel

- Validaciones y listas desplegables

**Arquitectura del sistema**

**1. Frontend (Interfaz)**

**Hoja:**

Nuevo Movimiento

Formulario visual utilizado para registrar movimientos financieros
mediante botones y automatización VBA.

Funciones:

- Registro rápido de movimientos.

- Interfaz amigable.

- Menor riesgo de errores manuales.

- Experiencia tipo aplicación.

**2. Backend (Base de datos)**

**Hoja:**

BD_Movimientos

Contiene todos los movimientos registrados por el sistema.

Características:

- Fuente única de verdad.

- Compatible con Power BI.

- Compatible con futuras bases de datos SQL.

- Estructura limpia y escalable.

**3. Motor financiero**

**Hoja:**

Configuración

Gestiona:

- cuentas

- tipos de movimiento

- categorías

- saldos iniciales

- cálculos automáticos

**4. Dashboard**

**Hoja:**

Dashboard

Visualización principal del sistema.

Muestra:

- dinero total

- ingresos del mes

- gastos del mes

- dinero prestado

- dinero recibido en préstamo

- distribución de cuentas

- indicadores financieros

Incluye filtro dinámico por mes.

**Funcionalidades implementadas**

**Movimientos**

- Ingresos

- Gastos

- Transferencias

- Préstamos

- Compra con tarjeta de crédito

- Pago de tarjeta de crédito

**Tarjeta de crédito**

- Cálculo automático de deuda utilizada.

- Cálculo de cupo disponible.

- Manejo correcto de pagos parciales o totales.

**Sistema de préstamos**

Diferenciación entre:

- dinero prestado a otras personas

- dinero recibido en préstamo

Sin afectar incorrectamente ingresos o gastos reales.

**Automatización**

Mediante VBA:

- formulario automatizado

- botón de guardado

- limpieza automática de campos

- inserción automática en base de datos
