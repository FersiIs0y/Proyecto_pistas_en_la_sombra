# Pistas en la sombra

Proyecto interactivo / XR de investigación y resolución de pistas en Unreal Engine, centrado en la recolección de evidencias en el escenario y su conexión visual en el tablero de investigación (`PizarraCorcho`).

## 1. Versión del motor y entorno

* **Motor:** Unreal Engine `[Completar versión exacta del GDD, ej. 5.x]`
* **Estilo visual / Post-procesado:** Cel-shading y control de contornos mediante `MI_Toon_PostProcess` y `Config/DefaultEngine.ini`
* **Entorno / Nivel de trabajo:** `Content/XRFramework/Levels/L_XRTemplate.umap` (`[Completar nivel principal o modo XR/VR/Escritorio según el GDD]`)
* **Control de versiones:** Git y GitHub (flujo por ramas y Pull Requests hacia `main`)

## 2. Dependencias

* **Motor y plugins:** Unreal Engine (`[Completar versión]`) y plugins habilitados en `Pistas_en_la_sombra.uproject` (`[XR / OpenXR / Enhanced Input / los que use el proyecto]`)
* **Assets y módulos principales en `Content/`:**
  * `Content/Mecanicas/Pizarra_Corcho/BP_PizarraCorcho.uasset` — Tablero de corcho para organizar y relacionar pistas
  * `Content/Mecanicas/Pizarra_Corcho/BP_HiloRojo.uasset` y `MI_HiloRojo.uasset` — Conexión visual con hilo rojo entre pistas
  * `Content/Mecanicas/Pistas/` — Pistas interactivas (incluyendo jeringa y frasco de pastillas)
  * `Content/Texturas/` y `Content/materiales/` — Texturas y materiales de pistas, carteles y elementos del escenario
  * `Content/XRFramework/Levels/L_XRTemplate.umap` — Escenario donde se ubican las pistas y se prueban las mecánicas
* **Herramientas para colaborar:** Git / Git Bash y editor de texto o gestor de repositorios

## 3. Instrucciones para abrir y ejecutar

1. **Clonar y actualizar el repositorio:**
   ```bash
   git clone [https://github.com/FersiIs0y/Proyecto_pistas_en_la_sombra.git](https://github.com/FersiIs0y/Proyecto_pistas_en_la_sombra.git)
   cd Proyecto_pistas_en_la_sombra
   git checkout main
   git pull origin main

   Erika Valentin Herrera: Mecánica de agarre, inspección y colocación de pistas en el tablero PizarraCorcho

Maria Teresa Arias Lopez: Estilo visual cel-shading, calibración de contornos y ajustes de post-procesado

Arlett Guadalupe Martinez Gabriel: Diseño de narrativa del caso, redacción de pistas, carteles y textos de investigación

Paola Hernandez Mendez: Iluminación ambiental, ambientación del escenario y pruebas de flujo/rendimiento en el nivel

Fernanda (FersiIs0y): Conexión con hilo rojo en la pizarra, nuevas pistas interactivas (jeringa y frasco de pastillas) y diseño del escenario


##GDD
https://unruly-yam-9bb.notion.site/GDD-Pistas-en-la-sombra-3f24b55a843b80b28826f909315512d3
