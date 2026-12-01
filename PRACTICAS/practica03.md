# Tecnológico Nacional de México
## Instituto Tecnológico de Milpa Alta II
### SISTEMAS COMPUTACIONALES

#### Fundamentos Ingenieria de Software
#### Profesor Diego Alberto Bollas Paredes 

##### alumno Cruz Duran Jorge Isaac
##### NC: 241190049

---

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
![img](img)
![img](img)
![img](img)
![img](img)
![img](img)

### paso 3
```bash
cd ../practica-git
git log --oneline -3
```
### paso 4
```git fetch
git log --oneline master..origin/master
```

### paso 5

```
git pull
cat pendientes.md
```
### paso 6
```
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```

```
git pull --no-rebase
```

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

## Sección D

### paso 1
### paso 2
```
cd ..
git clone git@github.com:TU-USUARIO/Spoon-Knife.git
cd Spoon-Knife
```
### paso 3
```
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
### paso 4
```
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```
### paso 5
### paso 6
```
git switch master
git fetch upstream
git merge upstream/master
git push
```

## Sección E tags

```
cd ../practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```


##