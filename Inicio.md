Bienvenido al proyecto de Panamá

## Errores conseguido en el desarrollo del proyecto
En la configuración del menu, con NAV, conseguimos el problema de que los enlaces con la etiqueta **`<a href=""></a>`**, solo funciona para navegar dentro de la página, sin embargo para enlace de páginas externas no funcionama, para ello encontramos esta solución:  **`<a href="#" onClick="window.open('http://www.yahoo.com', '_blank')">test</a>`**, agregamos onClick dentro de **`<a>`** además de window.open, es decir se tuve que utilizar las herramientas de Jquery.

## ## 


