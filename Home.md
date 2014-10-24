Welcome to the freejaus.github.io wiki!

NOTA: mientras se pone a punto la estructura básica, se dispone de un curso en [MoodleTIC](http://moodletic.ehu.es/moodle/course/view.php?id=2540) para coordinación con miembros que dispongan de LDAP de la UPV/EHU.

## Estructura telemática

Se divide funcionalmente en:
* **Principal**: acceso principal al espacio, donde se recogen las últimas versiones/noticias de todos los proyectos/eventos.
* **Forja**: repositorio, control de versiones, gestión de bugs, gestión de peticiones, documentación dinámica.
* **Social**: integración en las redes sociales más utilizadas y las soluciones acordes a los valores del espacio.

NOTA: para facilitar la disposición de un diseño homogéneo en todos los espacios, se utilizan plantillas basadas en [Bootstrap](http://getbootstrap.com), dada su extensión y facilidad de uso.

### Dominios

Se incorporan subdominios y redirecciones en los diferentes espacios para contar con un conjunto de direcciones en un espacio común.

Listado de equivalencias (entre paréntesis las que no se muestran en la barra de direcciones)
* Implementadas
  * [forja.freejaus.com](forja.freejaus.com) ([freejaus.github.io](freejaus.github.io))
    * Por extensión, funciona `forja.freejaus.com/proyecto`
  * [wiki.freejaus.com](wiki.freejaus.com) ([freejaus.com/wiki](freejaus.com/wiki))
* Pendientes
  * github.freejaus.com -> [github.com/FreeJaus](github.com/FreeJaus)
    * Por extensión, github.freejaus.com/proyecto
  * events.freejaus.com
  * forms.freejaus.com
  * formacion.freejaus.com (freejaus.com/formacion)
  * investigacion.freejaus.com (freejaus.com/investigacion)
  * transferencia.freejaus.com (freejaus.com/transferencia)

### Página principal

* Dominios: .com, .es, .eu, .info, .net, .org [1 año cyberneticos, pdte conf 225-54.35 antes 2014/11/15]
* Alojamiento: cuenta gratuita en Hostinger (solo con .com) [inicialmente, pdte 175 antes 2014/11/15]
* Cuentas de correo:
  * sólo con .com [inicialmente, pdte añadir el resto]
  * gmail: como almacen/backup
* Aplicaciones/Servicios:
  * Gestor de portal: wordpress [inicialmente, pdte ruby]
  * Gestor de documentación: dokuwiki [inicialmente, pdte valorar integración]
* Grupos de usuarios: -
* BackUp: considerar la asignación de uno o varios equipos de respaldo que hagan copia ¿?semanal por ftp/ssh

### Forja

[GitHub](https://github.com) es un servicio basado en el sistema de control de version [Git](http://git-scm.com/) y el framework [Ruby on Rails](http://rubyonrails.org/), que ofrece gratuitamente para proyectos abiertos todas las [herramientas](https://guides.github.com/) necesarias para el desarrollo colaborativo de código:
* Repositorio Git
* Gestión de problemas
* Wiki
* Página web escrita en HTML o con una versión [limitada](http://www.sitepoint.com/jekyll-plugins-github/) de [Jekyll](http://jekyllrb.com/) (un generador de sites estáticos escrito en [Ruby](https://www.ruby-lang.org)) [[JeKyll con Bootstrap](http://www.techrepublic.com/article/build-full-featured-sites-with-jekyll-bootstrap-and-github/)]

Puesto que cubre las necesidades de la mayoría de proyectos contemplados, y tratándose de una plataforma con gran incidencia en el movimiento denominado maker (acorde a la filosofía del espacio), se externaliza este servicio. Se ha creado la siguiente estructura:

* Organización Open Source: [github.com/FreeJaus](https://github.com/FreeJaus/)
  * (team) [Owners](https://github.com/orgs/FreeJaus/teams/owners): gestión
  * (repository) [FreeJaus.github.io](https://github.com/FreeJaus/freejaus.github.io): página central de la forja de FreeJaus
  * [github.com/FreeJaus/GEA-RFuC](https://github.com/FreeJaus/gea-rfuc): forja del Grupo de Experimentación Autónoma RFuC
    * (team) [gea-rfuc](https://github.com/orgs/FreeJaus/teams/gea-rfuc): colaboración
    * (team) [gea-rfuc-din](https://github.com/orgs/FreeJaus/teams/gea-rfuc-din): dinamización
    * (branch) [gh-pages](https://github.com/FreeJaus/gea-rfuc/tree/gh-pages): página web del GEA-RFuC: [FreeJaus.github.io/gea-rfuc](https://FreeJaus.github.io/gea-rfuc)
  * [github.com/FreeJaus/GEA-WebMod](https://github.com/FreeJaus/gea-webmod): forja del Grupo de Experimentación Autónoma WebMod
    * (team) [gea-webmod](https://github.com/orgs/FreeJaus/teams/gea-webmod): colaboración
    * (team) [gea-webmod-din](https://github.com/orgs/FreeJaus/teams/gea-webmod-din): dinamización
    * (branch) [gh-pages](https://github.com/FreeJaus/gea-webmod/tree/gh-pages): página web del GEA-RFuC: [FreeJaus.github.io/gea-webmod](https://FreeJaus.github.io/gea-webmod)

**ToDO**
 * Integración en la página principal para visibilizar las páginas y/o wikis o parte de ellas.
 * BackUp considerar la asignación de responsables por cada repositorio que hagan copias periódicas de todas las ramas.

### Social

* [Twitter](twitter.com/freejaus): cuenta de usuario
* [Youtube](https://www.youtube.com/user/FreeJaus): cuenta de organización y canal
* [Google+](https://plus.google.com/105506343670425158465): perfil de usuario y página de organización
* [Vimeo](https://vimeo.com/FreeJaus): cuenta de usuario
* [Ikasletxea](http://www.ehu.es/es/web/ikasletxea/freejaus): texto de presentación

**ToDo**

SEO en profundidad, aplicación de los contenidos del curso [Actívate!](http://www.google.es/landing/activate/)