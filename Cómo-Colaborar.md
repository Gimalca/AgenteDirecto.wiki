# Github y PullRequest

 Esta es una guía rápida para empezar a trabajar y colaborar con el repositorio principal a través de Pull Request con el proyecto AgenteDirecto.

## Links de utilidad
[_Trabajar con github y pullrequest_](https://youtu.be/T8Pl0odxBHc) _Video explicativo en youtube_   
[Guía Basica de git](http://rogerdudler.github.io/git-guide/index.es.html)    
[Presentacion](http://git.miguelnieva.com/#/287)

## Copiar repositorio 

 Al repositorio central de [AgenteDirecto](https://github.com/Gimalca/AgenteDirecto) no tendremos acceso, por ende debemos tener una copia en nuesta cuenta de github.

* Realizar fork del repositorio central ![fork](http://i.imgur.com/Da8LJQN.png)
* Clonar el proyecto en nuestra máquina 
```bash 
git clone git@github.com:tu-usuario/AgenteDirecto.git 
```
* Entramos al directorio 
```bash 
cd agentedirecto
```

## Ramas
 El proyecto utiliza 2 ramas _**master**_ y **develop**, para el [deployment](https://en.wikipedia.org/wiki/Software_deployment) en el servidor _producción_ y _desarrollo_ respectivamente. Por ende utilizaremos solo la rama _**develop**_ para mantener e integrar nuestro codigo

* Comprobamos la rama actual
```bash 
git branch 
```
* Cambiamos a la rama **_develop_**
```bash 
git checkout develop 
```

## Repositorio remoto
 Para actualizar los cambios del repositorio central [AgenteDirecto](https://github.com/Gimalca/AgenteDirecto), se debe agregar a nuestra configuracion con el nombre _**Upstream**_ .

* Agregamos el repositorio central
```bash 
git remote add upstream git@github.com:Gimalca/AgenteDirecto.git 
```
* Verificamos que se agregó el repositorio **_upstream_**
```bash 
git remote -v 
```

## Mantener cambios
 Para mantener y actualizar el avance en el código del proyecto debemos realizar **pull** al repositorio central **_upstream_** y push a nuestro repositorio personal **_origin_**
* Actualizar cambios desde **_upstream_**
```bash 
git pull upstream develop
```
* Enviar nuestros cambios a _**origin**_
```bash 
git push origin develop
```
## Integración al repositorio principal
 Una vez tengamos el código actualizado en nuestro repositorio personal podemos crear un **Pull request** en **_github_** para solicitar que se integre nuestro código al repositorio central.

 * Entramos en github a nuestro repositorio personal
 * Seleccionamos ![New Pullrequest](http://i.imgur.com/5ZqLmUW.png)  
 * Indicamos Repositorio de destino y Repositorio de origen al igual que la rama
![](http://i.imgur.com/f3tICPZ.png)
 * Creamos el pull request 
  ![](http://i.imgur.com/VvK6Avp.png)


 

 






 