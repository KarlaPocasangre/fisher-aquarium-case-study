# Fisher Aquarium and Pet Shop

[English](README.md) · **Español**

Plataforma de comercio electrónico para una tienda física de mascotas en El Salvador: sitio web, panel administrativo, app Android y la API que los une. Fui **líder técnico full-stack** de un equipo de cinco personas. Lo hicimos para un cliente real entre julio y diciembre de 2026, dentro de la materia Implantación de Sistemas de la Universidad de Sonsonate.

`Next.js 16` · `React 19` · `NestJS 12` · `PostgreSQL` · `Prisma 7` · `Kotlin + Jetpack Compose` · `Playwright`

> **Estado: piloto.** El cliente lo aceptó en noviembre de 2026. Al 23 de diciembre de 2026, la tienda en línea está en mantenimiento: no ha abierto al público y no recibe pedidos. El código es privado; este repositorio es el caso de estudio. [Ver el resumen técnico (PDF, 6 páginas)](docs/pdf/fisher-aquarium-es.pdf).

![Página de inicio de la tienda](assets/screenshots/home.png)

## Presentación

| Catálogo | Compra |
|---|---|
| ![Catálogo con filtros por mascota, categoría y marca](assets/screenshots/catalog.png) | ![Compra en una página con tarjeta, transferencia y Nequi](assets/screenshots/checkout.png) |
| Filtros por mascota, categoría y marca | Una página y tres formas de pago; el precio final lo fija el servidor |
| **Verificación de pagos** | **Pedidos** |
| ![Cola de transferencias por verificar](assets/screenshots/admin-payments.png) | ![Lista de pedidos con su estado](assets/screenshots/admin-orders.png) |
| El personal aprueba transferencias desde una cola, con atajos de teclado | Búsqueda, filtros y exportación a CSV |

**App Android**

![App Android: bienvenida, catálogo, ficha de producto y carrito](assets/screenshots/android-store.png)

<details>
<summary>Más: pedidos y adopción en Android, ficha de producto, reportes de ventas y web móvil</summary>

![App Android: pago, pedido confirmado, seguimiento y adopción de mascotas](assets/screenshots/android-orders.png)
![Ficha de producto con opciones de tamaño](assets/screenshots/product.png)
![Reportes de ventas por período y método de pago](assets/screenshots/admin-reports.png)
![Inicio, catálogo y ficha de producto en un teléfono](assets/screenshots/mobile-web.png)

</details>

<sub>Todos los pedidos, personas y cifras que se muestran son ficticios.</sub>

## Resumen del proyecto

- **Objetivo:** que una tienda local venda en línea y gestione catálogo, pedidos, pagos y solicitudes de servicio en un solo lugar.
- **Alcance:** 69 páginas, 149 manejadores HTTP, 39 modelos de datos y una app Android nativa, todos sobre una misma API.
- **Mi rol:** arquitectura, API, pagos, seguridad y entrega, además de la mayor parte del sitio.

## Problema y solución

| Problema | Solución |
|---|---|
| Dos clientes compran la última unidad | El stock se reserva con una escritura condicionada, en la transacción que crea el pedido |
| Los clientes pagan con tarjeta, transferencia o Nequi | Webhook firmado para la tarjeta; cola de revisión humana para lo demás |
| Vender animales vivos en línea es ilegal | Las mascotas no tienen precio ni stock en la base, así que la venta no puede registrarse |
| Conexiones móviles inestables | Carrito optimista con reintentos en orden; perder una respuesta no cierra la sesión |

## Arquitectura técnica

![El sitio y la app Android usan la API de NestJS, que se apoya en PostgreSQL y servicios externos](assets/diagrams/01-contexto-es.svg)

| Capa | Tecnología |
|---|---|
| Sitio y panel | Next.js 16, React 19, TypeScript, Tailwind 4, en Vercel |
| API | NestJS 12, Prisma 7, Docker en Railway |
| Datos | PostgreSQL 18, también para el outbox de correos y las claves de idempotencia |
| Android | Kotlin, Jetpack Compose, Hilt, Retrofit |
| Integraciones | Wompi (tarjetas), Cloudflare R2, Firebase, Resend, Google Sign-In, Sentry |

Los tipos del sitio se generan de un contrato OpenAPI 3.1: un cambio incompatible rompe la compilación.

## Funcionalidades clave

- **Una compra que no confía en el cliente.** La API recalcula precio, stock y envío. Si algo cambió, responde 409 con una cotización nueva para que el cliente decida.
- **Pagos con tarjeta verificados.** De cada webhook se comprueba la firma, se vuelve a consultar el pago en la pasarela y se compara con el total del pedido.
- **Una máquina de estados para los pedidos.** La API envía los siguientes pasos permitidos y el panel solo muestra botones que funcionarán. [Ver el diagrama](assets/diagrams/06-estados-es.svg).
- **Correos que sobreviven a un envío fallido.** Los avisos se guardan con el cambio de estado y se reintentan; cada pedido recibe solo los que siguen siendo útiles.
- **Seguridad del personal.** Segundo factor obligatorio, sesiones de duración fija, roles y bitácora.

## Decisiones técnicas

| Decisión | Alternativa | Por qué | Costo |
|---|---|---|---|
| Monolito modular | Separar en servicios | El pedido, su stock y el carrito caben en una transacción | Todo escala y se despliega junto |
| PostgreSQL para outbox e idempotencia | Redis o una cola | Menos infraestructura para una tienda pequeña | Supone una sola instancia de la API |
| Llamar a la pasarela fuera de la transacción | Llamarla dentro | Un tercero lento no ocupa una conexión a la base | Si falla, hay que anular el pedido y devolver el stock |
| NestJS y Next.js | Laravel con Filament, Django | El equipo no tenía experiencia web en PHP ni Python | Más código del panel escrito a mano |

### Qué encontré al auditarlo

Audité el sistema en diciembre de 2026, después de que el cliente lo aceptara. Registré 25 puntos y reproduje 14 en una copia aislada, en condiciones más exigentes que el uso normal. Siete ya están corregidos y dos, corregidos en parte. Dos ejemplos:

| Prueba | Antes | Después |
|---|---|---|
| El mismo pedido enviado 5 veces a la vez | 5 pedidos | 1 pedido |
| 48 pedidos, la mitad con sus productos en orden inverso | 28 errores por interbloqueo | 0 errores |

Los puntos pendientes se gestionan en privado, y los que lo requieren deben resolverse antes de abrir. El [resumen técnico](docs/pdf/fisher-aquarium-es.pdf) explica ambas correcciones.

## Mis aportes

Dirigí el trabajo técnico y construí:

- **API:** modelo de datos, pedidos, stock, pagos, autenticación y correo.
- **Sitio y panel:** flujo de compra, sincronización del carrito, administración y pruebas.
- **Android:** sesión, catálogo, compra, notificaciones push y seguridad de la versión final.
- **Calidad:** integración continua, auditoría de concurrencia y esta documentación.

Con **Erick Martínez** (diseño visual de Android, búsqueda y reseñas), **Leslie Escobar** (rediseño del sitio y el panel), **Josué Flores** (validación de formularios) y **Mario Rodríguez** (equipo del proyecto).

## Resultados

- **2175 pruebas automatizadas** en el sitio y la API, todas en verde en el CI, más 174 funciones de prueba en la app Android.
- **117 de ellas usan un navegador real** contra la API y la base reales.
- **87 % de cobertura de sentencias** en el sitio. La de la API no se mide.
- **Aceptado por el cliente** con 14 criterios, en noviembre de 2026.

No hay cifras de tráfico ni de ventas porque la tienda no ha abierto, y no se han hecho pruebas de carga.

---

<sub>© 2026, los autores. Todos los derechos reservados. El nombre y las capturas se muestran con fines de portafolio. El logo es de demostración, no la marca real del negocio, y los datos de clientes y pedidos son ficticios.</sub>
