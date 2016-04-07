#Ramas
Es una linea de tiempo en nuestro proyecto, que nos sirve para arreglar errores, exprerimentar, hacer grandes cambios, etc.
##Rama Master => $ git branch
  Donde comenzamos a trabajar, es la rama principal y estable de nuestro proyecto. 
###¿Cómo crear una Rama?
   $ git branch nombre_rama
###¿Cómo cambiamos de Rama?
   $ git checkout nombre_rama
###¿Borrar una Rama?
   $ git branch -D nombre_rama
###Crear una Rama Nueva y moverte a ella a la vez
   $ git checkout -b nombre_rama_nueva

#Fusiones
Es la creación de un nuevo commit juntando una rama con otra.
## 1.Situarnos en la rama que va a absorber
   $ git checkout nombre_rama
## 2.Fusionar
   $ git merge "nombre_rama que va a ser absorbida"