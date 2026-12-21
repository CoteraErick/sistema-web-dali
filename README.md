<img src="imagen/logo/logo1.png" alt="" width="88">

# Tienda D’Ali · Sistema web de ventas e inventario

Prototipo académico de una tienda de víveres. Permite consultar nueve productos, identificar existencias bajas y practicar el registro de una venta. Los reportes muestran cómo se distribuyen los ingresos y las unidades vendidas entre las categorías de la tienda.

**Asignatura** — Fundamentos de Sistemas Web

**Autor** — Erick Saint Cotera Becerra

La Unidad 1 estableció la estructura HTML de las seis páginas. En la Unidad 2 se añadió una presentación adaptable con CSS, siguiendo el enfoque **Mobile First** en el mismo [repositorio de GitHub](https://github.com/CoteraErick/sistema-web-dali).

## Cómo abrir el sitio

1. Abre la carpeta del proyecto en Visual Studio Code.
2. Abre [index.html](index.html) en tu navegador. También puedes usar la opción **Open with Live Server** si tienes instalada la extensión.
3. Selecciona **Ver catálogo** o usa el menú para recorrer las seis páginas.

El sitio funciona con HTML y CSS. Las imágenes, los iconos y las hojas de estilos se incluyen en el repositorio.

## Páginas y funciones

| Página | Qué puedes hacer |
| --- | --- |
| [Inicio](index.html) | Ir al catálogo y acceder a Inventario, Ventas y Reportes desde las tarjetas. |
| [Nosotros](pages/nosotros.html) | Conocer la tienda, las dificultades del registro manual y las tareas del administrador y del empleado. |
| [Productos](pages/productos.html) | Abrir las categorías de alimentos, bebidas y limpieza e higiene para consultar imágenes, códigos, existencias y precios en dólares. |
| [Inventario](pages/inventario.html) | Revisar las existencias, localizar productos con 10 unidades o menos y practicar el registro de un producto. |
| [Ventas](pages/ventas.html) | Seleccionar un producto, consultar su precio de referencia, escribir el total y revisar un comprobante de ejemplo. |
| [Reportes](pages/reportes.html) | Alternar el gráfico entre ingresos y unidades y consultar el detalle de las ventas. |

### Ejemplo de uso

En **Ventas**, selecciona el arroz de 1 lb con código `P001`. El precio de referencia es $0.85. Para simular la venta de dos unidades, escribe `2` en cantidad, `0.85` en precio y `1.70` en total. Puedes borrar los datos con **Limpiar formulario**.

**Alcance del prototipo.** Los formularios son de práctica. El usuario calcula el importe y lo ingresa manualmente. Los formularios no guardan registros ni actualizan el inventario. Las existencias, el comprobante y los reportes contienen ejemplos fijos. El sitio no está conectado a una base de datos.

## Diseño Mobile First

La hoja [general.css](styles/general.css) define los colores, la tipografía, el menú y el pie de página. Cada página carga después su propia hoja en [styles](styles/). Flexbox distribuye los enlaces y CSS Grid organiza las tarjetas, los formularios y los reportes.

| Ancho de la ventana | Distribución |
| --- | --- |
| Menos de 768 px | Los enlaces del menú y las tarjetas de Inicio se distribuyen en dos columnas. El formulario de inventario usa una columna. |
| Desde 768 px | El menú aprovecha una fila cuando hay espacio. Inicio muestra cuatro tarjetas por fila y Ventas coloca el comprobante junto al formulario. |
| Desde 1024 px | El logotipo comparte la fila con el menú. Inventario coloca la tabla junto al formulario y Reportes agrupa el título con los indicadores. |

Las reglas de `@media` con `min-width` amplían el diseño base a medida que crece el ancho disponible. El contenido principal se centra con un ancho máximo de 1200 px.

### Identidad visual

| Color | Código | Uso |
| --- | --- | --- |
| Negro azulado | `#0C1A22` | Encabezado, pie de página y texto principal |
| Sombra natural | `#906B53` | Bordes y detalles de separación |
| Caqui | `#C0B399` | Divisiones, contornos y texto secundario sobre fondos oscuros |
| Blanco antiguo | `#F3EFDE` | Fondo general y texto sobre fondos oscuros |
| Café expreso | `#523523` | Títulos, botones y enlaces |

## Accesibilidad y comprobaciones

El menú identifica la página actual con `aria-current="page"`. Los campos tienen etiquetas asociadas, las tablas usan encabezados con `scope` y los enlaces muestran un contorno al recibir el foco mediante el teclado.

| Comprobación | Procedimiento | Resultado esperado |
| --- | --- | --- |
| Adaptación | Probar las seis páginas a 375, 767, 768, 1023, 1024 y 1366 px. | El contenido se mantiene legible y la página evita desplazamiento horizontal innecesario. |
| Teclado | Recorrer el menú con Tab y Mayús + Tab. Activar Productos con Enter. | El foco se distingue y el enlace abre el catálogo. |
| Inventario | Pulsar el aviso de existencias bajas. | Se localiza el papel higiénico con código `P009` y 8 unidades. |
| Reportes | Alternar entre **Ingresos** y **Unidades**. | El gráfico cambia de valores y conserva los totales de ejemplo de $5.00 y 6 unidades. |

## Organización del repositorio

| Ruta | Contenido |
| --- | --- |
| [index.html](index.html) | Página principal |
| [pages/](pages/) | Cinco páginas internas en HTML |
| [styles/](styles/) | Una hoja CSS general y seis hojas específicas |
| [imagen/logo/](imagen/logo/) | Logotipo de la tienda |
| [imagen/iconos/](imagen/iconos/) | Iconos de navegación y accesos rápidos |
| [imagen/productos/](imagen/productos/) | Fotografías del catálogo |

### Ramas de Git

| Rama | Propósito |
| --- | --- |
| `feature-erick` | Desarrollar y registrar los cambios individuales de Erick. |
| `desarrollo` | Integrar los cambios de las funcionalidades. |
| `pruebas` | Revisar la navegación, los formularios y la adaptación a diferentes pantallas. |
| `main` | Mantener la versión estable del sitio. |

Para los próximos cambios, el flujo propuesto es **feature-erick → desarrollo → pruebas → main**. Cada contribución se registra con un commit que describe el cambio realizado.

