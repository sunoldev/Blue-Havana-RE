# Blue Havana Real Estate

[![CI](https://github.com/sunoldev/Blue-Havana-RE/actions/workflows/ci.yml/badge.svg)](https://github.com/sunoldev/Blue-Havana-RE/actions/workflows/ci.yml)

Plataforma web inmobiliaria para publicar y administrar propiedades y negocios, gestionar operaciones de venta y renta, y ofrecer contenido y reseñas.

El repositorio contiene una aplicación Angular y una API FastAPI conectada a Supabase.

## Arquitectura

| Componente | Tecnología | Directorio |
|---|---|---|
| Frontend | Angular 17 | `Frontend/` |
| Backend | Python, FastAPI | `Backend/` |
| Datos y servicios | Supabase | Configuración en `Backend/` |

## Funcionalidades documentadas

- Autenticación JWT para perfiles administrativos.
- Administración de usuarios.
- Publicación, edición y filtrado de propiedades y negocios.
- Gestión de imágenes y disponibilidad.
- Registro y cancelación de ventas y rentas.
- Blog público y administrativo.
- Reseñas con moderación.
- Dashboard con estadísticas, reseñas y transacciones.
- Información de empresa y solicitudes de modificación de perfil.

## Documentación

- [API y backend](Backend/README.md)
- [Aplicación frontend](Frontend/README.md)
- [Ejemplo de variables de entorno](Backend/.env.example)

## Desarrollo local

Consulta los README de cada componente antes de instalar.

### Backend

Desde `Backend/`, crea un entorno virtual, instala `requirements.txt`, copia `.env.example` a `.env` y completa las variables requeridas.

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 4000
```

### Frontend

Desde `Frontend/`:

```bash
npm install
npx ng serve
```

Abre http://localhost:4200.

## Despliegue y seguridad

La documentación contempla Supabase y Render. Aplica las migraciones antes de actualizar una base existente. Mantén `SUPABASE_SERVICE_ROLE_KEY` únicamente en el servidor; nunca publiques archivos `.env`, tokens ni claves privadas. Configura CORS y variables de producción en el proveedor de hosting.

Producto presentado por **SunolDev**, dentro del trabajo de soluciones tecnológicas de **Four Box**.