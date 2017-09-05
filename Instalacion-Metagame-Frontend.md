# Instalación Metagame-Frontend
## 1. Prerrequisitos
Para ejecutar el Metagame-Frontend es necesario tener instalado:
* NodeJS (Versión 6 o superior)
* NPM (Versión 3 o superior)

## 2. Instalación y uso

1. Dentro de la carpeta src/config/ debemos crear un archivo llamado environment.js siguiendo
como ejemplo environment_example.js, y modificar las siguientes variables de entorno:
- METAGAME_API: URL de Metagame-API (Por ejemplo: "http://localhost:5000")
- METAGAME_TOKEN: Token del proyecto en [Metagame-API](https://github.com/cientopolis/metagame-api/wiki/Instalacion-Metagame-API)
```
      Token token= “tk3nd3ej3mp106fbjhda789123”
```    
2. Finalmente, ejecutamos e instalará las dependencias dentro del proyecto:
```
     $ npm install && npm start
```
La aplicación correrá por defecto en el puerto 3000.
NOTA: Se recomienda no ejecutar la API y el frontend en el mismo puerto. Se puede ejecutar la API en otro puerto, ejecutando:
```
     $ rails server –p 5000
```