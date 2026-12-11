# YouDesignVR

Prototipo web para diseñar tiendas y hoteles en 3D y recorrerlos con gafas de realidad virtual.

Funciona en el navegador, sin instalar nada. Todo el código está en `index.html` (Three.js + WebXR).

## Qué hace
1. **Dibujar plano:** esquinas, medidas exactas de cada pared, puertas y ventanas con distancias e imán.
2. **Amueblar:** mover y girar muebles, guías de alineación, espacio de uso delante de cada mueble y aviso si no se llega desde la puerta.
3. **Caminar:** recorrido a la altura de los ojos, de día o de noche.
4. **Entrar en VR:** con unas gafas compatibles (Meta Quest 3). Stick izquierdo para caminar, stick derecho para girar.

## Probar la VR sin gafas
En Chrome, instala la extensión **Immersive Web Emulator** de Meta, abre la web, abre las herramientas de desarrollador (Cmd+Opción+I) y usa la pestaña "WebXR". Aparecerá el botón "Entrar en VR".

## Pasos siguientes
- Edición en vivo desde una tablet mientras el cliente está en las gafas.
- Muebles reales en 3D (glTF) del catálogo del cliente.
- Importar planos desde un escaneo del móvil (magicplan / RoomPlan).
