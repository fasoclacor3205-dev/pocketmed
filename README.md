# PocketMed

Tienda de demostración en español, adaptada a móviles y escritorio. Incluye 14 productos con imágenes de referencia, precios de ejemplo, categorías, buscador, ficha de productos, carrito y modo de administración local.

## Desarrollo local
Desde la raíz:
```sh
python3 -m http.server 8000 --directory public
```
Abre http://localhost:8000.

## Vercel
Importar el repositorio en Vercel, seleccionar Other y publicar el directorio public. La configuración está en vercel.json.

## Estado y próximos pasos
La primera versión es una demostración de catálogo, sin ventas reales: los precios son referenciales, los cambios del panel de administración se conservan únicamente en el navegador, los perfiles sociales aún no tienen enlaces oficiales y la simulación de compra no toma datos personales ni cobra. Antes del lanzamiento comercial se requiere almacenamiento compartido, autenticación administrativa real, enlaces de contacto y pasarela de pago o pedidos por un canal confirmado, política de privacidad y términos de venta.
