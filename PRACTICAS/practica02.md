# Tecnológico Nacional de México
## Instituto Tecnológico de Milpa Alta II
### SISTEMAS COMPUTACIONALES

#### Fundamentos Ingenieria de Software
#### Profesor Diego Alberto Bollas Paredes 

##### alumno Cruz Duran Jorge Isaac
##### NC: 241190049
---

## Introducción
se realizara un erro en el repositori ademas como borrarlo pero con el histrorial de los cambios realizados 


## Paso 1 Actualización 

atravez del siguiente comando veremos si estamos actualizados en nuestro repositori

```bash
git switch master
git pull
```
git switch master cambia a la rama master.
![img1](img/Captura%20de%20pantalla%202026-11-30%20190220.png)
git pull descarga e integra los cambios del repositorio remoto
![img2](img/Captura%20de%20pantalla%202026-11-30%20190229.png)

## Paso 2
```bash
git switch -c agrega-seccion-metas
git branch
```

con el siguiente comando crearemos una nueva rama con el nombre agrega-seccion-metas

git switch -c crea una rama nueva y cambia a ella
![img3](img/Captura%20de%20pantalla%202026-11-30%20190242.png)

git branch muestra las ramas que existe.
![img4](img/Captura%20de%20pantalla%202026-11-30%20190254.png)

## Paso 3
con el siguiente comando agregaremos informacion a nuestro archivo README.md

``` bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```
![img5](img/Captura%20de%20pantalla%202026-11-30%20190623.png)

ejecutaremos los siguientes comandos 
``` bash
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```
mostramos el estado actual de nuestro repositorio
![img6](img/Captura%20de%20pantalla%202026-11-30%20191021.png)

mueste la difernecia registrada 
![img7](img/Captura%20de%20pantalla%202026-11-30%20191035.png)

agrea a README.md al stading
![img8](img/Captura%20de%20pantalla%202026-11-30%20191046.png)

Registra los cambios que fueron preparados anteriormente con git add.
![img9](img/Captura%20de%20pantalla%202026-11-30%20191057.png)

## Paso 4 comparacion master

con el siguiente comando harenos la comparcion de que nuestra rama principal no cambio
```bash
git switch master
cat README.md
```
podemos observar que cambiaremos a la rama principal master
![img10](img/Captura%20de%20pantalla%202026-11-30%20191914.png)

ademas que el contenido de nuestro archivo README.md no a cambiado lo que añadimos no se encuentra ya que no se a subido la rama

con el siguinete comando regresamos a la rama en donde hicimos los cambios

```bash
git switch agrega-seccion-metas
cat README.md
```
regresamos a la rama y vemos lo que tenemos en nuestra rama
![img11](img/Captura%20de%20pantalla%202026-11-30%20193143.png)

## Paso 5 Subir a GitHub

con el siguiente comando subiremos a github la rama creada al repositorio remoto
```bash
git push -u origin agrega-seccion-metas
```
![img12](img/Captura%20de%20pantalla%202026-11-30%20193300.png)


## Paso 6 Abrir el Pull Request


entramos a nuestro github y en nuestro repositori 
nos bamos a pullrequest
![img13](img/Captura%20de%20pantalla%202026-11-30%20193732.png)

nos mandara a otra pestaña y daremos  en
![img14](img/Captura%20de%20pantalla%202026-11-30%20194252.png) 

cambiamos la parte master por la que escribimos agrega-seccion-metas
![img15](img/Captura%20de%20pantalla%202026-11-30%20194512.png)


podemos observar nuestrocs cambios
![img16](img/Captura%20de%20pantalla%202026-11-30%20194803.png)


## Paso 7
Haz clic en Merge pull request → Confirm merge.

![img17](img/Captura%20de%20pantalla%202026-11-30%20195211.png)
![img18](img/Captura%20de%20pantalla%202026-11-30%20195230.png)

Opcional: haz clic en Delete branch para limpiar.
![img19](img/Captura%20de%20pantalla%202026-11-30%20195245.png)

## Paso 8 Actualizar tu copia local
con el siguiente comando actualizaremos

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```
![img21](img/Captura%20de%20pantalla%202026-11-30%20220836.png)
![img22](img/Captura%20de%20pantalla%202026-11-30%20220844.png)
![img23](img/Captura%20de%20pantalla%202026-11-30%20220857.png)
![img24](img/Captura%20de%20pantalla%202026-11-30%20220910.png)

## Paso 9 deshacer errores

segiremos los siguientes comandos para deshacer un error en nuestro git
```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
```
empesamos haciendo el error en nuestro archivo pendiendes.md 
![img25](img/Captura%20de%20pantalla%202026-11-30%20220921.png)

consultamos el status 
![img26](img/Captura%20de%20pantalla%202026-11-30%20220929.png)

restauramos el archivo y consultamos nuevamente su status
```bash
git restore pendientes.md
git status
```
![img27](img/Captura%20de%20pantalla%202026-11-30%20220946.png)
![img28](img/Captura%20de%20pantalla%202026-11-30%20220954.png)

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert HEAD
```
en este comando vamo a agragar a pendientes un texto
![img29](img/Captura%20de%20pantalla%202026-11-30%20221009.png)

luego vamo a subirlo
![img30](img/Captura%20de%20pantalla%202026-11-30%20221017.png)

agregamos el mensaje que nos ayudara a saber el cambio
![img31](img/Captura%20de%20pantalla%202026-11-30%20221029.png)

este comando nos sirve para consultar el historial de commits de tu repositorio de forma resumida.
![img32](img/Captura%20de%20pantalla%202026-11-30%20221037.png)

Este comando sirve para deshacer los cambios del último commit sin eliminarlo del historial.
![img33](img/Captura%20de%20pantalla%202026-11-30%20221047.png)

```bash
git log --oneline
cat pendientes.md
```
vemos el historial de commits de nuestro repositorio
![img34](img/Captura%20de%20pantalla%202026-11-30%20221102.png)

leemos nuestro archivo pendientes
![img35](img/Captura%20de%20pantalla%202026-11-30%20221115.png)


```bash
git push
```
subimos nuestro repositorio
![img2](img/Captura%20de%20pantalla%202026-11-30%20221126.png)



## conclusion
 en esta practica aprendi hacerca de modificar un archivo a travez de ramas secundaria que no se parte de la principal y actualizar atravez de github el enramado para que se refleje el cambio esperado cambiar de master a otro enramado que le asignemos nombre 
 
 ## anexo terminos

1. Repositorio
Es el espacio donde se almacenan los archivos de un proyecto y el historial de sus modificaciones. Puede ser local, cuando se encuentra en nuestra computadora, o remoto, cuando está alojado en una plataforma como GitHub.

2. Commit
Es un registro de los cambios realizados en un proyecto. Cada commit tiene un identificador y un mensaje que describe las modificaciones realizadas.

3. Staging
Es el área de preparación de Git. En ella se colocan los archivos o modificaciones que queremos incluir en el siguiente commit mediante el comando git add.

4. Branch
Es una línea de trabajo independiente dentro de un repositorio. Permite realizar modificaciones sin afectar directamente la rama principal del proyecto.

5. Pull Request
Es una solicitud que se realiza en GitHub para proponer que los cambios de una rama sean integrados en otra. Permite revisar las modificaciones antes de aceptarlas.

6. Merge
Es el proceso mediante el cual se combinan los cambios de una rama con otra. Se utiliza para integrar diferentes partes del desarrollo de un proyecto.

7. Restore
Es un comando de Git que permite descartar modificaciones que todavía no han sido registradas mediante un commit y recuperar el contenido de una versión anterior del archivo.

8. Revert
Es un comando que permite deshacer los cambios de un commit mediante la creación de un nuevo commit. A diferencia de eliminar el historial, conserva los movimientos realizados.

9. Gitignore
Es un archivo de configuración que permite indicar qué archivos o carpetas deben ser ignorados por Git. Por ejemplo, se puede utilizar para excluir archivos temporales o información que no debe subirse al repositorio.

---

## Enlace github

https://github.com/jorgecrd97-eng/practica-git/tree/master/PRACTICAS



