# Reportes de Movimientos

Aplicación web de una sola página para registrar movimientos de transporte y emitir el reporte que se adjunta a la factura. Funciona sin servidor: se abre el archivo en el navegador y los datos quedan guardados en el equipo.

## Qué hace

- **Registro de movimientos** con cliente, fecha, N° de reporte, solicitante y observaciones.
- **Cuatro formas de cobro:**
  - *Por viajes* — cantidad × costo por viaje.
  - *Arriendo* — valor mes ÷ días del mes × días trabajados (sin redondear el valor/día).
  - *Por horas* — horas × valor hora.
  - *Precio fijo* — monto neto directo.
- **IVA configurable**, calculado por línea y en el total del período.
- **Importar Excel** — lee las planillas existentes (movimientos y arriendo), detecta el formato por sus encabezados, salta filas de relleno y de totales, y omite los N° de reporte ya cargados.
- **PDF apaisado** con encabezado del emisor, bloque «Facturar a», rango de reportes incluidos, columnas Neto / IVA / Total c/IVA y fila de totales del período.
- **Exportar CSV** con separador `;` y decimales con coma, para abrir directo en Excel en español.
- **Respaldar / Restaurar** todo el historial en un archivo JSON.
- **Libreta de clientes** con RUT, dirección y tarifas por cliente.

## Cómo se usa

Abre `index.html` en el navegador. No hace falta instalar nada ni levantar un servidor.

Primer uso:

1. **Datos del emisor** — razón social, RUT, moneda, % de IVA y valores por defecto.
2. **Clientes** — RUT y dirección de cada cliente (aparecen en el PDF).
3. Registra movimientos, o usa **Importar Excel** con una planilla existente.

## Dónde se guardan los datos

En el `localStorage` del navegador, en el propio equipo. No se envía nada a ningún servidor y el PDF se genera localmente.

Esto implica que **limpiar los datos del navegador borra el historial**. Usa el botón **Respaldar** con regularidad.

## Formatos de Excel que reconoce

**Planilla de movimientos** — necesita columnas cuyos encabezados contengan `Reporte` y `Viajes`. Aprovecha además `Fecha`, `Cantidad de Viajes`, `Costo de Viajes`, `Observaciones` y `Solicitante`.

**Planilla de arriendo** — necesita `Valor mes` y `Días de trabajo`. Aprovecha además `Turnos`/`Item`, `días proporcional trabajado` y `Observaciones`, de donde deduce la fecha de inicio del rango.

## Dependencias

Se cargan desde CDN, así que la primera carga necesita conexión:

- [Tailwind CSS](https://tailwindcss.com/) — estilos
- [jsPDF](https://github.com/parallax/jsPDF) + AutoTable — generación del PDF
- [SheetJS](https://sheetjs.com/) — lectura de las planillas

## Pendiente

- Backend para sincronizar entre dispositivos y dejar de depender del `localStorage`.
