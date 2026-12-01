# Calendario de Adviento Saludable

Web estática de 24 días, hecha con HTML, CSS y JavaScript. No necesita servidor, dependencias ni base de datos.

## Probar en local
Abre `index.html` con tu navegador. El progreso se guarda en el almacenamiento local de ese navegador.

## Publicar gratis con GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `calendario-adviento-saludable`.
2. Sube `index.html` a la raíz del repositorio.
3. Entra en **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
6. Espera a que GitHub publique la web. La URL aparecerá en esa misma sección.

## Personalización
Los 24 contenidos están en el array `activities` dentro de `index.html`. Cada elemento contiene categoría, título, descripción y consejo.
Los colores y estilos están en el bloque `<style>`.

## Nota sobre el calendario
Las casillas se desbloquean por fecha del dispositivo durante diciembre de 2026. Fuera de diciembre de 2026, las casillas aparecen bloqueadas para que el calendario no se abra antes de la campaña.
El progreso se guarda por navegador y dispositivo mediante `localStorage`; no se sincroniza entre dispositivos.
