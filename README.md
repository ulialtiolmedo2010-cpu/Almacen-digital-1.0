# Almacén Digital · Espacio Digital v1.1

Sistema de gestión e inventario del carrito de computadoras (30 equipos).

## Qué es

App web estática (HTML + CSS + JS) pensada para usarse en un dispositivo fijo o kiosco de la escuela. Los datos se guardan en **localStorage** del navegador.

## Mejoras respecto a 1.0

- **Organización del código**: secciones claras, constantes, delegación de eventos, menos `onclick` inline.
- **Accesibilidad**: skip-link, `aria-live`, restauración de foco en modales, `aria-pressed` en filtros, roles y labels mejorados.
- **UX**: toasts en lugar de `alert`, estados vacíos claros, formato de tiempo con horas, confirmaciones en acciones destructivas.
- **Datos**: exportar / importar backup JSON, límite de historial (250), normalización al cargar, manejo de errores de storage.
- **PWA**: service worker que cachea assets para uso offline básico.
- **Visual**: footer con acciones de backup, botones más claros, empty states.

## Persistencia (importante para Railway)

Al estar publicada como **página estática en Railway**, no hay servidor ni base de datos real. `localStorage` es la opción correcta:

| Ventaja | Limitación |
|---------|------------|
| Cero backend, funciona offline | Datos por navegador/dispositivo |
| Instantáneo | Se pierden si se limpia el sitio |
| Ideal para un solo puesto | No sincroniza entre PCs |

**Recomendación**: usar **Exportar datos** periódicamente (botón en el pie) y guardar el JSON en un lugar seguro. Si más adelante necesitás multi-usuario o sync, habría que agregar un backend simple (por ejemplo Node + SQLite en el mismo Railway).

## Cómo desplegar en Railway (estático)

1. Subí esta carpeta a un repo Git.
2. En Railway → New Project → Deploy from GitHub.
3. Usá un servicio estático o un Dockerfile mínimo que sirva los archivos (nginx o `npx serve`).
4. No hace falta base de datos ni variables de entorno.

## Uso local

Abrí `index.html` en el navegador o serví la carpeta:

```bash
npx serve .
```

## Estructura

```
index.html    → interfaz
styles.css    → estilos (tema oscuro)
script.js     → lógica y localStorage
sw.js         → service worker
manifest.json → PWA
icon-*.png    → iconos
```

## Licencia

Uso interno / educativo.
