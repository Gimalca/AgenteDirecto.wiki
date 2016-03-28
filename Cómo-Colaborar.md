# Github y PullRequest

 Esta es una guía rápida para empezar a trabajar y colaborar con el repositorio principal a través de Pull Request con el proyecto AgenteDirecto.

## Links de utilidad
[_Trabajar con github y pullrequest_](https://youtu.be/T8Pl0odxBHc) _Video explicativo en youtube_   
[Guía Basica de git](http://rogerdudler.github.io/git-guide/index.es.html)    
[Presentacion](http://git.miguelnieva.com/#/287)

## Copiar repositorio 

 Al repositorio central de [AgenteDirecto](https://github.com/Gimalca/AgenteDirecto) no tendremos acceso, por ende debemos tener una copia en nuesta cuenta de github.

1. Realizar fork del repositorio central ![fork](http://i.imgur.com/Da8LJQN.png)
2. Clonar el proyecto en nuestra máquina 
```bash 
git clone git@github.com:tu-usuario/AgenteDirecto.git 
```
3. Entramos al directorio 
```bash 
cd agentedirecto
```

## Ramas
 El proyecto utiliza 2 ramas **master** y **develop**, para el [deployment](https://en.wikipedia.org/wiki/Software_deployment) en el servidor _producción_ y _desarrollo_ respectivamente

1. Comprobamos la rama actual
```bash 
git branch 
``
2. Cambiamos a la rama _develop_
```bash 
git checkout develop 
``


 