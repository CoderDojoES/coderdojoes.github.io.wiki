# Añadir contenido

> En esta entrada de la wiki te enseñamos como añadir contenido a la web de la Asociación CoderDojo España.

En primer lugar deberás hacer un fork del proyecto para tenerlo en tu cuenta de GitHub. Observarás que tienes una copia idéntica en tu cuenta accediendo a la siguiente URL. 

```sh
https://github.com/tu_nombre_de_usuario/coderdojoes.github.io
```
A continuación, deberás añadir nu nuevo archivo dentro de la carpeta _dojos con el nombre del dojo. Dentro del mismo deberás seguir el formato que aparece a continuación:
```sh
---
layout: dojo
category: dojos

meta:
    title: Nombre del dojo
    description: Descripción de 140 caracteres
    keywords: palabras, claves, separadas, por comas
    image: /_dojos/nombre/nombre.jpg
---

Escribe aquí los párrafos del artículo.

![](/_dojos/nombre/nombre-imagen.jpg)
```

Fíjate que para añadir las imágenes, deberás subirlas dentro de la carpeta ```/nombre/```. 

Una vez finalizado, realiza una Pull Request para que se publique el contenido en la web del proyecto.