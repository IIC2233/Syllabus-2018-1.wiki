> Basado en el tutorial para IIC2233 (semestre 2015-2) por Patricio López Juri ([@mrpatiwi](https://github.com/mrpatiwi))

> Cualquier duda sobre instalación, abre una [**issue en el foro**](../issues/new?labels=Setup&body=-%20**Sistema%20Operativo%3A**%0A-%20**Programa%20a%20instalar%3A**%0A%0A-%20Foto%20del%20error%3A%0A%0A-%20Descripci%C3%B3n%20del%20problema%3A)

Ante cualquier error/duda que tengas **¡no dudes en avisarnos a través del foro!** 

Una vez que termines las instalaciones recuerda revisar que puedes usar los programas desde consola y que la versión de Python es la correcta: `3.6.x`

Puedes verificar la versión de python con los siguientes comandos:

```
python -V
```

```
python3 -V
```

## [Git](https://git-scm.com/)

Git es un sistema distribuido de **control de versiones**, pero no te preocupes ahora. Durante la primera semana de clases tendremos una ayudantía de Git y aprenderás qué es, para qué sirve y cómo usarlo. Por ahora: a instalar!

### Windows 

Puedes descargar el instalador directamente desde la página de [Git](https://git-scm.com/).

### Linux

Es posible que ya esté instalado, pero por si acaso...

* Si tienes una distribución Debian-*Like*:
```
sudo apt-get install git
```
* Si tienes una distribución Arch-*Like*:
```
sudo pacman -S git
```

### Mac OSX

Viene instalado por defecto :grin:

### Configuración de Git
```
# Para evitar ingresar nuestros datos una y otra vez...
git config --global user.name "NOMBRE APELLIDO"
git config --global user.email correo@foo.com

# Habilitamos los colores
git config --global color.ui auto
```


## [Python 3.6.x](https://www.python.org/)

Recomendamos **remover la versión de Python usada en Introducción a la Programación**. En este curso usaremos Python 3.6 :snake:

### Windows

Otra vez, confiaremos en [el instalador que nos ofrece Python en su página](https://www.python.org/downloads/)

Instalaremos algunas de las librerías que usaremos en el curso
```
pip install --upgrade simpy
pip install numpy
pip install --upgrade matplotlib
```

### Linux

Nuevamente, es posible que ya tengas Python instalado, pero por si acaso...

* Si tienes una distribución Debian-Like:
```
sudo apt-get install python3 python3-pip
```
* Si tienes una distribución Arch-Like:
```
sudo pacman -S python python-pip
```
* Si eres usuario de Ubuntu:
```
sudo apt-get install libfreetype6-dev libxft-dev
```
Instalaremos algunas de las librerías que usaremos en el curso
```
sudo pip3 install --upgrade simpy
sudo pip3 install --upgrade numpy
sudo pip3 install --upgrade matplotlib
```

### Mac OSX

Para instalar Python, podemos usar **preferentemente** Homebrew:

```
brew install python3
```

Para evitar problemas de versiones, se puede usar [el instalador que nos ofrece Python en su página](https://www.python.org/downloads/)

Instalaremos algunas de las librerías que usaremos en el curso
```
pip3 install --upgrade simpy
pip3 install --upgrade numpy
pip3 install --upgrade matplotlib
```

## [PyQt5](http://pyqt.sourceforge.net/Docs/PyQt5/)

Llegado el momento, te pediremos usar y desarrollar interfaces gráficas, para lo que usaremos esta librería.

## Windows

Puedes usar `pip` para instalar PyQt5 en Windows.

```
pip3 install pyqt5
```
Para obtener QtDesigner (para Windows viene por separado):
```
pip3 install pyqt5-tools
```

## Linux

* Si tienes una distribución Debian-Like
```
sudo apt-get install python3-pyqt5
```
* Si tienes una distribución Arch-Like
```
sudo pacman -S python-pyqt5
```

## Mac OSX

Brew nos dará una mano (el archivo es pesado y toma un tiempo en instalarse):

```
brew install pyqt5 --with-python3
```

## Configuración de PyQt5

Solo tenemos que revisar que podamos importarlo para verificar que se instaló correctamente:

```python
import PyQt5
```