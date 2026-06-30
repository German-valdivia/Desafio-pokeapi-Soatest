###### **CONFIGURACION JDBC - PARASOFT SOATEST CON MYSQL**



Este proyecto utiliza una conexión JDBC para conectar Parasoft SOAtest con la base de datos local MYSQL



1- Se crea una base de datos local llamada

pokeapi\_db

1.1 - dentro de esta se creo la tabla captura\_pokemon

CREATE TABLE captura\_pokemon (

&#x20;  id\_transaccion VARCHAR (80),

&#x20;  nombre\_pokemon VARCHAR (80),

&#x20;  fecha DATE

);



**2- Driver JDBC Utilizado**



Se utilizo el driver JDBC oficial de MySQL



link directo
https://downloads.mysql.com/archives/c-j/



driver utilizado
mysql-connector-j-8.0.33.jar



el archivo .jar fue agregado en SOAtest desde la opción



Parasoft -> Preferences -> JDBC Drivers -> New -> browse -> archivo jdbc



**3 - Datos de conexión configurados en SOAtest**



en el db tool se configuran los siguientes datos

* DRIVER : com.mysql.cj.jdbc.Driver
* JDBC URL : jdbc:mysql://localhost:3306/pokeapi\_db
* Username : root - este no me modifico al momento de la instalacion
* Password : Contraseña configurada localmente al instalarlo



**4 - Prueba de conexión**

Para validar que funcionara se creo una consulta de prueba desde el DB tool



* SELECT \* FROM captura\_pokemon;



Luego se configuro un flujo que inserta un registro en la tabla y valida su persistencia mediante la siguiente consulta



SELECT count(\*) AS total

FROM captura\_pokemon

where id\_transaccion ='${id\_transaccion}' ;



en donde el resultado esperado es



total = 1



Donde se confirma que SOAtest se conecta correctamente a MYSQL mediante JDBC y que el registro fue insertado correctamente en la base de datos MySQL

