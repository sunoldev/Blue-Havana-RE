# Blue Havana — Frontend

Aplicación web frontend de Blue Havana Real Estate, desarrollada con Angular 17. Consume la API del backend para presentar y administrar el contenido inmobiliario.

## Requisitos

- Node.js compatible con Angular CLI 17.
- npm.
- API backend accesible para las funciones que requieren datos.

## Instalación y desarrollo

Desde este directorio:

```bash
npm install
npx ng serve
```

Abre http://localhost:4200. La aplicación recarga automáticamente al detectar cambios.

## Compilación

```bash
npx ng build
```

Los artefactos de producción se generan en `dist/`.

## Pruebas

```bash
npx ng test
```

Las pruebas end-to-end requieren configurar una herramienta compatible.

## Configuración de API y seguridad

Revisa los archivos de entorno para establecer la URL del backend. No incluyas claves privadas ni credenciales de servidor en el frontend: los valores compilados en Angular pueden ser inspeccionados por los usuarios.

## Documentación relacionada

- [Resumen del proyecto](../README.md)
- [Documentación del backend](../Backend/README.md)

Frontend de **Blue Havana Real Estate**.