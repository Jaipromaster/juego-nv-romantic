# Una Aventura para Encontrarte ♥

## [▶ JUGAR AHORA](https://jaipromaster.github.io/juego-nv-romantic/)

Videojuego de plataformas 2D estilo retro NES (8 bits) optimizado para navegadores móviles (Android / Google Chrome) y PC.

## Cómo jugarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `una-aventura-para-encontrarte`).
2. Sube el archivo `index.html` (y opcionalmente este `README.md`).
3. Ve a **Settings → Pages** en tu repositorio.
4. En **Source**, selecciona la rama `main` y la carpeta `/ (root)`, luego haz clic en **Save**.
5. En unos segundos tendrás el enlace público listo para abrir y jugar desde cualquier celular o computadora.

## Características

- **5 niveles completos**: *El Bosque de los Recuerdos*, *El Valle de las Promesas*, *La Playa de los Suspiros*, *El Cielo de los Deseos* y *El Castillo donde te Espero*.
- **Niveles secretos** al terminar la historia con todas las cartas.
- **25 cartas románticas** (5 por nivel) con progreso guardado automáticamente en `localStorage` y álbum para volver a leerlas.
- **Optimizado para Android**: controles táctiles multitouch, modo horizontal obligatorio y audio chiptune con Web Audio API.
- **Compatible con PC**:
  - Mover: `A` / `D` o Flechas `←` / `→`
  - Correr: `Shift`
  - Saltar / Doble salto: `Espacio`, `W` o `↑`
  - Pausa: `P` o `Esc`

## Personalizar las cartas

Abre `index.html` y edita el arreglo `CARTAS_DATA` al inicio de la etiqueta `<script>` para escribir tus propios títulos y mensajes románticos.