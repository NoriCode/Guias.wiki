## El Documento
* Mantener los documentos CSS al minimo
* Nombrar con **minusculas**, un nombre corto como "estilo.css", usar un **guion como único separador** en caso que el CSS sea parte de una sección o modulo: "estilo-admin.css"
* Mantener el archivo CSS principal in la raíz relativa del documento (pej. /wp-content/tema/estilo.css) y otras hojas de estilo en directorio "pej. tema/css/"

### Antes de comenzar debemos entender la terminología de la sintaxis
Un bloque se compone de selectores y reglas **(todo en minúsculas)**
![sintaxis](http://i.imgur.com/MifAbif.png)

## Orden de Bloques

```css
/* Declarar @imports */

/* Declarar elementos HTML */

/* Clases y IDs relacionados a: Header */

/* Contenidos, Sidebar y Artículo */

/* Footer, modals y Objetos dinámicos */

/* Media queries */

```
## Sintaxis del Bloque
Al declarar un bloque se debe seguir un orden dividido en:
1. Posición
1. Display y Dimensiones
1. Tipografía
1. Estética

```css
.bloque-orden {
  /* Posición */
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 100;

  /* Display */
  display: block;
  float: right;
  width: 100px;
  height: 100px;
  margin: 0 auto;
  padding: 15px;
  box-sizing: border-box;
  transfom: scale(2);

  /* Tipografía */
  font: normal 13px "Helvetica Neue", sans-serif;
  line-height: 1.5;
  color: #333;
  text-align: center;
  text-transform: uppercase;

  /* Estética */
  background-color: #f5f5f5;
  border: 1px solid #e5e5e5;
  border-radius: 3px;
  opacity: 1;
  transition: all 0.2s;
  animation: jump 5s infinite linear
}
```
## Nombres
* Los nombres de Ids y Clases deben estar en minúsculas

## Media queries
Ordenados de mayor a menor resolusion y solo con la propiedad *"max-width"*