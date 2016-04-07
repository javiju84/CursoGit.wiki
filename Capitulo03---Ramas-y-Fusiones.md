#Ramas
Es una linea de tiempo en nuestro proyecto, que nos sirve para arreglar errores, exprerimentar, hacer grandes cambios, etc.
##Rama Master => _$ git branch_
  Donde comenzamos a trabajar, es la rama principal y estable de nuestro proyecto. 
###¿Cómo crear una Rama?
   _$ git branch nombre_rama_
###¿Cómo cambiamos de Rama?
   _$ git checkout nombre_rama_
###¿Borrar una Rama?
   _$ git branch -D nombre_rama_
###Crear una Rama Nueva y moverte a ella a la vez
   _$ git checkout -b nombre_rama_nueva_

#Fusiones
Es la creación de un nuevo commit juntando una rama con otra.
## 1.Situarnos en la rama que va a absorber
   _$ git checkout nombre_rama_
## 2.Fusionar
   _$ git merge "nombre_rama que va a ser absorbida"_