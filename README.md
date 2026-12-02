# MaquiPro · Control natural de operaciones

Módulo **Contratistas** de la web MaquiPro con interfaces naturales de usuario: el contratista registra acciones simuladas con la **voz**, con **gestos de la mano** o con **botones**, sin soltar lo que tiene entre manos.

**Autor:** Alfonso Bercedo Núñez · DAM2 · Desarrollo de Interfaces
**Demo:** https://strong-sorbet-97379c.netlify.app/contratistas.html

> Todas las acciones son simuladas. El módulo no controla maquinaria, puertas ni sistemas de seguridad reales.

## Funcionalidades

| Modalidad | Tecnología | Qué hace |
| --- | --- | --- |
| Voz | Web Speech API (`es-ES`) | Reconoce 6 comandos: abrir/cerrar puerta, iniciar carga, pausar operación, detener máquina y confirmar tarea |
| Gestos | MediaPipe Hand Landmarker | Reconoce 6 gestos: deslizar en ambos sentidos, mano abierta, puño, pulgar arriba y manos juntas |
| Botones | HTML | Alternativa manual siempre disponible |
| Visor 3D | Three.js | Excavadora con rotar, acercar, alejar y restablecer vista |

Las tres modalidades llaman a la misma función, `executeAction(acción, origen)`, que registra la tarea con su origen y su hora y muestra el resultado.

## Cómo ejecutarlo

1. Abre la carpeta en Visual Studio Code.
2. Abre `index.html` con **Live Server**. Con doble clic (`file://`) la cámara no funciona.
3. Usa Chrome, Edge o Safari, entra en **Contratistas** y concede los permisos.

Para usar la cámara y el micrófono desde el móvil, la web tiene que estar publicada con HTTPS (por ejemplo, en Netlify o GitHub Pages).

## Privacidad

- La cámara y el micrófono solo se piden al pulsar sus botones.
- El vídeo se analiza en el navegador: no se guarda ni se envía a ningún servidor.
- El reconocimiento de voz depende del navegador y puede usar servicios externos.
- La cámara y el micrófono se apagan al detenerlos, al cambiar de modo o al salir de la página.

## Archivos

```
index.html          Página principal
contratistas.html   Módulo Contratistas
styles.css          Estilos (diseño entregado, sin cambios)
app.js              Lógica de voz, gestos, cámara, tareas y visor 3D
assets/             Imágenes
```
