# Manejo y Visualización de Datos con Python

## Marco Teórico
### Python

Python fue creado a finales de los años ochenta, por [Guido van Rossum](http://www.maestrosdelweb.com/introspectiva-guido-van-rossum-python/) en el Centro para las Matemáticas y la Informática en los paises bajos.
El nombre del lenguaje proviene de la adficion de su creador por los humoristas británicos Monty Python.

Python es un lenguaje de programación fácil de aprender, eficiente y con un enfoque a la programación orientada a objetos.
La facilidad de tipado, y su limpia sintaxis hace de Python un lenguaje para el desarrollo rapido de aplicaciones en diversas áreas y sobre la mayoría de las plataformas.

La filosofía de Python trata en que la sintaxis favorezca a que sea un código legible.

### JupyterHub

Es una aplicación web de código abierto que nos permite crear y compartir documentos con un enfoque al modulado estadístico.

### Bokeh

Es una libreria interactiva de Python que nos ayuda para presentacion de datos en navegadores. Es elegantem y nos permite crear graficas interactivas de manera sencilla.
Dentro de su [Guia de Usuario](https://bokeh.pydata.org/en/latest/docs/user_guide.html) podremos encontrar algunos ejemplos de gráficas con las que podemos tomar como ejemplares al querer usar esta librería.

### Pandas

Es una librería para Python, que nos permite la manipulación de datos y su análisis. Nos ofrece rápidas y flexibles estructuras y operaciones para el manejo de tablas numéricas, haciendolas más fáciles e intuitivas.

## Guía de Instalación

### Instalación con pip en Windows

Para la instalación de Jupyter, Bokeh y Pandas en windos tendremos que ir a la direccion en la que se ha instalado Python, por lo general de manera nativa se ubica en 

```cmd
cd C:\Users\local_user\AppData\Local\Programs\Python\Python36-32
```

Seguidamente nos dirigimos hacia la carpeta Scripts que se encuentra dentro del directorio de Instalación de Python

```cmd
cd Scripts
```
Una vez dentro podemos instalar los Scripts necesarios para el uso del presente trabajo.
Cada línea de comando debe ser ejecutada una vez terminada cada instalación de las librerias

```cmd
pip3 install jupyterhub
pip3 install bokeh
pip3 install pandas
```
### Instalación en Linux/Ubuntu

Para iniciar debemos estar seguros de que nuestro sistema esta actualizado, para esto ejecutamos el siguiente comando

```cmd
sudo apt-get update
```
Si queremos actualizar nuestro pip ejecutamos el siguiente comando

```cmd
pip3 install --upgrade pip
```

Una vez asegurados que esta acutalizado podemos instalar las 3 librerias desde el terminal con los comandos

```cmd
pip3 install jupyterhub
pip3 install --upgrade notebook
pip3 install bokeh
pip3 install pandas
```

## Bibliografía
   *  http://docs.python.org.ar/tutorial/3/real-index.html
   *  https://www.coursera.org/learn/aprendiendo-programar-python
   *  https://es.wikipedia.org/wiki/Python
   *  https://bokeh.pydata.org/en/latest/
   *  http://www.maestrosdelweb.com/introspectiva-guido-van-rossum-python/
   *  https://bokeh.pydata.org/en/latest/docs/user_guide.html
   *  https://github.com/bokeh/bokeh
   *  http://jupyter.org/
   *  http://jupyterhub.readthedocs.io/en/latest/quickstart.html
   *  https://github.com/jupyterhub/jupyterhub
   *  https://en.wikipedia.org/wiki/Pandas_(software)
   *  https://pandas.pydata.org/pandas-docs/stable/
   *  https://pandas.pydata.org/








