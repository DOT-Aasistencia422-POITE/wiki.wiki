# Comandos de Git Bash
 
Comandos que se escriben en **Git Bash** para subir cambios de un proyecto a GitHub.
 
Para abrirlo: en el Explorador de Windows, entrar a la carpeta del proyecto, clic derecho en un lugar vacío → **«Open Git Bash here»** (en Windows 11, primero «Mostrar más opciones»). Así Git Bash ya arranca parado en esa carpeta.
 
Volver al inicio: [[Home]] · Ver también: [[Comandos Windows]] · [[Comandos Ubuntu]]
 
> Git Bash es una terminal parecida a la de Ubuntu: `ls`, `cd` y `pwd` funcionan igual. Distingue **mayúsculas de minúsculas** en los nombres de archivos y carpetas.
 
---
 
## Teclas que ayudan
 
| Tecla | Para qué |
|---|---|
| **Flecha ↑** | Vuelve a mostrar el comando anterior (para repetirlo o corregirlo sin escribirlo de nuevo) |
| **Tab** | Completa el nombre de un archivo o carpeta |
| **Shift+Insert** o **clic derecho → Paste** | Pegar. En Git Bash, `Ctrl+V` muchas veces no pega |
| **Ctrl+C** | Corta un comando que se quedó trancado. En Git Bash **no copia**: para copiar, seleccionar con el mouse (queda copiado solo) |
| **Ctrl+U** | Borra todo lo escrito en el renglón |
| **q** | Sale de los visores de `git log` y `git diff` |
 
> **Pegar solo el comando.** Si se pega la salida de la terminal (o un texto con `$` adelante, o varias líneas de una respuesta), Git Bash intenta ejecutar cada renglón como si fuera un comando. Así se crearon por error los archivos `main` y `gh-pages`.
 
---
 
## La idea en tres palabras
 
Subir un cambio a GitHub tiene tres pasos:
 
| Paso | Comando | Qué hace |
|---|---|---|
| 1. Elegir | `git add -A` | Marca los archivos cambiados para guardarlos |
| 2. Guardar | `git commit -m "mensaje"` | Guarda una «foto» de los cambios en la computadora, con un mensaje que dice qué se hizo |
| 3. Subir | `git push` | Manda esa foto a GitHub |
 
Con el atajo `git subir` (ver más abajo) los tres pasos se hacen juntos.
 
---
 
## Moverse por las carpetas
 
### `pwd`
- **Para qué sirve:** dice en qué carpeta está parada la terminal.
- **Para qué lo usamos:** antes de usar git, comprobar que estamos en la carpeta del proyecto y no en otra.
- **Resultado de ejemplo:**
```
/c/Users/usuario/Downloads/micarpetaRecursos
```
  En Git Bash, `C:\` se escribe `/c/` y las barras van al revés (`/`).
 
### `ls`
- **Para qué sirve:** muestra los archivos y carpetas de la carpeta actual.
- **Para qué lo usamos:** ver si estamos en el proyecto correcto (tiene que aparecer, por ejemplo, `index.html`).
 
### `cd CARPETA`
- **Para qué sirve:** entrar a una carpeta.
- **Ejemplos:**
  - `cd micarpetaRecursos` → entra a esa carpeta.
  - `cd ..` → sube una carpeta.
  - `cd ~/Downloads` → va a Descargas (`~` es la carpeta del usuario).
- **Truco:** escribir las primeras letras y apretar `Tab` completa el nombre solo.
 
### `mv ORIGEN DESTINO`
- **Para qué sirve:** mueve (o cambia de nombre) un archivo o una carpeta.
- **Ejemplos:**
  - `mv micarpetaRecursos ~/Downloads/` → lleva la carpeta del proyecto a Descargas.
  - `mv viejo.md nuevo.md` → le cambia el nombre.
- **Para qué lo usamos:** sacar un repositorio que se había clonado adentro de otro proyecto.
- **Cuidado:** si en el destino ya hay algo con el mismo nombre, lo reemplaza sin preguntar.
 
### `rm -r CARPETA`
- **Para qué sirve:** borra una carpeta entera con todo lo que tiene adentro.
- **Ejemplo:** `rm -r "Instalador Carpeta de recursos"` → borra la carpeta descomprimida de un .zip que ya no hace falta.
- **Cuidado:** no pasa por la Papelera, y no pregunta. Revisar dos veces el nombre antes de apretar Enter. Nunca usarlo con `*` ni con la carpeta del proyecto.
 
---
 
## Traer un proyecto de GitHub (una sola vez)
 
### `git clone DIRECCIÓN`
- **Para qué sirve:** baja un repositorio de GitHub a la computadora, en una carpeta nueva con su nombre.
- **Ejemplo:** `git clone https://github.com/recursos-docentes/micarpetaRecursos.git`
- **Cuidado:** hacerlo **fuera** de otros proyectos. Si se clona dentro de la carpeta de otro repositorio, queda un repositorio adentro de otro y git se confunde. Antes, con `pwd`, comprobar dónde se está (por ejemplo, en `Downloads`).
- La primera vez, GitHub pide iniciar sesión en una ventana del navegador.
 
---
 
## Ver qué pasa
 
### `git status`
- **Para qué sirve:** muestra qué archivos cambiaron, cuáles son nuevos y cuáles se borraron.
- **Para qué lo usamos:** antes de subir, ver que no se cuele nada raro.
- **Cómo leerlo:**
  - `modified:` → archivo cambiado.
  - `deleted:` → archivo borrado.
  - `Untracked files:` → archivos nuevos que git todavía no conoce.
  - `nothing to commit, working tree clean` → no hay nada para subir: todo está al día.
- **Resultado de ejemplo:**
```
On branch main
Changes not staged for commit:
        modified:   index.html
Untracked files:
        instalador/
```
- **Versión corta:** `git status --short` muestra un archivo por renglón, con una letra adelante: `M` = cambiado, `D` = borrado, `??` = nuevo.
```
 M index.html
?? instalador/
```
 
### `git log --oneline`
- **Para qué sirve:** muestra la lista de cambios guardados (commits), uno por renglón, del más nuevo al más viejo.
- **Variantes:**
  - `git log --oneline -5` muestra solo los últimos 5.
  - `git log --oneline -1` muestra solo el último: sirve para comprobar que un `git subir` quedó guardado.
- **Cuidado:** si la lista es larga, se abre un visor y la terminal parece «trancada». **Se sale apretando `q`**.
- **Resultado de ejemplo:**
```
cceb4a6 Ayuda al día con la versión 1.2
ea1d609 Solo las plantillas que sirven, y documentación al día
```
 
### `git diff` (*)
- **Para qué sirve:** muestra qué renglones cambiaron en los archivos, antes de guardarlos. En verde lo agregado, en rojo lo quitado.
- **Cuidado:** también abre el visor: **se sale con `q`**.
 
---
 
## Subir cambios
 
### `git add -A`
- **Para qué sirve:** marca **todos** los cambios (modificados, nuevos y borrados) para el próximo commit.
- **Variante:** `git add index.html` marca solo ese archivo.
 
### `git commit -m "mensaje"`
- **Para qué sirve:** guarda los cambios marcados, con un mensaje que explica qué se hizo.
- **Ejemplo:** `git commit -m "Botones de borrar en rojo"`
- **Consejo:** el mensaje va entre comillas y conviene que diga *qué* cambió, para encontrarlo después en `git log`.
 
### `git push`
- **Para qué sirve:** sube a GitHub los commits que están solo en la computadora.
- **Si GitHub lo rechaza** con un mensaje como:
```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
```
  quiere decir que en GitHub hay algo que la computadora no tiene (por ejemplo, un archivo editado desde la página web de GitHub). Solución: `git pull --rebase` y después `git push` otra vez.
 
### `git pull --rebase`
- **Para qué sirve:** trae lo nuevo de GitHub y pone los commits propios encima, sin mezclar todo en un commit extra.
- **Para qué lo usamos:** cuando `git push` fue rechazado porque se había editado un archivo desde la web.
- **Consejo:** para no llegar a eso, no editar archivos desde la web de GitHub y desde la computadora al mismo tiempo. Y si se editó algo en la web, hacer `git pull --rebase` **antes** del próximo `git subir`.
 
### `git pull --rebase --autostash`
- **Para qué sirve:** lo mismo que el anterior, pero si en la carpeta hay cambios sin guardar, los aparta un momento y los vuelve a poner al terminar.
- **Para qué lo usamos:** cuando `git pull --rebase` se queja con `cannot pull with rebase: You have unstaged changes` (por ejemplo, porque Windows cambió los finales de renglón de un archivo).
- **Resultado esperado:** `Successfully rebased and updated refs/heads/main.` Después, `git push`.
- **Si aparece `CONFLICT`:** los dos lados cambiaron el mismo renglón de un archivo. No tocar nada y pedir ayuda: se resuelve, pero hay que hacerlo con cuidado.
 
### El atajo `git subir`
Hace `git add -A`, `git commit` y `git push` de una sola vez.
 
- **Crearlo (una sola vez por computadora):**
```
git config --global alias.subir '!f(){ git add -A && git commit -m "$1" && git push; }; f'
```
- **Usarlo:**
```
git subir "Pie de grupo con Crear página destacado"
```
- **Cuidado:** sube **todo** lo que cambió en la carpeta. Si apareció algún archivo que no se quería subir, conviene mirar antes con `git status`.
 
### Ver y configurar git (*)
 
| Comando | Para qué |
|---|---|
| `git config --global user.name "Nombre Apellido"` (*) | El nombre que aparece en los commits. Se hace una sola vez por computadora |
| `git config --global user.email "correo"` (*) | El correo que aparece en los commits (conviene el de la cuenta de GitHub) |
| `git config --global --get-regexp alias` (*) | Lista los atajos creados, como `git subir` |
| `git remote -v` (*) | Muestra a qué repositorio de GitHub está conectada la carpeta |
 
---
 
## Borrar archivos del proyecto
 
### `git rm ARCHIVO`
- **Para qué sirve:** borra un archivo de la carpeta **y** lo marca como borrado para el próximo commit.
- **Ejemplos:**
  - `git rm profes/prueba.js`
  - Si el nombre tiene espacios, va entre comillas: `git rm "Manual de usuario viejo.md"`
  - Varios a la vez: `git rm archivo1.md archivo2.md`
- Después, `git subir "mensaje"` (o `git commit` y `git push`) para que se borre también en GitHub.
 
### `rm ARCHIVO`
- **Para qué sirve:** borra un archivo de la carpeta (como en Ubuntu). Después hay que hacer `git add -A` (o `git subir`) para que el borrado llegue a GitHub.
- **Para qué lo usamos:** borrar archivos `main` y `gh-pages` que se crearon por error al pegar texto en la terminal.
- **Cuidado:** no pasa por la Papelera. Lo borrado no se recupera desde Windows (sí desde git, si ya estaba subido).
 
---
 
## Ramas (*)
 
Una rama es una versión paralela del proyecto, para probar cambios sin tocar la principal (`main`). Por ejemplo, la rama `nuevo-diseño`.
 
| Comando | Para qué |
|---|---|
| `git branch` (*) | Lista las ramas; la actual tiene un `*` adelante |
| `git switch NOMBRE` (*) | Pasa a otra rama |
| `git push -u origin NOMBRE` (*) | Sube una rama nueva a GitHub por primera vez |
 
---
 
## Mensajes que asustan pero no son errores
 
| Mensaje | Qué quiere decir |
|---|---|
| `warning: LF will be replaced by CRLF` (o al revés) | Windows y Linux marcan el fin de renglón distinto, y git lo ajusta solo. **No hay que hacer nada.** |
| `nothing to commit, working tree clean` | No hay cambios para subir: todo está al día. |
| `Everything up-to-date` (después de `git push`) | GitHub ya tenía todo. |
| La terminal se llena de `:` o de `~` y no deja escribir | Se abrió el visor de `git log` o `git diff`. **Apretar `q`**. |
| Aparecen caracteres raros como `^[[200~` al pegar | Se pegó texto con formato. Borrar el renglón (`Ctrl+U`) y volver a pegar solo el comando. |
 
## Errores frecuentes
 
| Error | Causa | Solución |
|---|---|---|
| `fatal: not a git repository` | La terminal no está en la carpeta del proyecto | `cd` a la carpeta correcta (comprobar con `pwd`) |
| `! [rejected] … (fetch first)` | En GitHub hay cambios que la computadora no tiene | `git pull --rebase` y después `git push` |
| Se subieron archivos que no tenían que estar | `git add -A` sube todo lo que haya en la carpeta | `git rm ARCHIVO` y `git subir "Quitar archivo"`. Si no deben subirse nunca, anotarlos en el archivo `.gitignore` |
| `cannot pull with rebase: You have unstaged changes` | Hay cambios sin guardar en la carpeta | `git pull --rebase --autostash` |
| `error: pathspec '…' did not match any file(s)` | El nombre del archivo está mal escrito, o tiene espacios sin comillas | Escribirlo exacto, entre comillas si tiene espacios. Usar `Tab` para completarlo |
 
---
 
*(\*) = comandos que todavía no usamos, se dejan como referencia.*
 
*Se agregan comandos nuevos a medida que los usamos.*
 