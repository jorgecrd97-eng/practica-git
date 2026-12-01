# Tecnológico Nacional de México
## Instituto Tecnológico de Milpa Alta II
### SISTEMAS COMPUTACIONALES

#### Fundamentos Ingenieria de Software
#### Profesor Diego Alberto Bollas Paredes
### Practica 03 

##### alumno Cruz Duran Jorge Isaac
##### NC: 241190049

---
## Introduccion

con diferentes herramientas y comandos de Git  nos permiten administrar proyectos y colaborar con otras personas de manera organizada. El objetivo principal fue aprender a manejar situaciones comunes durante el desarrollo de un proyecto, como guardar cambios incompletos, resolver conflictos entre ramas y compartir modificaciones entre diferentes copias de un mismo repositor

## Sección A
## Paso 1
ejecutaremos el siguiente comando es en el mismo directorio que la anterior practica


```bash
cd practica-git
git switch master
git pull
git status
```
entarmos a nuestro directorio
![img](img/Captura%20de%20pantalla%202026-12-01%20091241.png)

nos bamos a la rama principal

![img](img/Captura%20de%20pantalla%202026-12-01%20091252.png)

actualizamos el repositorio
![img](img/Captura%20de%20pantalla%202026-12-01%20091310.png)

observamos el estado de nuestro archivos
![img](img/Captura%20de%20pantalla%202026-12-01%20091319.png)

## Paso 2

``` bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```
realizaremos una entrada al archivo pendientes y veremos el status de nuestro archivo que ha sido modificado
![img](img/Captura%20de%20pantalla%202026-12-01%20091859.png)

observamos nuestro archivo que ha sido modificado 

![img](img/Captura%20de%20pantalla%202026-12-01%20091910.png)

## Paso 3

```bash
git stash push -m "borrador de tareas"
git status
```

![img](img/Captura%20de%20pantalla%202026-12-01%20091923.png)

guardaremos temporalmente los cambios que todavía no queremos subir con un commit.
observaremos que nuestro status esta limpio

![img](img/Captura%20de%20pantalla%202026-12-01%20091931.png)

vemos los cambios 
![img](img/Captura%20de%20pantalla%202026-12-01%20091940.png)

## Paso 4
ejecutamos el siguiente comando 
``` bash
git switch -c corrige-readme
echo "Autor: TU NOMBRE" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

el primero nos cambiamos de rama 
![img](img/Captura%20de%20pantalla%202026-12-01%20091954.png)
agregamos una entrada al archivo README.md
![img](img/Captura%20de%20pantalla%202026-12-01%20092002.png)

guardamos el cambio 
![img](img/Captura%20de%20pantalla%202026-12-01%20092018.png)

agregamos un mensaje al cambio realizado
![img](img/Captura%20de%20pantalla%202026-12-01%20092031.png)

volvemos a la rama principal
![img](img/Captura%20de%20pantalla%202026-12-01%20092039.png)

fucionamos la practica 
![img](img/Captura%20de%20pantalla%202026-12-01%20092050.png)


## Paso5 
recupera los cambios guardados y elimina esa entrada del stash.

![img](img/Captura%20de%20pantalla%202026-12-01%20092118.png)

observamos el status 

![img](img/Captura%20de%20pantalla%202026-12-01%20094943.png)

leemos nuestro archivo pendientes.md
![img](img/Captura%20de%20pantalla%202026-12-01%20094948.png)

guardamos
![img](img/Captura%20de%20pantalla%202026-12-01%20095031.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095036.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095042.png)




Punto de control A
git stash list no muestra nada.
git log --oneline incluye "Agrega autor al README" y "Agrega tarea pendiente".
![img](img/Captura%20de%20pantalla%202026-12-01%20095050.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095057.png)

---
## Sección B
dos ramas modifican la misma línea del mismo archivo. 

## Paso 1
```bash
git switch master
git switch -c version-a
```
cambiamos a la rama principal master
![img](img/Captura%20de%20pantalla%202026-12-01%20125117.png)

creamos una rama llada version-a y cambiamos a ella
![img](img/Captura%20de%20pantalla%202026-12-01%20125123.png)


el siguiente comando 

```bash
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```
sed es una herramienta que permite modificar texto dentro de archivos.
-i.bak  modifica el archivo directamente y crea una copia de seguridad con extensión .bak.
'1s/.*/# Lista de pendientes (versión A)/' reemplaza todo el contenido de la primera línea por el nuevo título.
&&  ejecuta el siguiente comando solamente si el anterior termina correctamente.
rm pendientes.md.bak elimina la copia de seguridad.

![img](img/Captura%20de%20pantalla%202026-12-01%20125308.png)

git add pendientes.md prepara el archivo modificado.

![img](img/Captura%20de%20pantalla%202026-12-01%20125317.png)

git commit guarda los cambios en la rama version-a
![img](img/Captura%20de%20pantalla%202026-12-01%20125325.png)


con el siguiente comando regresamos a master y creamos otra rama Esta rama parte del mismo punto que version-a.
```bash
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```
![img](img/Captura%20de%20pantalla%202026-12-01%20125427.png)

creacion de la rama
![img](img/Captura%20de%20pantalla%202026-12-01%20125434.png)

Realizamos los mismos pasos anteriores, pero ahora el título será diferente.

Así tendremos dos ramas con modificaciones distintas en la misma línea.
![img](img/Captura%20de%20pantalla%202026-12-01%20125442.png)

git switch master nos hace regresa a la rama principal.
![img](img/Captura%20de%20pantalla%202026-12-01%20125452.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20125500.png)


## Paso 2

con este comando cambiaremos a la rama principal 
y nos cambiaremos nuevamente a la rama version-a
```bash
git switch master
git merge version-a
```
![img](img/Captura%20de%20pantalla%202026-12-01%20125927.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20125936.png)

La fusión se realizará sin problemas porque master todavía no tiene una modificación diferente en esa línea.

Git puede realizar un Fast-forward, que consiste en avanzar la referencia de master hasta el commit de version-a sin crear un commit de fusión adicional.
## Paso 3
con el siguiente comando tratamos de incorporar los cambios de version-b a master.
pero ambas ramas modificaron la misma línea del archivo pendientes.md.
```bash
git merge version-b
```
![img](img/Captura%20de%20pantalla%202026-12-01%20130056.png)

como vermos sale un CONFLICT
```bash
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```


## Paso 4

``` bash
git status
cat pendientes.md
```
![img](img/Captura%20de%20pantalla%202026-12-01%20132949.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20133001.png)


## Paso 5
![img](img/Captura%20de%20pantalla%202026-12-01%20133209.png)
## Paso 6
```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --grap
```
indica a Git que el conflicto ya fue resuelto y prepara el archivo.
![img](img/Captura%20de%20pantalla%202026-12-01%20133328.png)

finaliza la fusión guardando el resultado con el mensaje asignado.
![img](img/Captura%20de%20pantalla%202026-12-01%20133334.png)

muestra el historial de commits en formato resumido y con un gráfico de ramas.

![img](img/Captura%20de%20pantalla%202026-12-01%20133351.png)

elimina las ramas locales que ya fueron fusionadas.
![img](img/Captura%20de%20pantalla%202026-12-01%20133415.png)

sube los cambios
![img](img/Captura%20de%20pantalla%202026-12-01%20133422.png)


```bash
git branch -d version-a version-b
git push
```
![img](img/Captura%20de%20pantalla%202026-12-01%20133946.png)

![img](img/Captura%20de%20pantalla%202026-12-01%20133952.png)

## Sección C Simulación de colaboracion
### paso 1

primero saldremos de nuestro directorio al principal para poder clonar nuestro repositorio
simularemos el trabajo de dos personas utilizando dos carpetas diferentes que contienen el mismo repositorio.

Una persona realizará cambios desde una copia y la otra persona trabajará desde otra copia.

```bash
cd ..
git clone git@github.com:TU-USUARIO/practica-git.git practica-git-companera
cd practica-git-companera
```
primero saldremos de nuestro directorio al principal para poder clonar nuestro repositorio
![img](img/Captura%20de%20pantalla%202026-12-01%20134939.png)


git clone nos realizara una copia completa del repositorio remoto.

practica-git-companera es el nombre que tendrá la nueva carpeta.
![img](img/Captura%20de%20pantalla%202026-12-01%20134958.png)
cd practica-git-companera entra en la nueva copia
![img](img/Captura%20de%20pantalla%202026-12-01%20135148.png)


### paso 2
```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```
![img](img/Captura%20de%20pantalla%202026-12-01%20135512.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20135519.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20135525.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20135534.png)


### paso 3
```bash
cd ../practica-git
git log --oneline -3
```
![img](img/Captura%20de%20pantalla%202026-12-01%20140338.png)

### paso 4
```git fetch
git log --oneline master..origin/master
```
![img](img/Captura%20de%20pantalla%202026-12-01%20140400.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20140407.png)

### paso 5

```
git pull
cat pendientes.md
```
![img](img/Captura%20de%20pantalla%202026-12-01%20140417.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20140424.png)

### paso 6
```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```
![img](img/Captura%20de%20pantalla%202026-12-01%20140453.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20140459.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20140511.png)

```bash
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```
![img](img/Captura%20de%20pantalla%202026-12-01%20141225.png)

![img](img/Captura%20de%20pantalla%202026-12-01%20141329.png)


```
git pull --no-rebase
```

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```
![img](img/Captura%20de%20pantalla%202026-12-01%20142253.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20142301.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20142310.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20142320.png)
## Sección D
Fork es una herramienta de GitHub que permite crear una copia de un repositorio de otra persona dentro de nuestra propia cuenta. Esto nos permite trabajar en el proyecto sin modificar directamente el repositorio original.
### paso 1
Abre el repositorio en GitHub.
Haz clic en Fork (arriba a la derecha) → Create fork.
![img](img/Captura%20de%20pantalla%202026-12-01%20143240.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20143354.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20143415.png)



### paso 2
```
cd ..
git clone git@github.com:TU-USUARIO/Spoon-Knife.git
cd Spoon-Knife
```
salimos de nuestra carpeta para poder clonar el repositorio en la principal de usuarios

![img](img/Captura%20de%20pantalla%202026-12-01%20151415.png)
entramos al repositorio 

### paso 3
```
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
Este comando agrega una nueva conexión remota llamada upstream, que apunta al repositorio original de Octocat.

Esto permite consultar las actualizaciones que se realicen en el proyecto original.
![img](img/Captura%20de%20pantalla%202026-12-01%20151436.png)

Muestra las direcciones de los repositorios remotos que tenemos conectados.
![img](img/Captura%20de%20pantalla%202026-12-01%20151442.png)

origin: representa nuestro Fork personal.
upstream: representa el repositorio original de Octocat
### paso 4
```
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```
![img](img/Captura%20de%20pantalla%202026-12-01%20151842.png)
Crea una rama llamada mi-primera-contribucion y cambia automáticamente a ella.

Esto nos permite realizar modificaciones sin trabajar directamente sobre la rama principal.
Agrega el archivo al área de preparación para que pueda incluirse en el siguiente commit.
![img](img/Captura%20de%20pantalla%202026-12-01%20151855.png)
Nuestra rama y el archivo saludo.txt aparecerán en nuestro Fork de GitHub.

### paso 5
En tu fork, haz clic en Compare & pull request.
Verifica que el destino sea el repositorio original (octocat/Spoon-Knife).
Escribe título y descripción, y haz clic en Create pull request.
![img](img/Captura%20de%20pantalla%202026-12-01%20145519.png)
### paso 6

Después de crear nuestro Pull Request, aprendemos a mantener nuestra copia personal actualizada con los cambios que se realicen en el repositorio original. aunque no es master es main

```
git switch master
git fetch upstream
git merge upstream/master
git push
```
Permite cambiar de la rama donde realizamos nuestra contribución a la rama principal del proyecto, llamada main.
![img](img/Captura%20de%20pantalla%202026-12-01%20152350.png)

Consulta y descarga los cambios más recientes del repositorio original de Octocat, identificado como upstream.
![img](img/Captura%20de%20pantalla%202026-12-01%20152358.png)

Permite incorporar a nuestra rama principal local los cambios que descargamos del repositorio original.
![img](img/Captura%20de%20pantalla%202026-12-01%20152403.png)
Envía los cambios que integramos a nuestro repositorio personal de GitHub para que nuestra copia remota también quede actualizada.
![img](img/Captura%20de%20pantalla%202026-12-01%20152407.png)


## Sección E tags


```


cd ../practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```
empezamos entrando al directorio de nuestro proyecto practica-git

git tag -a v1.0 -m "Primera versión estable"
Este comando crea una etiqueta llamada v1.0 para identificar una versión importante del proyecto.
git tag: permite crear y administrar etiquetas.

-a indica que queremos crear una etiqueta anotada, que guarda información adicional.

git tag Muestra todas las etiquetas que existen en nuestro repositorio local.
![img](img/Captura%20de%20pantalla%202026-12-01%20152829.png)


## Conclusion 
aprendi a hacer colaboraciones y cambiar ramas principal master a diferentes para poder realizar distintas pruebas antes de actualizar mi repositorio ademas de ver errores comunes de cuando estamos colaborando por ejemplo hacer la misma cosa o modificar el archivo q nuestro compañero esta haciendo que la colaboración requiere comunicación y organización para evitar duplicar tareas, sobrescribir el trabajo de otros compañeros o generar conflictos innecesarios en el repositorio.

## anexo

- Git Stash
Es una herramienta que permite guardar temporalmente los cambios realizados en un proyecto sin necesidad de crear un commit. Se utiliza cuando necesitamos cambiar de rama o realizar otra actividad sin perder el trabajo que todavía no hemos terminado.

- Git Merge
Es un comando que permite unir los cambios realizados en diferentes ramas. Cuando dos ramas modifican la misma parte de un archivo, puede producirse un conflicto que debe resolverse manualmente.

- Git Fetch
Permite descargar la información más reciente del repositorio remoto sin modificar directamente los archivos de nuestro proyecto. Sirve para consultar qué cambios han realizado otros colaboradores antes de integrarlos.

- Git Pull
Permite descargar e integrar los cambios del repositorio remoto en nuestra rama local. Es útil para mantener nuestro proyecto actualizado con las modificaciones realizadas por otras personas.

- Git Clone
Es un comando que permite crear una copia local de un repositorio alojado en GitHub u otro servidor remoto. Se utiliza para descargar proyectos y comenzar a trabajar en ellos desde nuestra computadora.

- Git Push
Permite enviar los commits realizados localmente hacia un repositorio remoto. De esta manera, los cambios quedan disponibles en GitHub para que otros colaboradores puedan consultarlos.

- Fork

Es una función de GitHub que permite crear una copia de un repositorio dentro de nuestra propia cuenta. Se utiliza principalmente para colaborar en proyectos externos sin modificar directamente el repositorio original.

- Pull Request
Es una solicitud que permite proponer cambios al repositorio original. Los responsables del proyecto pueden revisar las modificaciones y decidir si desean incorporarlas.

- Git Remote
Es una herramienta que permite administrar las conexiones con repositorios remotos. Durante la práctica se utilizaron los nombres origin para identificar nuestro Fork y upstream para identificar el repositorio original.

- Git Tag
Permite crear etiquetas para identificar commits importantes del proyecto. Generalmente se utiliza para marcar versiones específicas, como v1.0 o v2.0.

- Git Log --Graph
Es un comando que permite consultar el historial de commits mostrando un gráfico de las ramas y sus fusiones. Resulta útil para comprender cómo se ha desarrollado el proyecto.

- Git Merge --Abort
Es un comando que permite cancelar una fusión cuando todavía está en proceso y regresar al estado anterior al intento de fusión.

- Git Switch
Permite cambiar entre ramas de un repositorio. También se puede utilizar junto con -c para crear una nueva rama y cambiarse a ella.

- Git Branch
Permite consultar, crear y eliminar ramas dentro de un repositorio. Es útil para organizar diferentes versiones o tareas de un mismo proyecto.

- Git Status
Muestra el estado actual del repositorio e indica si existen archivos modificados, archivos preparados para commit o cambios pendientes.

## link github es el mismo las 3 practicas estan

https://github.com/jorgecrd97-eng/practica-git/blob/master/PRACTICAS/practica03.md
