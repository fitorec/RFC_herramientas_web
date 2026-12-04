#Registro Federal de Contribuyentes (RFC) Herramientas web.

Herramientas para el manejo del **RFC** en el desarrollo web, estas actualmente consta 2.

 - Un validador de **RFCs** en **PHP**
 - Un plugin de **jQuery** para autogenerar claves **RFCs**


## Validación del Registro Federal de Contribuyentes (RFC).

El **RFC** es una clave que tiene toda Persona física en México que realice alguna actividad licita que este obligada a pagar impuestos o toda Persona moral sin excepción (contribuyentes)`:¬S`.

Esta clave se genera con 10 caracteres alfanuméricos (9 para personas morales) obtenidos de los datos personales del contribuyente o persona física como su nombre y fecha de nacimiento; o nombre y fecha de origen de la persona moral.

Más los 3 caracteres a los que se les conoce como _homoclave,_ la cual designa el **SAT**, dependiendo de algunos factores que realiza el **SAT**, la regla de validación quedaría como.

**Nota:** Los caracteres deben de estar en mayúsculas sin acentos ni diéresis.

Y se determina de la siguiente manera: 

Por ejemplo para el **VECJ880326 XXX**

## Sección Nombre

Los 4 primeros dígitos son:

 - 1° La Primer letra del apellido paterno(**V**).
 - 2° La Primer vocal interna del apellido paterno(**E**).
 - 3° La Primer letra del apellido materno(**C**).
 - 4° La Primer letra del Nombre(**J**).

> De no existir algun apellido se utiliza una (**X**).

> En las personas morales esta sección es de 3 letras y también puede contener el signo **&**.

Por el momento una expresión de validación seria:

	^[A-Z&]{3,4}

## Sección Fecha de nacimiento

La siguiente parte le corresponde a la fecha de nacimiento la cual esta dividido en:


 - El 5° y 6° dígito corresponden al año de nacimiento(**88**).

		[0-9]{2}


 - El 7° y 8° dígito corresponden al mes de nacimiento(**03 ó marzo**).

		(1[0-2]|0[1-9])

 - El 9° y 10° dígito corresponden al día de nacimiento(**26**).

		([0-3][0-9])


## Sección _homoclave_

Los últimos 3 caracteres(**XXX**) son la _homoclave_, la cual se puede validar como:

	[A-Z0-9]{3}

Finalmente la expresión de validación para una RFC con _homoclave_ seria:

	^[A-Z&]{3,4}([0-9]{2})(1[0-2]|0[1-9])([0-3][0-9])([ -]?)([A-Z0-9]{3})$

# Un poco de PHP.

```php
<?php
/**
 * Valida un RFC
 *
 * @param string $rfc a validar
 * @return multiple int 1 si el $rfc es valido 0 si no. boolean FALSE si sucede un error.
 * @link http://php.net/manual/en/function.preg-match.php
 */
function validarRFC($rfc)
	$regex = '/^[A-Z&]{3,4}([0-9]{2})(1[0-2]|0[1-9])([0-3][0-9])([ -]?)([A-Z0-9]{3})$/';
	return preg_match($regex, $rfc);
}//fin función

/* probando la validacion */
if( validarRFC('VECJ880326 XXX') ) {
	echo 'RFC <b>VECJ880326 XXX</b> Valido';
} else {
	echo 'RFC <b>VECJ880326 XXX</b> inValido';
}

```

Puedes correr el siguiente Ejemplo de prueba:

 - [**./validacionRFC.php**](https://github.com/fitorec/PHP_RFC_validacion/blob/master/validacionRFC.php)


## JQuery Plugin generador de RFC.

Uso:

	$('#mi_rfc_input').RFC();


>**Nota**: Este plugin esta pendiente.
