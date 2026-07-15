# Basica

La sintaxis básica es aquella presente en todas las herramientas que usan Markdown.
Títulos / encabezados de hasta 6 niveles
Líneas divisorias
Formatos de texto negrita, cursiva y código (y sus combinaciones)
Listas ordenadas (numeradas) o desordenadas (bullet list)
Citas, bloques de citas y sus combinaciones con otros elementos Markdown
Enlaces a sitios web e imágenes externas anidadas
Enlaces a encabezados internos e imágenes locales anidadas

# Encabezados de nivel 1
Buena practica dejar un espacio en blanco entre los dos lados del encabezado, para evitar que se vea muy junto

## Encabezado nivel 2

### Encabezado nivel 3

#### Encabezado nivel 4 

##### Encabezado 5

###### Encabezado 6

---
Divisor para separar 2 zonas, ver como se ve arriba, combinar divisor con texto es un encabezado nivel 1

Hola
---

De ahi la importancia de dejar hueco con las cosas que estamos escribiendo

Formatos de texto ***negrita**, *cursiva*, _curisva_, `codigo`
Podemos hacer combinaciones  _**cursivagrita**_ PERO NUNCA SE PUEDE COMBINAR CODIGO con nada 

Para separar un algo es con doble espacio (nos da un salto de linea en la visualizacion) o dos enters

Aqui el segundo espacio

Si tenemos un parrafo muy muy largo, si escribimos 2 espacios y un salto de linea iniciara otra linea

- Listas ^b122e7
- Desordenadas como estas

1. O listas ordenadas como esta
2. Parte II
3. Parte III las lineas ordenadas solo muestra numeros consecutivos
4. NO ES POSIBLE CREAR UNA LISTA ORDENADA CON LETRAS 

* Igual se pueden crear con asteriscos PERO NO es recomendable 

> Citas son texto "citado" se puede ver como una "contestacion" o referenciado en algun lado 
> Cita textual se escribe debajo pero necesitamos dejar doble espacio

> > Citas dentro de citas
> > > Citas internas 2 
> > 
> >  Podemos meter en las citas codigo pero en obsidian no se renderiza pero en callouts SI SE PUEDE METER BLOQUES DE CODIGO
> >  ```
> >  hola que tal
> >  ```

Callouts:

> [! INFO] 
> Esta es una informacion muy relevante en github se vera con color diferente

> [!IMPORTANTE]
>  Esta es una informacion IMPORTANTE

> [! WARNING] 
> Esto es un warning!

Los colores depende del sabor del markdown que use la plataforma en markdown estandar no funciona o no se vera bien

Callouts con bloque de codigo

> [! WARNING] Titulo personalizado pero con el tipo de warning
> Esto es un warning!
> ```python
>print("Hola mundo")
> ```





Los enlaces se escriben como se muestran a continuacion
www.google.com
[Enlace a google](www.google.com)

Igualmente los enlaces puedes referenciarlos a el contenido de la pagina

Volver a encabezado 1 [H1](#Basica) pero en obsidian tendremos que usar los suyos propios

Volver al encabezado 1 en forma de obsidian [[Sintaxis Markdown (MD)#Encabezados de nivel 1|sinxtaxis]]


Agregar ficheros multimedia, el nombre que se pone es el que se pondra cuando NO se encuentre el recurso
![logo obsidian internet](https://upload.wikimedia.org/wikipedia/commons/1/10/2023_Obsidian_logo.svg)




# Extendida

~~Texto tachado~~

==Texto subrayado==

Listas de tareas (listas con checkboxs) por lo general permiten cambiarlo a traves de la interfaz

- [ ] Tarea 1 
- [ ] Tarea 2
- [x] Tarea 3

Existen tablas y deben tener el mismo formato, fila de cabeceras, separador y ya tenemos la tabla, no es necesario tener el mismo formato en toda la fila, lo unico necesario es que las plecas (|) se asocian y el espacio que hay no influye, igualmente se puede hacer el alineamiento que puede tener dentro de las cajas

|      A      | B   |     |
| :---------: | --- | --- |
| aaaaaaaaaaa |     |     |
|             |     |     |

 Se pueden agregar bloques de codigo 
 ```python
#Esto es un bloque de codigo
print("Hello world")
 ```

Mermaid, permite renderizar un diagrama con codigo

```mermaid

flowchart TD
    A[Christmas] -->|Get money| B(Go shopping)
    B --> C{Let me think}
    C -->|One| D[Laptop]
    C -->|Two| E[iPhone]
    C -->|Three| F[fa:fa-car Car]
  
```

[Editor online del mermaid](https://mermaid.live)


Notas al pie, funcionan como los enlaces, pero podemos usar un identificador
# Sintaxis de HTML

Markdown es compatibile con html
<img alt="Static Badge" src="https://img.shields.io/badge/:badgeContent">

Version markdown igual
![Static Badge](https://img.shields.io/badge/:badgeContent)

Podemos insertar videos de youtube como iframes y reproducir desde el mismo entorno
<iframe width="1406" height="791" src="https://www.youtube.com/embed/N04rpmCptik" title="" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Casi cualquier cosa se puede meter con HTML, pero no con CSS y JS entonces casi las comunes sintaxis de HTML van a funcionar aqui

Sí, puedes extender Markdown aún más, porque Markdown puede interpretar código HTML.
Esto se debe al origen del propio Markdown, cuyo nacimiento surge a partir de la necesidad de crear una forma más simple de crear código HTML que fuera mucho más legible para los desarrolladores.
Por tanto, su misma naturaleza lo hace compatible con HTML, aunque no con todos sus elementos -etiquetas-, ya que es evidente que HTML ofrece muchísima más complejidad que Markdown. El código HTML compatible es aquel que refleja alguno de los elementos mencionados en los vídeos anteriores (<b>, <code>, <table>…) o bien, elementos contenedores (<p>, <div>, <iframe>…).
Cabe destacar que, precisamente por esa mayor complejidad, es posible crear contenido Markdown más complejo gracias a código HTML que supere esa limitación de la sintaxis Markdown; por ejemplo, puedes crear tablas con celdas combinadas en HTML y usar ese código en un documento Markdown, que solo permite crear tablas simples.

