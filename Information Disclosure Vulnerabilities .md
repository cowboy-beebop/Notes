---
tags:
  - "#apt"
  - "#HackingWeb"
  - "#vulnerabilidades"
aliases:
  - vulns-web
---
# Definición
- Entra en la categoría de fallo criptográfico del OWASP Top 10 2021 (Segundo lugar encontrado con frecuencia)
- Esta vulnerabilidad permite acceder a información sensible o no, que no debería ser algo que se pueda alcanzar o ver
# Impacto
- Son comunes de encontrar pero dependiendo que clase de información se haya accedido el impacto puede ser mayor o menor
- Puede ayudar a descubrir aquellas partes ocultas de la aplicación objetivo, ampliando así la superficie de ataque
- Siempre buscar el mayor impacto viendo si en lugar de errores genéricos da información mas interesante o jugosa, como contraseñas en texto claro, rutas internas que puede ser accesibles desde el exterior etc.
# Remediación

Cómo prevenir las vulnerabilidades de divulgación de información

- Asegúrate de que todas las personas involucradas en la creación del sitio web sean plenamente conscientes de qué información se considera sensible. A veces, la información que parece inofensiva puede resultar mucho más útil para un atacante de lo que la gente cree. Destacar estos peligros puede ayudar a garantizar que su organización maneje la información confidencial de forma más segura en general.

- Audite cualquier código en busca de posibles fugas de información como parte de sus procesos de control de calidad o de compilación. Debería ser relativamente fácil automatizar algunas de las tareas asociadas, como eliminar los comentarios de los desarrolladores.

- Utilice mensajes de error genéricos en la medida de lo posible. No proporcione a los atacantes pistas innecesarias sobre el comportamiento de la aplicación.    

- Compruebe dos veces que todas las funciones de depuración o diagnóstico estén desactivadas en el entorno de producción.
    
- Asegúrese de comprender plenamente los ajustes de configuración y las implicaciones de seguridad de cualquier tecnología de terceros que implemente. Tómese el tiempo necesario para investigar y desactivar cualquier función y ajuste que no necesite realmente.

# Herramientas
Podemos usar:
- intruder de burpsuite
- gobuster
- ffuf
- wfuzz
- [feroxbuster](https://github.com/epi052/feroxbuster)

Diccionarios:
- https://github.com/danielmiessler/SecLists
# PoC
Cualquier problema técnico, error, cualquier fuga de información o divulgación es el PoC en si mismo

![[Pasted image 20260527162349.png]]
![[Pasted image 20260527162417.png]]
![[Pasted image 20260527162609.png]]
![[Pasted image 20260527165526.png]]

# Metodologia
- Siempre usar la web como cualquier usuario comun y corriente antes de intentar cualquier cosa, necesitamos un punto de partida de uso normal antes de intentar ver algo raro
- Siempre buscar el archivo `robots.txt` para rutas secretas que no quieren que sean indexadas
- En caso de no existir el archivo `robots.txt` hacer uso de herramientas como `feroxbuster` con diccionarios de palabras como `seclists` para buscar rutas de archivos o carpetas comunes en un servidor web
- Otra cosa a revisar son las respuestas con código de estado `500` o `400` 

- Lo siguiente pagina 2 es como se suele ver valores enviados a traves del metodo `GET` como se ve a continuacion
![[Information+Disclosure+slides.pdf]]

Otro método comúnmente usado para enviar información es `POST` dichos valores NO se verán en la URL como el método `GET`, por lo tanto se pueden combinar ambos métodos, pero la realidad es que el método `POST` no se logra ver a menos que interceptemos el trafico como herramientas como `burpsuite` 

Tenemos que dar la importancia a notar cualquier cosa que tenga igual `(=)` y los valores después de dicho signo, y si podemos controlar ese valor podemos hacer que se comporte de maneras no esperadas haciendo las preguntas, que pasa si pasamos números en vez de letras, o numero negativos? 

# Comandos
- Uso básico
```powershell
.\feroxbuster\feroxbuster.exe -u https://0ab500150364377180cf99db00cc0046.web-security-academy.net/ -w 'C:\Users\Lenovo\Downloads\common.txt'
```

- 
# Payloads
En caso que no haya un archivo `robots.txt` usar diccionarios web recomendados que contengan palabras de potenciales rutas de archivos o carpetas comunes. 
1. [SecLists](https://github.com/danielmiessler/SecLists) mas en especifico empezar con la `Web-Content/common.txt`
2. Hacer `fuzzing` con diccionarios que puedan causar un 500 en respuesta del servidor
# Ejercicios

[[1.- Source code disclosure via backup files]]
[[2.- Information disclosure on debug page]]
[[3.- Information disclosure in version control history]]
[[4.- Information disclosure in error messages]]
# Referencias
https://portswigger.net/web-security/all-labs#information-disclosure

