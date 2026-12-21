# Bitácora de aprendizajes

## 2026-12-20 · Preparar el computador

### Qué hice
- Instalé Python 3.12 (dbt funciona con Python).
- Creé la carpeta del proyecto y la abrí en VS Code.
- Instalé Git y lo activé en la carpeta.

### Qué aprendí (en mis palabras)
- VS Code tiene dos zonas: arriba escribo archivos (.sql, .yml, .md) y abajo, en la terminal, le doy órdenes a las herramientas.
- dbt = data build tool. Un "modelo" es un archivo .sql con un SELECT; dbt lo convierte en tabla o vista en BigQuery.
- Git guarda versiones de toda la carpeta, como el historial de versiones de Excel. Un solo archivo, sin copias v2, v3.
- GitHub es donde se publican esas versiones en internet (mi portafolio).
- Rama "main" = la línea principal de versiones del proyecto.

### Comandos nuevos
- `python --version` → ver qué versión de Python tengo.
- `git config --global user.name / user.email` → firmar mis versiones.
- `git init` → activar Git en una carpeta.
- `git add` → escoger qué archivos guardo. `git commit -m "nota"` → guardar la versión.

### Dudas o tropiezos
- Mi PC no tiene winget; instalé Git desde la página oficial.
- Cerrar el aviso de "Restricted Mode" no basta: hay que darle "Trust".