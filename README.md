# BrowserStudio — Portal Oficial (Est. 2026)

Portal web oficial de **BrowserStudio**, estudio independiente creado por un grupo de amigos ex-gamers desde 2007 dedicados a desarrollar videojuegos multijugador y arcade instantáneos para navegador.

## Estructura del Proyecto

```text
browser_studio/
├── index.html                      # Página principal (Home)
├── styles.css                      # Sistema de diseño y variables CSS
├── amplify.yml                     # Configuración de despliegue en AWS Amplify
├── README.md                       # Documentación del repositorio
└── assets/
    ├── browserstudio-isologo.svg   # Isologotipo oficial (Est. 2026)
    ├── browserstudio-wordmark.svg  # Wordmark horizontal (Est. 2026)
    └── favicon.svg                 # Favicon vectorial
```

## Juegos Publicados

- **FragStrike** (`https://playfragstrike.com/`) — Shooter multijugador en la Roma antigua para PC y móvil.

## Despliegue en AWS Amplify

1. Conecta este repositorio (`wlwzrd/browser_studio`) en la consola de **AWS Amplify**.
2. Amplify detectará automáticamente el archivo `amplify.yml` en la raíz.
3. (Opcional) Para enrutar futuros juegos alojados en repositorios separados bajo `/games/<nombre-del-juego>`, agrega en **Hosting → Rewrites and redirects** una regla de tipo `200 (Rewrite)`:
   - **Source:** `/games/<slug>/<*>`
   - **Target:** `https://<url-del-juego>/<*>`
   - **Type:** `200 (Rewrite)`
