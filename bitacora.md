# Bitácora de aprendizajes

## 2026-12-20 · Preparar el computador y conectar con GitHub

### Qué hice
- Instalé Python 3.12 (dbt funciona con Python).
- Creé la carpeta del proyecto y la abrí en VS Code.
- Instalé Git y lo activé en la carpeta.
- Creé mi cuenta personal de GitHub (andres-isaza-rincon) y el repositorio olist-analytics-engineering.
- Subí mi primera versión a GitHub.

### Qué aprendí (en mis palabras)

#### VS Code
- Tiene dos zonas: arriba escribo archivos (.sql, .yml, .md) y abajo, en la terminal, le doy órdenes a las herramientas.
- La terminal es como el botón "Ejecutar" de SQL, pero escrito. dbt y Git no tienen botones, se manejan con comandos.
- Cerrar el aviso de "Restricted Mode" no basta: hay que darle "Trust" a la carpeta.

#### dbt
- dbt = data build tool. Un "modelo" es un archivo .sql con un SELECT; dbt lo convierte en tabla o vista en BigQuery.
- No tengo que escribir CREATE VIEW, dbt lo hace por mí y además le puedo poner pruebas.

#### Git
- Git guarda versiones de toda la carpeta. Con Git no hay copias v2, v3: es el mismo archivo, y las versiones viejas quedan en una carpeta oculta (.git). Como el historial de versiones de Excel en OneDrive, pero para todo el proyecto.
- Commit no es lo mismo que Ctrl + S. Ctrl + S guarda el archivo, pero el commit guarda un punto importante del proyecto, cuando termino algo que funciona, con una nota de qué hice. Es como el COMMIT de SQL: confirmo los cambios.
- Git add es escoger qué archivos entran y git commit es guardar esa versión. O sea, como un carrito de compras: add es meter al carrito y commit es pagar.
- Rama "main" = la línea principal de versiones del proyecto. Uso main porque es el nombre que usa GitHub.
- El correo en git config no se conecta a mi Gmail, es solo la firma de mis versiones para que GitHub las reconozca como mías.
- En VS Code, en Source Control (Ctrl + Shift + G) → Graph, veo mis commits como una línea de tiempo. Si le doy clic a un archivo, veo qué cambió, pero solo para mirar.

#### GitHub
- GitHub es donde se publican mis versiones en internet. Es mi portafolio.
- Uso GitHub personal, no el corporativo, porque el portafolio tiene que ser mío. Entro con Google, por eso no tiene contraseña propia.
- Hay dos copias del proyecto: la de mi PC, donde trabajo, y la de GitHub, la que ve el mundo. No se sincronizan solas como OneDrive.
- O sea que yo sigo trabajando a nivel local, y para que se actualice en GitHub debo hacer un push. El push solo sube lo que ya tiene commit.
- La primera vez que hice push me pidió autorizar a Git en el navegador. Ya quedó guardado.
- No crear archivos directamente en la página de GitHub, todo se hace desde VS Code para que las dos copias no se desordenen.

#### Mi ciclo de trabajo
edito → Ctrl + S → git add → git commit → git push

### Comandos nuevos

#### Para revisar
- `python --version` → ver qué versión de Python tengo.
- `git --version` → ver qué versión de Git tengo.
- `git log` → ver el historial de versiones (salgo con la tecla q).

#### Para configurar (una sola vez)
- `git config --global user.name "..."` y `user.email "..."` → firmar mis versiones.
- `git init` → activar Git en una carpeta.
- `git remote add origin <url>` → guardar la dirección de mi repo en GitHub.
- `git branch -M main` → confirmar que la rama se llama main.

#### Para el día a día
- `git add <archivo>` → escoger qué archivos guardo.
- `git commit -m "nota"` → guardar la versión con una nota.
- `git push` → subir mis commits a GitHub. (La primera vez fue `git push -u origin main`.)

### Dudas o tropiezos
- Mi PC no tiene winget; instalé Git desde la página oficial.
- Escribí `- m` con espacio y salió error. Va pegado: `-m`. Con la flecha ↑ recupero el último comando.
- La primera vez el push se quedó esperando la autorización del navegador; al autorizar, terminó solo.

### ID del proyecto: olist-analytics-518502