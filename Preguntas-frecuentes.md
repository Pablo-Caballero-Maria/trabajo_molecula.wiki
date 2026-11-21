<details>
<summary><b>¿Necesito restaurar las bases de datos para ejecutar los tests?</b></summary>

No. Los tests de integración leen el BSON de `instrucciones/dump.tar` con PyMongo y lo cargan en bases temporales;
solo necesitan un servidor MongoDB en `localhost:27017` (o en `MOLECULA_TEST_URI`). Para ejecutar los scripts sí hace
falta `mongorestore`.

</details>

<details>
<summary><b>¿Por qué GMean y no la exactitud?</b></summary>

En CDS29 solo el 19,6 % de las moléculas son activas. Un modelo que casi siempre dice «inactiva» tiene buena
exactitud y no sirve para nada: el Random Forest de la validación cruzada tiene la mejor exactitud (0,802) pero solo
encuentra el 14,7 % de las activas. La GMean cae a 0 si un modelo ignora una clase.

</details>

<details>
<summary><b>¿Por qué cambia tanto el resultado entre CDS16 y CDS29?</b></summary>

CDS16 tiene 82 moléculas equilibradas: cualquier modelo razonable acierta y las diferencias no son significativas. CDS29
tiene 7015, desbalanceadas y químicamente diversas: todos los modelos caen. La calidad de un modelo QSAR depende mucho
más de los datos que del algoritmo.

</details>

<details>
<summary><b>¿Qué credenciales usan los scripts?</b></summary>

Por defecto, el usuario de prácticas de la asignatura (`adp:adp`) en `127.0.0.1`, pensado solo para un servidor local.
Para otro servidor, pasa la cadena de conexión en `MONGO_URI`.

</details>

<details>
<summary><b>¿Puedo reutilizar el código?</b></summary>

Sí, el código del autor es MIT. El contenido de `instrucciones/` (enunciado, teoría, la copia de seguridad y el ejemplo
de cribado) es material de la asignatura y no está cubierto por esa licencia.

</details>
