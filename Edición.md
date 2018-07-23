# Añadir contenido

> En esta entrada de la wiki te enseñamos como añadir contenido a la web de la Asociación CoderDojo España.

En primer lugar deberás hacer un fork del proyecto para tenerlo en tu cuenta de GitHub. Observarás que tienes una copia idéntica en tu cuenta accediendo a la siguiente URL. 

```sh
https://github.com/tu_nombre_de_usuario/coderdojoes.github.io
```
A continuación, deberás añadir nu nuevo archivo dentro de la carpeta _post, de forma similar a los que aparecen, es decir, añadiendo el año, mes, día y alias del artículo. Dentro del mismo deberás seguir el formato que aparece a continuación:
```sh
---
layout: post
category: dojos

# Propiedades del artículo
intro_title:  CoderDojo Murcia
intro_image: /images/dojos/coderdojo-murcia.png
intro_desc: Club gratuito de programación y robótica en Murcia organizado por la Asociación Programo Ergo Sum.
---

# Título del artículo

Escribe aquí los párrafos del artículo.

![](/images/dojos/nombre-imagen.jpg)
```

Fíjate que para añadir las imágenes, deberás subirlas dentro de la carpeta ```/images/dojos```. 

Una vez finalizado, realiza una Pull Request para que se publique el contenido en la web del proyecto.