# Portafolio Web y Proyecto Final — TSI (Sep/Dic 2026)

Aplicación web interactiva desarrollada como **Proyecto Final** para la asignatura **Tecnología y Servicios de Internet (TSI)**, construida con **HTML5, CSS3 y JavaScript** en un archivo único (`index.html`), con diseño adaptable (*responsive*) a computadoras de escritorio, tabletas y dispositivos móviles.

---

## Tabla de Contenidos

1. [Descripción General](#descripción-general)
2. [Integrantes del Equipo](#integrantes-del-equipo)
3. [Estructura del Sitio y Navegación](#estructura-del-sitio-y-navegación)
4. [Módulos y Funcionalidades](#módulos-y-funcionalidades)
   - [Inicio](#inicio)
   - [Integrantes](#integrantes)
   - [Proyectos — Submenú](#proyectos--submenú)
     - [Proyecto Final: Juego Número Secreto](#proyecto-final-juego-número-secreto)
     - [Proyectos Anteriores](#proyectos-anteriores)
   - [Experiencias](#experiencias)
   - [Blog — Submenú](#blog--submenú)
5. [Arquitectura Técnica y Estilos](#arquitectura-técnica-y-estilos)
6. [Estructura de Archivos Recomendada](#estructura-de-archivos-recomendada)
7. [Despliegue en GitHub y Vercel](#despliegue-en-github-y-vercel)

---

## Descripción General

Este proyecto reúne en una interfaz de estética oscura tipo terminal/código las secciones principales del trabajo final de **Tecnología y Servicios de Internet**:

* Presentación del propósito y alcance del sitio web.
* Información detallada de cada integrante del equipo y su matrícula.
* Acceso centralizado a los blogs de los integrantes mediante un menú desplegable.
* Navegación por submenú hacia el **Proyecto Final (Juego interactivo)** y los **Proyectos Anteriores**.
* Relato individual de la experiencia de cada miembro durante el desarrollo del proyecto.

---

## Integrantes del Equipo

| Nombre Completo | Matrícula | Rol / Aporte en el Proyecto |
| :--- | :--- | :--- |
| **Juan Ernesto Pilier Rijo** | `10-MISN-2-012` | Animaciones CSS/SVG, personaje *hacker* interactivo y sus estados dinámicos, movimientos de paneles y pie de página |
| **Ivor Junior Bird Milford** | `20-SISN-2-015` | Diseño visual, contrastes, presentación de contenidos, escalado del área del juego y organización de fichas |
| **Juan Emmanuel King Quezada** | `18-EIST-2-014` | Estructura base del documento, navegación entre secciones y lógica completa del juego *Número Secreto* |

---

## Estructura del Sitio y Navegación

La barra superior fija (`position: sticky`) organiza la navegación en cinco elementos principales, dos de los cuales despliegan submenús interactivos al hacer clic:

* **Inicio:** Muestra el propósito general del portafolio, por qué fue creado y para qué fue creado.
* **Integrantes:** Abre la vista de perfiles del equipo con botones **Sobre Mí** que despliegan o contraen el panel de detalle de cada integrante.
* **Proyectos ▾ (Submenú):**
  * **Proyecto Final (Juego):** Cambia a la sección del juego *Número Secreto*.
  * **Proyectos Anteriores:** Cambia a la sección de proyectos previos registrados por integrante.
* **Experiencias:** Muestra los botones de cada integrante para consultar su experiencia de trabajo en el proyecto.
* **Blog ▾ (Submenú):** Enlaces externos (`target="_blank"`) hacia los blogs individuales de los tres integrantes.

---

## Módulos y Funcionalidades

### Inicio
* Tarjeta principal con línea de escaneo superior animada y efecto de pulso sutil en el borde.
* Cuadrícula de dos columnas que explica el **porqué** y el **para qué** del sitio web dentro del curso TSI.

### Integrantes
* Tres tarjetas selectoras correspondientes a cada miembro del equipo.
* Al pulsar **Sobre Mí**, se renderiza dinámicamente un panel con:
  * Fotografía del integrante con sistema de rutas candidatas (`onerror`) para intentar distintas rutas/extensiones de imagen de forma automática.
  * Nombre completo y matrícula institucional.
  * Reseña personal/académica o profesional de cada integrante.
* El acceso a los blogs no se muestra dentro de la tarjeta de integrante, sino exclusivamente desde el menú **Blog** en la barra superior.

### Proyectos — Submenú

#### Proyecto Final: Juego Número Secreto
* **Pantalla de introducción y reglas:** Explica el objetivo del juego, el rango permitido (`1` al `10`), los `3` intentos disponibles, las pistas dinámicas y el bloqueo del botón **Nueva partida** hasta que concluya la ronda.
* **Escena animada con SVG:** Incluye un personaje *hacker* junto a un monitor que
