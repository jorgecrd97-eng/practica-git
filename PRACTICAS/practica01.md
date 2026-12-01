# Tecnológico Nacional de México
## Instituto Tecnológico de Milpa Alta II
### SISTEMAS COMPUTACIONALES

#### Fundamentos Ingenieria de Software
#### Profesor Diego Alberto Bollas Paredes 

##### alumno Cruz Duran Jorge Isaac
##### NC: 241190049
---


----
## introducción
se realizara la creacion de un directorio con repositorio git para poder subirlo a github

##  paso 1 Directorio 
comenzamos creando el directorio de nuestro proyecto e iniciamos el repositorio

```bash
mkdir nombre_carpeta
cd nombre_carpeta -git
git init
```
![imagen1](img/Captura%20de%20pantalla%202026-11-30%20121621.png)
![img2](img/Captura%20de%20pantalla%202026-11-30%20121627.png)

el comando git init sirve para iniciar el repositorio git en nuestra carpeta en el caso de la poractica la carpeta practica-git 


![img3](img/Captura%20de%20pantalla%202026-11-30%20121643.png)

---
## Paso 2 Estado

para poder ver el estado de nuestro repositorio ejecutamos el siguiente comando
```bash
git status
```
On branch master es por que no tiene todavia nada que descargar


![img4](img/Captura%20de%20pantalla%202026-11-30%20122142.png)

## Paso 3 Crear un archivo
para crear un archivo usaremos la estructura de linux echo para un mensaje > para la redirección.

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```
![img5](img/Captura%20de%20pantalla%202026-11-30%20122706.png)

tambien observaremos nuevamente el status para ver que a cambiando en este caso ya no esta bacio marca el programa que recien creamos pendientes.md


## Paso 4 Staging y hacer el primer commit 

 El siguiente comando nos servira para agregar nuestro archivo al area staging de git se incluiran los cambios de este archivo en el siguiente commit

 ```bash
git add pendientes.md
git status
 ```

 nuestro status nos mostrara que nuestro archivo pendientes esta preparado 



 ![img6](img/Captura%20de%20pantalla%202026-11-30%20123541.png)
 
 con el siguiente comando guardaremos los cambios con el mensaje -m 

```bash
 git commit -m "Crea lista de pendientes"
```
![img7](img/Captura%20de%20pantalla%202026-11-30%20123954.png)

## Paso 5 Segundo cambio

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```
con este comando agregaremos una linea al primer documento pendientes.md 

y una segunda linea al documento pendientes.md

![img8](img/Captura%20de%20pantalla%202026-11-30%20124002.png)

## Paso 6 

con el siguiente comando crearemos un archivo README lo agregaremos al git y pondremos el mensaje de agrega README 


```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```
creamos el archivo README.md con el mensaje
![img9](img/Captura%20de%20pantalla%202026-11-30%20171113.png)

se hace el staging que se subira en el proximo commit 
![img10](img/Captura%20de%20pantalla%202026-11-30%20171122.png)

se hace el commit ademas de poner un mensaje
![img11](img/Captura%20de%20pantalla%202026-11-30%20171138.png)

## Paso 7 Revisar historial

con el siguiente comando nos dara los commit que hemos realizado hasta ahorita


```bash
git log --oneline
```
![img12](img/Captura%20de%20pantalla%202026-11-30%20171146.png)

## Paso 8 
![img13](img/Captura%20de%20pantalla%202026-11-30%20175255.png)
![img14](img/Captura%20de%20pantalla%202026-11-30%20175331.png)

## Paso 9 Conectar y subir 
con el siguiente comando subiremos nuestra practica al github
``` bash
git remote add origin git@github.com:TU-USUARIO/practica-git.git
git remote -v
git branch -M master
git push -u origin master
```

este es el link que nos da github

![img1](img/Captura%20de%20pantalla%202026-11-30%20185450.png)

![img1](img/Captura%20de%20pantalla%202026-11-30%20185500.png)

cambiamos la rama a la master 

![img1](img/Captura%20de%20pantalla%202026-11-30%20185510.png)

guardamos  la rama master q es la principal
![img1](img/Captura%20de%20pantalla%202026-11-30%20185559.png)
---

## Conclusión

Con estas prácticas pude comprender cómo crear una carpeta y convertirla en un repositorio de Git, además de aprender cómo subir mis archivos a GitHub. También entendí la importancia de llevar un control adecuado de los cambios que realizamos en un proyecto que queremos compartir.

Aprendí que es importante agregar mensajes descriptivos a cada commit para identificar qué modificaciones estamos realizando y mantener un historial organizado del proyecto. En general, estas actividades me ayudaron a conocer mejor el funcionamiento de Git y GitHub

## anexo

- git init Inicializa un nuevo repositorio Git en una carpeta. Crea una carpeta oculta llamada .git, donde se almacena la información del control de versiones.

- git status Muestra el estado actual del repositorio. Permite identificar archivos nuevos, archivos modificados y cambios preparados para realizar un commit.

- git add Agrega archivos o modificaciones al área de preparación (staging), indicando qué cambios se incluirán en el siguiente commit.

- git commit Guarda una versión de los cambios preparados en el historial del repositorio. Generalmente se acompaña de un mensaje que describe las modificaciones realizadas.

- git log Muestra el historial de commits realizados en el repositorio. Permite consultar las versiones guardadas y sus respectivos mensajes.

- git diff Muestra las diferencias entre los archivos modificados y la última versión registrada o preparada, dependiendo de las opciones utilizadas.

- git remote Permite administrar las conexiones con repositorios remotos, como los alojados en GitHub. Se utiliza para vincular el proyecto local con uno remoto.

- git push Envía los commits del repositorio local hacia un repositorio remoto, permitiendo que los cambios también estén disponibles en GitHub.

---
## Enlace github
https://github.com/jorgecrd97-eng/practica-git/tree/master/PRACTICAS

