# HelperMMO

Gestor de rutas y guías personalizadas con overlay flotante interactivo para **PokeMMO** en Android y PC (Windows).
Custom route and guide manager with an interactive floating overlay for **PokeMMO** on Android and PC (Windows).

---

## Español

### Estado de las plataformas

* **Android (Estable):** La versión móvil ya es bastante estable y es la opción recomendada para crear, editar y organizar rutas o guías cómodamente.
* **PC / Windows (Disponible - En pruebas):** Ya existe versión para escritorio compatible con los mismos archivos JSON. Es funcional, pero al ser más reciente **puede presentar fallos** o detalles visuales según la configuración de pantalla.
* **macOS / iOS / Linux:** Actualmente no cuentan con versión oficial.

### Funciones principales

* **Rutas y guías personalizadas:** Crea o edita cualquier tipo de recorrido (gimnasios, Liga/E4, farmeo, etc.) con pasos, Pokémon/leads, regiones, notas, alertas de curación/movimientos secundarios y pasos extras/opcionales.
* **Ramificación y anidación interactiva:** Navega por guías dinámicas con botones de selección, menús desplegables (`☰`) y sub-ramas anidadas directamente desde el overlay.
* **Importar y exportar:** Guarda y comparte tus archivos en JSON compatibles entre Android y PC.
* **Menú final:** Al terminar un tramo muestra **Reiniciar ruta** y **Cerrar programa**, y habilita **Hacer extras** solo si hay pasos extras disponibles.
* **Temas e idioma:** Compatible con **Español** e **Inglés**, opacidad ajustable, ventana redimensionable y temas del **Dispositivo**, **Oscuro**, **Claro** y **Dorado**.

* **Imágenes en los textos:** Escribe `[img:https://...]` en títulos, notas, avisos u opciones. Formatos PNG, JPEG, WebP, GIF (imagen fija) y BMP, hasta 2 MB y 2048 × 2048 píxeles. PNG y WebP conservan la transparencia.
* **Enlace por ruta:** Añade un enlace (por ejemplo, una guía o video); antes de abrirlo se muestra la dirección de destino.

### Instalación

* **Android (6.0 o superior):** Descarga el `.apk` desde **Releases**, permite la instalación desde esa fuente y concede el permiso para mostrar sobre otras apps.
* **Windows:** Descarga el `.exe` desde **Releases** y ábrelo. No está firmado, así que SmartScreen puede avisar: **Más información → Ejecutar de todas formas**. Hazlo solo con archivos descargados de este repositorio.

### Pasar rutas entre móvil y PC

1. Exporta la ruta a un archivo `.json`.
2. Cópialo al otro equipo (cable, Drive, Discord, etc.).
3. Impórtalo. Cada importación crea una copia nueva; las imágenes necesitan internet la primera vez.

### Funciones exclusivas de PC

* **Atajos de teclado globales (Global Hotkeys):** Controla **Siguiente paso**, **Paso anterior** y **Minimizar/expandir** la burbuja sin quitarle el foco a la ventana del juego.
* **Menú de opciones con clic derecho:** En Android se accede a este menú manteniendo presionada la burbuja, mientras que en PC se abre con **clic derecho** para mostrar **Minimizar**, **Reiniciar pasos**, **Cambiar ruta** y **Cerrar app**, y se regresa con **Volver**.

### Código fuente y colaboraciones

* **Proyecto de código cerrado:** Este repositorio funciona únicamente como canal oficial de distribución y descargas (en la sección **Releases**). El código fuente no es público.
* **¿Quieres colaborar o portear la app?** Si eres desarrollador y te interesa ayudar a mejorar el proyecto, añadir funciones o portearlo a **macOS, iOS o Linux**, contáctame directamente a través de Discord o mis redes.

### Comunidad y Créditos

* **Discord de rutas:** https://discord.com/invite/FXAaMeuGS2
* **Creado por Kennrykake:** https://linktr.ee/Kennrykake

### Términos de uso y privacidad

* **No afiliación:** HelperMMO es un proyecto independiente para **PokeMMO** creado por Kennrykake. No tiene relación oficial, patrocinio ni respaldo de PokeMMO ni de los dueños de sus marcas.
* **Uso permitido:** Úsalo como apoyo personal al jugar. No le des usos ilegales ni distribuyas versiones modificadas como oficiales sin permiso.
* **Rutas de terceros:** Cada usuario es responsable de los archivos JSON de rutas o guías que cree, importe o comparta.
* **Privacidad:** Tus ajustes y rutas se guardan de forma local en tu dispositivo, sin recolección oculta de datos ni envío de tus datos a servidores externos. Si una ruta incluye imágenes, la app las descarga desde su enlace y las guarda en tu dispositivo; el servidor de la imagen puede ver tu dirección IP. Los enlaces externos (como Discord o Linktree) se rigen por sus propias políticas.
* **Responsabilidad:** La app se ofrece tal cual está, sin garantías de funcionamiento sin fallos ni continuidad. Puede cambiar o detenerse en cualquier momento, y el autor no se responsabiliza por errores en rutas, cambios del juego, avisos del sistema al instalar el APK o ejecutar el programa, ni el uso que cada jugador le dé en su cuenta.

---

## English

Custom route and guide manager with an interactive floating overlay for **PokeMMO** on Android and PC (Windows).

### Platform Status

* **Android (Stable):** The mobile version is fairly stable and is the recommended option for creating, editing, and organizing routes or guides comfortably.
* **PC / Windows (Available - Testing):** A desktop version is now available and compatible with the same JSON files. It is functional, though as a newer build **it may still have bugs** or minor display issues depending on your screen setup.
* **macOS / iOS / Linux:** Not currently supported.

### Key Features

* **Custom Routes & Guides:** Create or edit any kind of walkthrough (gyms, Elite Four/League, farming, etc.) with steps, Pokémon/leads, regions, notes, healing/secondary move alerts, and extra/optional steps.
* **Interactive Branching & Nesting:** Navigate dynamic guides with selection buttons, nested selection menus (`☰`), and sub-branches directly from the overlay.
* **Import & Export:** Save and share JSON files compatible across Android and PC.
* **End Menu:** When finishing a section, it shows **Restart route** and **Close app**, and enables **Do extras** only when extra steps are available.
* **Themes & Language:** Supports **Spanish** and **English**, adjustable opacity, resizable window, and **Device**, **Dark**, **Light**, and **Gold** themes.

* **Images in text:** Write `[img:https://...]` in titles, notes, alerts or options. PNG, JPEG, WebP, GIF (still image) and BMP, up to 2 MB and 2048 × 2048 pixels. PNG and WebP keep their transparency.
* **Route link:** Add a link (for example, a guide or video); the destination address is shown before it opens.

### Installation

* **Android (6.0 or later):** Download the `.apk` from **Releases**, allow installation from that source, and grant the permission to display over other apps.
* **Windows:** Download the `.exe` from **Releases** and open it. It is not signed, so SmartScreen may warn you: **More info → Run anyway**. Only do this with files downloaded from this repository.

### Moving routes between phone and PC

1. Export the route to a `.json` file.
2. Copy it to the other device (cable, Drive, Discord, etc.).
3. Import it. Each import creates a new copy; images need internet the first time.

### PC Exclusive Features

* **Global Hotkeys:** Trigger **Next step**, **Previous step**, and **Minimize/expand** the bubble without stealing focus from the game window.
* **Right-Click Options Menu:** On Android this menu is opened by long-pressing the floating bubble, whereas on PC you **right-click** to open **Minimize**, **Reset steps**, **Change route**, and **Close app**, and go back with **Back**.

### Source Code & Collaboration

* **Closed-Source Project:** This repository serves strictly as the official distribution and download hub (under the **Releases** section). The source code is not public.
* **Want to contribute or port the app?** If you are a developer interested in helping improve the project, building additional features, or porting it to **macOS, iOS, or Linux**, feel free to reach out to me via Discord or my socials.

### Community & Credits

* **Routes Discord:** https://discord.com/invite/FXAaMeuGS2
* **Created by Kennrykake:** https://linktr.ee/Kennrykake

### Terms of Use & Privacy

* **Non-Affiliation:** HelperMMO is an independent helper project for **PokeMMO** created by Kennrykake. It is not officially affiliated with, sponsored by, or endorsed by PokeMMO or its trademark owners.
* **Permitted Use:** Use it as a personal reference while playing. Do not use it for unlawful purposes or distribute modified builds as official releases without permission.
* **Third-Party Routes:** Each user is responsible for the JSON route or guide files they create, import, or share.
* **Privacy:** Your settings and routes are stored locally on your device, with no hidden data collection and no uploads of your data to external servers. If a route includes images, the app downloads them from their link and stores them on your device; the image server may see your IP address. External links (such as Discord or Linktree) follow their own policies.
* **Liability:** The app is provided as-is, with no guarantees of bug-free operation or ongoing availability. Features may change or stop at any time, and the author is not liable for route mistakes, game updates, OS installation or security warnings, or how each player uses the app on their account.
