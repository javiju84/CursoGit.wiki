## $ git init
    Este comando marca el inicio de nuestro proyecto, aqui le decimos a "Git" que empiece a monitorear todos  nuestros cambios. Este comando solo se utiliza una vez. Se recomienda su uso al iniciar el proyecto.

## $ git status
  Nos indica que ficheros tenemos agregados y cuales no. Nos permite ver los cambios.

## $ git add
  Con este comando decimos que archivos están listo para el siguiente paso
### $ git add . || git add -A
     Agrega todos los archivos no agregados
### $ git add "nombre archivo"

## $ git commit -m "mensaje"
  Guardamos los cambios con un mensje para identificarlos

## $ git log 
  Nos da una lista de todos nuetros commits on su respectiva información
### $ git log > commit.txt
       Imprimir todos nuestros commit en .txt

## $ git checkout 
   Con este comando viajamos a través de nuestros commits o nuestras ramas. Commit1 <=> Commit2. Ejemplo: $ git checkout "nº commit" . Para ver los commit, $ git log

## $ git reset
   Es similar a checkout a diferencia que este elimina los commits.
### Opción01 => $ git reset --soft "nº commit"
   El git reset más simpley que no toca nuestro "Working Area". (No se mete en nuestro código).
### Opción02 => $ git reset --mixed "nº commit"
   Este git reset borra el "Staging Area", sin tocar el "Working Area"
### Opcion03 => $ git reset --hard "nº commit"
   Este git reset borra absolutamente todo lo que hay en el commit.

## $ git help   