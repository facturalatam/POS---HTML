# POS Facturalatam · Taller API DIAN 2027 · Clase 1

Este es el punto de venta (POS) que construimos en la Clase 1. Está hecho con HTML, Tailwind por CDN y JavaScript simple, y envía la factura al API DIAN Enterprise.

- **Diseño de referencia:** "Restaurant POS System · Reservation Management SaaS Platform" en Dribbble (dribbble.com/shots/26298092). Lo usamos solo como inspiración; el crédito del diseño es de su autor.
- **Código:** lo generamos con Claude y lo ajustamos en clase.

## Archivos

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | La pantalla: menú lateral, productos, pedido y los modales de cobro, resultado y configuración |
| `app.js` | La lógica: carrito, totales con IVA, cobro, JSON de la factura y la petición al API |

## Cómo abrirlo

1. Clona el repositorio o descarga el ZIP y descomprímelo.
2. Abre `index.html` en el navegador con doble clic, o con la extensión **Live Server** de VS Code.
3. Entra en **Configuración del API** (menú lateral) y llena estos campos:
   - **URL del API:** la de tu instalación, por ejemplo `https://api.midominio.com`
   - **Token de la empresa:** el `api_token` que te devolvió `POST /api/ubl2.1/config/{nit}/{dv}`
   - **NIT del emisor:** se usa para armar los enlaces de descarga del PDF y del XML
   - **TestSetId:** el id del set de pruebas que te dio la DIAN. Si lo dejas vacío, se usa el envío directo `POST /invoice`
   - **Prefijo, resolución y siguiente número:** vienen con los valores de la resolución de pruebas de habilitación (`SETP`, `18760000001`, `990000001`)
   - **Enviar correo al cliente:** `No` por defecto
4. Elige el cliente en el panel del pedido (**Consumidor final** o **Cliente Demo SAS**), agrega productos, presiona **Cobrar** y luego **Completar pago y facturar**.
5. En la ventana de resultado verás el CUFE, el QR y los enlaces al PDF y al XML. Si usaste el set de pruebas, verás también el `ZipKey` y el botón **Consultar estado en la DIAN**. Abre **JSON enviado** y **Respuesta del API** para ver exactamente qué viajó.

La configuración se guarda en el `localStorage` del navegador.

## Endpoints que usa

| Acción | Endpoint |
| --- | --- |
| Factura al set de pruebas (asíncrono) | `POST /api/ubl2.1/invoice/{testSetId}` |
| Factura directa (síncrono) | `POST /api/ubl2.1/invoice` |
| Estado del set de pruebas | `POST /api/ubl2.1/status/zip/{zipKey}` |

Todas las peticiones llevan estos headers:

```
Authorization: Bearer <token de la empresa>
Content-Type: application/json
Accept: application/json
```

## CORS: solo para esta demostración

Como el navegador llama directo al API, el servidor del API tiene que permitir CORS. **Ábrelo solo mientras haces la prueba y ciérralo al terminar.**

Laravel, en `config/cors.php`:

```php
'paths' => ['api/*'],
'allowed_origins' => ['*'],
'allowed_methods' => ['*'],
'allowed_headers' => ['*'],
```

Después ejecuta `php artisan config:clear`.

O en Apache, en el `.htaccess` (necesita `mod_headers`):

```apache
Header always set Access-Control-Allow-Origin "*"
Header always set Access-Control-Allow-Methods "POST, OPTIONS"
Header always set Access-Control-Allow-Headers "Authorization, Content-Type, Accept"
```

En Apache, `Authorization` va escrito: el comodín `*` no lo cubre y el navegador bloquea la petición.

> **No lo dejes así.** Con CORS abierto y el token dentro del HTML, cualquiera que abra la página puede ver el token y facturar a nombre de tu cliente.

## En producción: el token va en tu servidor

Crea un archivo pequeño en tu backend, por ejemplo `facturar.php`, que guarde el token y reenvíe la petición:

```php
<?php // facturar.php
$url = 'https://tu-api.com/api/ubl2.1/invoice';
$ch = curl_init($url);
curl_setopt_array($ch, [
  CURLOPT_POST => true,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    'Authorization: Bearer ' . getenv('API_TOKEN'),
    'Content-Type: application/json',
    'Accept: application/json'],
  CURLOPT_POSTFIELDS => file_get_contents('php://input')
]);
$respuesta = curl_exec($ch);
http_response_code(curl_getinfo($ch, CURLINFO_HTTP_CODE));
header('Content-Type: application/json');
echo $respuesta;
```

El `http_response_code` reenvía el código HTTP del API. Sin él, el POS recibiría siempre 200 y subiría el consecutivo aunque la factura falle.

Luego, en `app.js`, cambia la función `llamarApi` para que haga `fetch('/facturar.php', …)` sin el header `Authorization`, y vuelve a cerrar CORS en el API. Este ejemplo solo cubre `POST /invoice`; si usas el set de pruebas o la consulta de estado, crea un archivo igual para cada endpoint.

## Qué revisar antes de usarlo con datos reales

- Los `*_id` del cliente (tipo de documento, organización, régimen, responsabilidad y municipio) son de las tablas del API. Confírmalos con la colección Postman del manual: https://manual.facturalatam.com
- Los precios del catálogo están **sin IVA**, y el POS suma IVA del 19 %. Si tus productos tienen otras tarifas o están exentos, ajusta `IVA` y `armarFactura()` en `app.js`.
- Los medios de pago usan los códigos de la DIAN: 10 efectivo, 49 tarjeta débito, 48 tarjeta crédito y 47 transferencia.
- El consecutivo se guarda en el navegador y sube en uno con cada factura exitosa. En un POS real, el consecutivo vive en tu base de datos o lo pides al API.

## Los prompts que usamos con Claude

Primer mensaje, junto con la captura del diseño:

> Usa este diseño como referencia y crea un punto de venta en un solo index.html con Tailwind por CDN. A la izquierda, categorías y una grilla de productos con buscador. A la derecha, el pedido con cantidades, subtotal, IVA 19 % y total, botones de medio de pago y un botón Facturar. JavaScript simple, sin frameworks.

Para iterar:

> Usa el azul #0047AB como color principal.

> Carga los productos desde un arreglo en JavaScript.

> Que el botón Facturar arme el JSON de factura del API DIAN (te pego el ejemplo del manual) y lo envíe con fetch a /api/ubl2.1/invoice/{testSetId} con el token Bearer. Muestra el CUFE, el QR y los enlaces al PDF y al XML.

---

Taller API DIAN 2027 · facturalatam.com
