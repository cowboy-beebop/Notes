---
tags:
  - "#apt"
  - "#HackingWeb"
  - "#vulnerabilidades"
aliases:
  - vulns-web
---
# Definición
- Es una función del navegador que previene XSS y otras vulnerabilidades y se puede ver que no funcionaran algunos Payloads incluso si se ven inyectados en la web pero no se ejecutan eso debido a que tiene configurado como `script-src 'self'` lo cual significa que JS en linea o líneas de secuencia de comandos de JS se impiden en la aplicación web 
![[Pasted image 20260619195731.png]]
- Tiene relacion con ataques como XSS
# Impacto

# Remediación

# Herramientas
# PoC

# Metodología

- Si una web tiene la cabecera en la respuesta significa que lo implemento
- Si vemos que una web muestra el input que tenemos en nuestro control en la web, como por ejemplo en la UI y es susceptible a HTML injection tenemos que comprobar si se debe a que la web NO esta entendiendo que le estamos inyectando debido al CSP 
- Ver si podemos editar algún valor que se le este mandando al CSP, y ver si editándolo podemos verlo reflejado no solo en la web, si no en toda la respuesta, ver ejercicio 1 de CSP
![[Pasted image 20260619204845.png]]
- Algo a notar es que la política dice que `script-src: 'self'` lo cual es muy importante 
- NO siempre es posible evitarlo, pero si podemos manipular un valor que se vea reflejado en las cabeceras de CSP podríamos intentar anular el valor de dicha política y quitar la política `script-src 'self'` y cambiarla por `script-src-elem 'unsafe-inline'` para sobrescribir la fuente del script 
# Comandos

# Payloads
Enfocarse en el campo de token ya que tenia repercusión en el csp y sobrescribir la política
```javascript
https://0ab700a70463a7e783b4a57800a800ea.web-security-academy.net/?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

# Ejercicios
[[1.- Reflected XSS protected by CSP, with CSP bypass]]

# Referencias
https://book.hacktricks.xyz/pentesting-web/content-security-policy-csp-bypass


