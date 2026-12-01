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



![img](img/Captura%20de%20pantalla%202026-12-01%20094943.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20094948.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095031.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095036.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095042.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095050.png)
![img](img/Captura%20de%20pantalla%202026-12-01%20095057.png)

![img](img/)
![img](img/)
![img](img/)

---
## Sección B
dos ramas modifican la misma línea del mismo archivo. 

## Paso 1
```bash
git switch master
git switch -c version-a
```
## Paso 2
## Paso 3
## Sección C
## Sección D
## Sección E


##