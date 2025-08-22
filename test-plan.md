# Test Plan — Flujo de Compra (Amazon.com, simulado)

## 1. Objetivo
Validar el flujo esencial: búsqueda de producto → detalle de producto → añadir al carrito → checkout (simulado).

## 2. Alcance
- Navegación, búsqueda, filtros, sort.
- PDP (Product Detail Page): imágenes, precio, variantes, stock.
- Carrito: añadir, eliminar, actualizar cantidad.
- Checkout (simulado): formulario, validaciones, resumen.

Fuera de alcance: integración real con pagos o envíos.

## 3. Supuestos y riesgos
- Sitio puede cambiar UI sin aviso.
- Límite de captchas o protección anti-bots.
- Datos de prueba pueden variar.

## 4. Criterios
**Entrada:** entorno disponible, cuentas de prueba (cuando aplique).  
**Salida:** 0 bugs críticos abiertos, 95% casos pasados críticos, reporte final documentado.

## 5. Estrategia
- Caja negra, exploratorio + casos sistemáticos.
- Priorización por riesgo (alta/media/baja).
- Evidencia con capturas cuando aplique.
