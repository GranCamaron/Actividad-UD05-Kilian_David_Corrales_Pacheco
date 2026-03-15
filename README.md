# Actividad-UD05-Kilian_David_Corrales_Pacheco

Este documento describe la estructura y las reglas de validación aplicadas en archivo XML de la actividad  

Para garantizar la integridad de los datos, todas las expresiones que hemos implementado, utilizan los anclajes de inicio "^" y de fin "$" para crear el contenido de cada etiqueta. La validación de email, Este patrón sirve para verificar que contenga un nombre válido el cual admite, caracteres alfanuméricos de la a al a z en minúsculas y mayúsculas y símbolos especiales, seguido del carácter obligatorio "@" 

Para los datos numéricos, Es mucho más facil y directo utilizamos un rango maximo para cada caso. El  teléfono se valida asegurando una secuencia de nueve dígitos mediante el patrón "[0-9]{3}[0-9]{3}[0-9]{3}", El cual indica que tiene que ser números del 0 al 9 divididos en tres bloques para adaptarse a los números telefonicos españoles. Esto pasa lo mismo con el código postal el cual se restringe a exactamente cinco dígitos consecutivos utilizando el patrón "[0-9]{5}"

Por último, las credenciales de acceso tienen unas reglas de formato para el control de usuarios. El nombre de usuario se utiliza esto para indicar que vale cualquier letra de la a la Z "[a-zA-Z]" incluyendo mayúsculas y minúsculas, tras eso se permite cualquier combinación de letras y números por el "*" del cierre, Para la contraseña, se asegura una longitud minima empleando el "{8,}",y su contenido se restringe a cualquier valor" [a-zA-Z0-9.!] ", y la exclamación, garantizando la seguridad exigida para que no tenga problemas con la sintaxis de valores reservados de  XML.
