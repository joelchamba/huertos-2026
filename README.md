# Sistema de Gestión de Huertos Escolares (Angular + Django REST Framework)

Repositorio del proyecto de gestión de huertos escolares desarrollado con **Angular** (frontend) y **Django / Django REST Framework** (backend), organizado dentro de la carpeta [`HUERTOS_2026/`](HUERTOS_2026/).

## Estructura de carpetas

```text
.
├── .gitignore
├── README.md
└── HUERTOS_2026/
    └── huertos-angular-drf/
        ├── backend-original/       # Backend Django + DRF (config, huertos, templates, fixtures)
        ├── evidencia/              # Capturas y respuestas JSON de prueba
        ├── public/                 # Recursos estáticos de Angular
        ├── src/                    # Código fuente del frontend Angular
        ├── angular.json
        ├── package.json
        ├── package-lock.json
        └── README.md
```

## Cómo ejecutar el backend (Django / DRF)

Ubícate en la carpeta del proyecto (`HUERTOS_2026/huertos-angular-drf`) y ejecuta:

```powershell
python -m pip install -r backend-original/requirements.txt
python backend-original/manage.py migrate
python backend-original/manage.py loaddata demo
python backend-original/manage.py runserver 127.0.0.1:8001
```

La API navegable quedará disponible en `http://127.0.0.1:8001/api/cultivos/`.

## Cómo ejecutar el frontend (Angular)

Con **Node.js 22.12** o superior, abre otra terminal en `HUERTOS_2026/huertos-angular-drf` y ejecuta:

```powershell
npm ci
npm start
```

Luego abre `http://localhost:4200` en el navegador (el backend autoriza ese origen mediante CORS).

## Evidencias

Las evidencias de funcionamiento se encuentran en `HUERTOS_2026/huertos-angular-drf/evidencia/`:

- **Captura de la aplicación Angular:** [`HUERTOS_2026/huertos-angular-drf/evidencia/angular-captura.png`](HUERTOS_2026/huertos-angular-drf/evidencia/angular-captura.png)
- **Resultados de prueba de la API:** [`HUERTOS_2026/huertos-angular-drf/evidencia/resultados-api.json`](HUERTOS_2026/huertos-angular-drf/evidencia/resultados-api.json)
