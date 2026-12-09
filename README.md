# Portafolio Web y Proyecto Final — TSI (Sep/Dic 2026)

Proyecto final de la asignatura **Tecnología y Servicios de Internet (TSI)** desarrollado con **HTML5, CSS3 y JavaScript puro (Vanilla JS)**. Integra un portafolio personal de los integrantes del equipo y el juego interactivo **«Número Secreto»**.

## Enlaces del Proyecto

* **Sitio en producción (Vercel):** https://portafolio-tsi-2026.vercel.app
* **Repositorio en GitHub:** https://github.com/JuanPilier/Portafolio-TSI-2026.git

## Integrantes del Equipo

* **Juan Ernesto Pilier Rijo** — Matrícula: `10-MISN-2-012`
* **Ivor Junior Bird Milford** — Matrícula: `20-SISN-2-015`
* **Juan Emmanuel King Quezada** — Matrícula: `18-EIST-2-014`

## Estructura y Características del Portafolio

* **Navegación superior:** Acceso a **Inicio**, acceso directo a cada integrante por su nombre y menú desplegable de **Proyectos** (*Proyecto Final (Juego)* y *Proyectos Anteriores*).
* **Perfil individual por integrante:** Muestra fotografía (con rutas alternativas de respaldo), matrícula, reseña o trayectoria y tres botones interactivos (**Experiencia**, **Blog** y **Proyectos**) para desplegar u ocultar su información.
* **Diseño responsivo y animaciones CSS:** Interfaz adaptable a distintos tamaños de pantalla con animaciones (`@keyframes`) en secciones, paneles y pie de página, además de texto justificado en las descripciones y reseñas.

## Juego «Número Secreto»

El juego consiste en adivinar un número entero secreto del **1 al 10** con un máximo de **3 intentos** por partida.

### Reglas principales
* Genera un número entero aleatorio entre `1` y `10` al iniciar o reiniciar cada partida.
* Dispone de `3` intentos por ronda.
* Valida que se ingrese un número dentro del rango permitido (`1` a `10`).
* Muestra pistas indicando si el número secreto es mayor o menor tras un fallo.
* Bloquea el campo y el botón de adivinar al ganar o perder, habilitando **Nueva partida**.

### Extras implementados
* **Aviso de número repetido:** Evita gastar un intento si se vuelve a ingresar un número ya usado en la partida actual (`numerosUsados`), mostrando el mensaje correspondiente.
* **Marcador de partidas:** Contadores de **Partidas jugadas**, **Ganadas** y **Perdidas**.
* **Personaje hacker animado (SVG + CSS):** Reacciona al preparar el código, al entristecerse si el jugador gana o al celebrar si el jugador pierde.
* **Música de fondo con Web Audio API:** Sintetizador en tiempo real con botón de encendido/apagado (**Música: ON / OFF**) sin archivos de audio externos.

## Reparto de Aportes

* **Juan Ernesto Pilier Rijo:** Animaciones CSS/SVG, personaje hacker y sus reacciones en el juego, audio con Web Audio API y proyectos anteriores.
* **Ivor Junior Bird Milford:** Diseño visual, contrastes, presentación de contenido, escalado del área del juego y organización de datos, matrículas, fotos, blogs y experiencias.
* **Juan Emmanuel King Quezada:** Estructura general del archivo, navegación entre secciones y lógica principal del juego *Número Secreto*.
