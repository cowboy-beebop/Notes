---
tags:
  - "#apt"
  - "#HackingWeb"
  - "#vulnerabilidades"
aliases:
  - vulns-web
---
# Definición
- Cae dentro de la categoría de Broken Access Control
- Ocurre debido a que la aplicación no valida adecuadamente las solicitudes que se envían, como resultado es posible falsificar las solicitudes con el fin de hacer que los usuarios realicen acciones que no desean hacer  ejemplo:
	- cambiar email
	- cambiar password
	- hace un pago 
- Hacer cualquier tipo de solicitud sin que ellos se den cuenta de que están enviándolas 
# Impacto
Realizar acciones en nombre de otro usuario, cambiar cosas como email, password, etc y tener control de otro usuario desde el nuestro. Ejemplo supongamos que pudimos cambiar el correo de usuario `b` desde nuestro usuario `a` , ahora podemos iniciar el proceso de recuperación de contraseña y el correo de recuperación seria la del usuario `a` pudiendo cambiarle la password y teniendo control total a la cuenta del usuario `b` 

# Remediación

# Herramientas
# PoC
Template de la parte de la accion a realizar creado por usuario `a` 
![[Pasted image 20260616143650.png]]
Usando el mismo navegador donde abrimos el `CSRF.html`iniciamos con cuenta de usuario `b` y ahora usando el archivo local llenamos dicho email con otros datos vemos que el usuario `b` se ve afectado por algo creado por el usuario `a`
![[Pasted image 20260616143750.png]]




# Metodología

- Necesitamos 2 cuentas al menos 
- Como el usuario `a` hacer una lista de cada acción que se pueda realizar con cada una de las cuentas o roles de los que se disponga como por ejemplo todos los usuarios pueden cambiar su correo, su contraseña, subir una foto, etc. y ver si podemos falsificar las solicitudes
- Nos conectamos al usuario `b` mandar las solicitudes falsificadas y ver si las acepta la aplicación 
- Como usuario `a` ver como se mandan las solicitudes como cambios de correo, y luego mandarla al usuario `b` como enlace esperando que al darle clic el usuario `b` por detrás este haciendo la solicitud falsa creado por el usuario `a` pero en nombre del usuario `b`
- Se logra clonando la web que contenga la funcionalidad que queremos que haga el usuario victima, podemos crearlo con burp profesional, o copiando directamente el código fuente de la web usando `inspeccionar` y copiar `html externo` o simplemente `copiar` la idea es conseguir copiar la parte de la accion que queremos realizar, en este caso la forma de email y el boton que dice update email 
![[Pasted image 20260616142541.png]]
lo salvamos como .html y el nombre que queramos, tenemos que notar el path donde envían los datos que enviaremos al formulario en este caso `/my-account/change-email` por ejemplo, dado que estamos descargándolo de manera loca, tenemos que pasarle a esa ruta la ruta total o absoluta para que sepa donde esta dicho endpoint para realizar la accion 

Ahora necesitamos detectar cualquier indicio de CSRF o solicitud falsificada del lado del cliente, asi que creamos la solicitud falsa, la website que editamos, y ahora necesitamos salir de la cuenta del usuario `a` el que creo el template, e iniciar como el otro usuario `b` para que envié dicho formulario creado y veamos si la aplicación lo acepta

Algo a tener en cuenta en el PoC y que se puede argumentar es que un usuario victima nunca llenaría un formulario así de sospechoso, sin embargo hay formas de incluir dicho formulario en una web html de modo que la solicitud se envié automáticamente cuando se haga clic en el, sin embargo en bugbounty algo como esto sirve demasiado a manera de PoC y en reporte es aceptado para que lo arreglen y sea fácil de seguir 

Otra cosa que hay que tener en cuenta al buscar vulnerabilidades CSRF son los datos de entrada `ocultos` llamados `hidden` como los siguientes
![[Pasted image 20260616144320.png]]
Generalmente son para prevenir estos ataques CSRF, pero si no se implementa adecuadamente podemos hacer acciones incluso con eso, siempre tener en cuenta que si hay token CSRF será necesario proveer de uno nuevo en cada nueva solicitud para que el ataque tenga efecto, intentando generar uno nuevo en cada refresh o borrarlo por completo 

# Comandos
# Payloads
Creación de un html con la accion que queremos que haga el usuario `b` pero creada por el usuario `a` 

# Ejercicios
[[1.- CSRF where token is not tied to user session]]
# Referencias

https://portswigger.net/web-security/csrf