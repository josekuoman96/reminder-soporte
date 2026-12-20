# Reminder – Soporte

Página de soporte de **Reminder**, la app que te avisa antes de que se venzan tus documentos (DNI, brevete, SOAT, pasaporte y más).

Incluye preguntas frecuentes sobre cómo usar la app y la forma de contacto.

🔗 **Sitio:** https://josekuoman96.github.io/reminder-soporte/

> Página de prueba. El correo de contacto `soporte@reminder.app` es **ficticio por ahora**.

## Estructura

```
├── index.html   # Página completa (HTML + CSS + JS en un solo archivo)
└── img/         # Ícono y favicon de la app
```

No requiere build ni dependencias: es HTML estático publicado con GitHub Pages desde la rama `main` (raíz).

## Cambiar el correo de contacto

Buscar y reemplazar `soporte@reminder.app` en `index.html` (6 apariciones en 3 lugares: pregunta de eliminar cuenta, botón de contacto y pie de página; cada uno tiene el enlace `mailto:` y el texto visible).

## Probar en local

```bash
python -m http.server 8000
# abrir http://localhost:8000
```

## Mantenimiento

Cuando cambie la app (por ejemplo, al implementar las notificaciones push), actualizar las respuestas de *Alertas y recordatorios* para que reflejen el estado real.
