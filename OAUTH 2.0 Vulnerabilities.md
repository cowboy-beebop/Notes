---
tags:
  - "#apt"
  - "#HackingWeb"
  - "#vulnerabilidades"
aliases:
  - vulns-web
---
# Definición
- Oauth generalmente se utiliza para permitir que los usuarios se conecten a los sitios web sin necesidad de registrarse en el sitio web, no es necesario llenar ningún formulario este devuelve un access token, iniciando con tus redes sociales como facebook o x 
![[Pasted image 20260616165034.png]]
Puede darte acceso directo o crear cuenta con la parte de access tokens que usa mediante las redes sociales
Asi se ve un oauth
![[Pasted image 20260616165316.png]]
Podemos seleccionar varias redes sociales e iniciar con una cuenta ya creada en alguna de las opciones mostradas

# Impacto
Acceder como otro usuario incluido administrador
Cae dentro de la categoría Broken Access Control, ya que permite acceder o modificar algo mas halla de los limites establecidos 
# Remediación

# Herramientas
# PoC
Acceder a una cuenta interrumpiendo el flujo de oauth de usuario
Ver ejemplos de todo en ejercicios
# Metodología
- Tener dos cuentas, ver si usando la cuenta `a` se puede acceder a informacion de la cuenta `b`
- Ver si usando el token de la primera cuenta se puede usar para acceder a la de la segunda cuenta
- Vemos el flujo las partes interesantes son la verde y roja, donde amarillo es el inicio de todo el flujo
![[Pasted image 20260616171338.png]]

En algún punto logran obtener la información de email, nombre y un token para iniciar sesión, pero cambiando el campo email dejando todo lo demás como esta seriamos capaces de ver el perfil de otra persona accediendo a el?, necesitaríamos probar eso

- Mantener las cosas simples, lo mas sencillo que se puede hacer es cambiar ese dato por un email que pertenezca a otra cuenta del sitio, al hacer pruebas de broken access control la metodología base es registrar 2 cuentas, intentar conectarse a una O intentar acceder a información que pertenezca a otra cuenta 
- Tratar de cambiar valores por algo que tengamos en nuestro control, por ejemplo otra cuenta de email dejando todo lo demás como esta, para poder acceder a una cuenta que pertenece a otra direccion de email, pudiendo utilizar la nuestra propia 
- Puede que veamos como respuesta un 302, pero para ver si funciono, deberíamos salir de nuestra cuenta de la persona `a` darle clic derecho a burp y request in browser in original session y ver si nos deja acceder con la request modificada, aqui un ejemplo
Salimos de nuestra cuenta y en la misma ventana salidos de nuestra cuenta hacemos esto
![[Pasted image 20260616172207.png]]
obtendremos esta url que pegaremos cuando ya no estemos en nuestra cuenta en la misma ventana del navegador que teníamos con la cuenta iniciada nuestra
http://burpsuite/repeat/3/8eengitpngmma5eo91dag4wrfu8mzett

Lo de arriba es un ejemplo, pero la idea es cambiar, salir de la cuenta, solicitar la request en la ventana donde teníamos la cuenta en primer lugar y podrías tener acceso a otros usuarios

- Se puede combinar con CSRF para que tenga impacto con el flujo de OAUTH y se puede convertir en una vulnerabilidad de tipo [[CSRF - Cross-Site Request Forgery]] se combina con técnicas de ingeniería social, y podría ser un impacto que a través de phising de cambie la password a una que tengamos nosotros conocimiento, para que así tengamos control de su cuenta 
- Eso se puede lograr porque el sitio web objetivo no verifica el origen de las solicitudes y entonces el hacker podría entrar mediante login normal y no por social login para luego ver como se hace la relación de login normal con cuentas de redes sociales y luego hacer que se vincule una cuenta de redes sociales de hacker para que tengamos control sobre la victima vinculando una red social que no le pertenece a la victima pudiendo ahora si entrar mediante redes sociales del hacker ver ejercicio 2.
- Entonces la idea es primero se crea una cuenta para poder llevar a cabo la solicitud falsa `hacker` creamos la cuenta, creamos el html con la request que contiene la accion que se quiere que haga la otra persona, entonces la otra cuenta la victima o el admin, o nuestra cuenta `b` ejecutará dicha web HTML desde SU cuenta y si funciona demostramos que tiene un CSRF porque enviamos una solicitud que en realidad ellos no querían enviar. Para que el ataque funcione debemos generar un nuevo token para utilizarlo en nuestro exploit usando el iframe, solo actualizando el token de `code=` para lograrlo necesitamos generar uno nuevo, pero interceptarlo y darle en drop para que no se use pero ya tendríamos el valor para ponerlo en el iframe 
	- Nos deslogueamos como el usuario hacker que creo la request falsa, y darle clic en oauth para que nos intente dejar entrar como admin ver ejercicio 2
- Ver el flujo en un oauth la primera vez, cuando se da de alta un nuevo usuario usando ese método y ver el flujo una segunda vez ya con la cuenta vinculada y que pase directo ver si hay cambios en el flujo que pueda significar una vulnerabilidad 
- Revisar parámetros `redirect_uri` combinarlo con un CSRF e ingeniería social y tratar de ver si podemos secuestrar el TOKEN necesario para el proceso de autenticación, pudiendo acceder como la victima, tendríamos que modificar el enlace de redirección colocando un servidor en nuestro control (ver ejercicio 3) para obtener el token, salir de nuestra cuenta, y ver si con el token e iniciando el flujo de autenticación en la parte del proceso que hace iniciar sesión nos deja entrar (ver ejercicio 3) 
# Comandos

# Payloads
Creación de websites con la accion que queremos que realice la persona victima 

# Ejercicios
[[1.- Authentication bypass via OAuth implicit flow]]
[[2.- Forced OAuth profile linking]]
[[3.- OAuth account hijacking via redirect_uri]]
# Referencias

https://portswigger.net/web-security/oauth
[[CSRF - Cross-Site Request Forgery]]
