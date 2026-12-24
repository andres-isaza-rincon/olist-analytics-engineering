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

## 21 de diciembre de 2026

### Qué hice
- Creé mi proyecto en Google Cloud (ID: olist-analytics-518502).
- Descargué los 9 CSV de Olist desde Kaggle y los dejé en una carpeta aparte, porque los datos crudos no se suben a GitHub.
- Creé mi primer dataset en BigQuery: olist_raw.

### Qué aprendí (en mis palabras)
- BigQuery es un motor de base de datos, pero en la nube y pensado para analizar muchos datos. O sea que no instalo nada.
- El Sandbox es la versión gratis y no pide tarjeta.
- Un dataset es digamos que como un esquema en SQL Server: una carpeta que agrupa tablas.
- "raw" significa crudo: ahí van los datos tal como llegaron.
- La ubicación es dónde se guardan los datos. Elegí US y no se puede cambiar después, así que todo lo demás va en US.
- El equivalente en AWS es Redshift y en Microsoft es Fabric.

### Dudas o tropiezos
- 
## 21 de diciembre de 2026

### Qué hice
- Creé mi proyecto en Google Cloud (ID: olist-analytics-518502).
- Descargué los 9 CSV de Olist y los dejé en una carpeta aparte, porque los datos crudos no se suben a GitHub.
- Creé el dataset olist_raw en BigQuery y subí las 9 tablas.
- Revisé que las tablas hubieran quedado bien.
- Hice mi primera consulta: cuántos pedidos hay por estado.

### Qué aprendí (en mis palabras)
- BigQuery es un motor de base de datos, pero en la nube y pensado para analizar muchos datos. El Sandbox es la versión gratis; las tablas se borran a los 60 días.
- Un dataset es digamos que como un esquema en SQL Server: una carpeta que agrupa tablas.
- "raw" significa crudo: los datos tal como llegaron.
- La ubicación es dónde se guardan los datos. Elegí US y no se cambia después.
- La detección automática adivina el tipo de cada columna, como Power Query. Pero se equivoca: el código postal quedó como número y pierde el cero inicial, igual que en Excel.
- Para saber si una tabla subió bien, comparo las columnas y el número de filas contra el origen.
- El ingeniero de datos carga lo crudo, el Analytics Engineer lo limpia y lo prueba, y el analista de BI arma los informes.
- dbt se instala con Python, pero uno escribe SQL. O sea que la base es la cocina, los SQL son las recetas y dbt es el jefe de cocina.
- Run Query sirve para explorar; dbt es como "Actualizar todo" en Power Query: corre todo en orden y lo prueba.
- La IA ayuda a encontrar problemas en los datos, pero la corrección debe quedar escrita en reglas fijas.
- GROUP BY es como una tabla dinámica: agrupa por una columna y COUNT cuenta cada grupo.

### Comandos nuevos
- SELECT, COUNT(*), AS, FROM, GROUP BY, ORDER BY ... DESC
- En BigQuery la tabla se llama `proyecto.dataset.tabla`, entre comillas invertidas.

### Dudas o tropiezos
- Las reseñas traen Enter dentro de los comentarios; tuve que marcar "Saltos de línea en secciones entrecomilladas".
- En la tabla de traducción escribí yo las columnas y omití la fila de títulos.

## 23 de diciembre de 2026

### Qué hice
- Revisé los datos crudos de Olist con SQL (eso se llama perfilado).
- Instalé dbt en un entorno virtual y creé el archivo .gitignore.

### Qué encontré
- La mayoría paga con tarjeta de crédito. Hay 3 pagos "not_defined", pero son pedidos cancelados y con valor 0.
- No hay pedidos repetidos: 99.441 filas y 99.441 pedidos.
- 2.965 pedidos no tienen fecha de entrega. Casi todos es normal, porque no han llegado o se cancelaron. Lo raro son 8 que dicen "entregado" y no tienen la fecha.
- São Paulo tiene el 42% de los pedidos.
- Solo 2.997 personas de 96.096 volvieron a comprar, o sea el 3,1%.

### Qué aprendí (en mis palabras)
- GROUP BY es como la tabla dinámica: si pongo una columna y un COUNT, esa columna va en el GROUP BY.
- WHERE filtra antes de agrupar y HAVING filtra después de contar. HAVING es como "teniendo".
- COUNT(columna) se salta los vacíos, como CONTARA en Excel.
- El JOIN normal trae solo lo que coincide. El LEFT JOIN trae todo lo de la izquierda, y lo que no tiene pareja sale null.
- Ojo: un JOIN puede repetir filas. Un pedido con 3 productos sale 3 veces, y ahí toca usar COUNT(DISTINCT).
- customer_id cambia en cada pedido, customer_unique_id es la persona.
- Antes de borrar un dato raro, toca investigar de dónde viene.
- El entorno virtual es como una cocina aparte para cada proyecto. El .gitignore es la lista de lo que no se sube a GitHub.

### Mis decisiones
- Medir la entrega en tres partes: despacho, transporte y punta a punta.
- Si a un pedido le falta una fecha, queda por fuera de ese indicador, pero se sigue contando como pedido.

### Comandos nuevos
- py -3.12 -m venv .venv (crear el entorno)
- Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned (permiso temporal)
- .\.venv\Scripts\Activate.ps1 (activar el entorno)
- python -m pip install dbt-core dbt-bigquery (instalar dbt)
- dbt --version (ver que quedó instalado)

### Dudas o tropiezos
- Puse una columna junto a un COUNT sin GROUP BY y me salió error, dos veces.
- Creía que el JOIN normal traía todo de las dos tablas.
- No vi a la primera que lo raro eran los "delivered" sin fecha. Tengo que leer los resultados con más calma.