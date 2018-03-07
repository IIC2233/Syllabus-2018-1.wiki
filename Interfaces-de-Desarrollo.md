> Basado en el tutorial para IIC2233 (semestre 2015-2) por Patricio López Juri ([@mrpatiwi](https://github.com/mrpatiwi))

> Cualquier duda sobre instalación, abre una [**issue en el foro**](../issues/new?labels=Setup&body=-%20**Sistema%20Operativo%3A**%0A-%20**Programa%20a%20instalar%3A**%0A%0A-%20Foto%20del%20error%3A%0A%0A-%20Descripci%C3%B3n%20del%20problema%3A)

Esta guía aun se encuentra en construcción y ante cualquier error/duda que tengas **¡no dudes en avisarnos a través del foro!** 

## [Atom](https://atom.io/)

### Windows

Descarga [el instalador más reciente](https://github.com/atom/atom/releases/latest) disponible.

Personalizando Atom:
```
echo "Para avisarnos y corregirnos el código"
pip install --upgrade pylint pep8 flake8

echo "Lo integramos con Atom"
apm install linter linter-pylint linter-pep8 linter-flake8

echo "Para poder ejeutar código"
apm install script

echo "Para autocompletar mientras programamos"
apm install autocomplete-python

echo "Embellecedor de código cada vez que guardamos"
pip install --upgrade autopep8
apm install atom-beautify
```

### macOS

Descarga [el instalador más reciente](https://github.com/atom/atom/releases/latest) disponible.

Si tienes brew disponible:
```
brew cask install atom
```

Personalizando Atom:
```
# Para avisarnos y corregirnos el código
pip3 install --upgrade pylint pep8 flake8

# Lo integramos con Atom
apm install linter linter-pylint linter-pep8 linter-flake8

# Para poder ejecutar código
apm install script

# Para autocompletar mientras programamos
apm install autocomplete-python

# Embellecedor de código cada vez que guardamos
pip3 install --upgrade autopep8
apm install atom-beautify
```

### Linux

* Si tienes una distribución Debian-*Like*: Sigue las instruccíones del [repositorio oficial](https://github.com/atom/atom#debian-linux-ubuntu)
* Si tienes una distribución Arch-*Like*: 
```
yaourt -S atom-editor
```

Personalizando Atom:
```
# Para avisarnos y corregirnos el código
sudo pip3 install --upgrade pylint pep8 flake8

# Lo integramos con Atom
sudo apm install linter linter-pylint linter-pep8 linter-flake8

# Para poder ejeutar código
sudo apm install script

# Para autocompletar mientras programamos
sudo apm install autocomplete-python

# Embellecedor de código cada vez que guardamos
sudo pip3 install --upgrade autopep8
sudo apm install atom-beautify
```

### Uso de Atom

Lo principal es saber abrir la Paleta de Comandos con `CTRL+SHIFT+P` (`⌘+SHIFT+P` en macOS) porque aquí podemos ejecutar casi todos los comandos disponibles buscándolos como texto.

Para ejecutar un archivo `.py` tienes que presionar `CTRL+SHIFT+B` en Windows, `CTRL+I` en Linux o `⌘+I` en macOS.