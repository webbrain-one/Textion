<div align="center">
  
  [![CodeFactor](https://www.codefactor.io/repository/github/unsignd/textion/badge)](https://www.codefactor.io/repository/github/unsignd/textion)
  
  <img src="./Textion.png" style="width: 100px; height: 100px;">
</div>

# Textion
Textion es un módulo de javascript para animación de texto.<br>
Añade animación de texto sin afectar tu código.

<img src="./examples/data/textionGIF.gif">

## Instalación
```
npm install textion
```
```
yarn add textion
```

## Uso
Descarga el archivo js en la carpeta dist o usando npm.<br>
E inclúyelo.

```html
<script src="path/textion.js"></script>
```
Para usar Textion, añade la clase 'textion' a los elementos de texto.
```html
<p class="textion"></p>
```
Luego añade las opciones que quieras utilizar en la lista de clases de los elementos de texto.

### Lista de Opciones
|Nombre de Clase|Por defecto|Descripción|
|-|-|-|
|`timeout-{number}`|0|La latencia antes de que comience la animación. (ms)|
|`interval-{number}`|65|El intervalo del bucle de animación. (ms)|
|`repeat-{number}`|2|El número de cambios de caracteres.|
|`lerpSpeed-{number}`|4 / `{timeout.number}`|La velocidad de cambio de opacidad en la función lerp|
