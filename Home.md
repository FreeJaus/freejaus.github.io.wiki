<!--- Welcome to the freejaus.github.io wiki! -->

Bienvenida al directorio de [[FreeJaus|http://freejaus.com]], nodo de la red donde se expone el conjunto de páginas que componen el proyecto, donde consultar qué dominios la forman, quiénes gestionan cada uno y cómo se relaciona el contenido de los mismos.

NOTA: mientras se pone a punto la estructura básica, se dispone de un curso en [MoodleTIC](http://moodletic.ehu.es/moodle/course/view.php?id=2540) para coordinación con miembros que dispongan de LDAP de la [[UPV/EHU|http://www.ehu.es]].

La estructura se divide funcionalmente en:

* **[[freejaus.com|http://freejaus.com]]**: acceso principal al espacio, donde se presenta muy brevemente el proyecto en una página única. Alojada en un VPS, está escrita en HTML + CSS + JS utilizando [[Bootstrap a través de CDN|http://www.bootstrapcdn.com/]] y la API de [[Google Fonts|https://www.google.com/fonts]], buscando un diseño responsive e interactivo.
* **[[news.freejaus.com|http://news.freejaus.com]]**: acceso al resumen de versiones/noticias de todos los proyectos/eventos. Alojada también en un VPS, técnicamente la solución inicial consiste en una instalación de [[WordPress|https://wordpress.org/]] personalizada. Con el avance del [[GEA WebMod|http://forja.freejaus.com/gea-webmod/]] las aportaciones se irán incorporando hasta disponer de una solución a medida.

[[Más información|VPS]] sobre las páginas alojadas en el VPS.

* **[[forja.freejaus.com|http://forja.freejaus.com|]]**: punto de encuentro para el conjunto de las herramientas técnicas que dan soporte a cada proyecto. Es la página principal donde consultar la evolución de los proyectos, además del acceso al listado completo de éstos. La solución inicial consiste en una 'Organization' en [[GitHub|http://github.com]] que agrupa varios proyectos, cada uno de ellos con control de versiones, gestión de bugs, gestión de peticiones, documentación dinámica y espacio web para alojar una página en HTML o [[Jekyll|http://jekyllrb.com/]] (escrito en [[Ruby|https://www.ruby-lang.org]]).

[[Más información|Forja]] sobre la forja y los proyectos alojados.

***
Entre las diferentes páginas que componen la red de [[FreeJaus|http://freejaus.com]] se incorporan subdominios y redirecciones para contar con un conjunto de direcciones en un espacio común. A continuación se expone el listado de equivalencias implementadas y aquellas previstas (entre paréntesis las que no se muestran en la barra de direcciones):

**Implementadas**
  * http://forja.freejaus.com (http://freejaus.github.io)
    * Por extensión, funciona `forja.freejaus.com/proyecto`
  * http://wiki.freejaus.com (http://freejaus.com/wiki)
  * http://news.freejaus.com (http://freejaus.com/news)

**Previstas**
  * github.freejaus.com -> (github.com/FreeJaus)
    * Por extensión, github.freejaus.com/proyecto
  * forms.freejaus.com
  * formacion.freejaus.com (freejaus.com/formacion)
  * investigacion.freejaus.com (freejaus.com/investigacion)
  * transferencia.freejaus.com (freejaus.com/transferencia)

Es posible que los cambios realizados tarden en propagarse o que no funcionen en todas las condiciones. Mientras se soluciona la incidencia, puedes consultar [[aquí|Nameservers-y-.htaccess]] la última información sobre las configuraciones aplicadas.
***
Además de los dominios propios, [[FreeJaus|http://freejaus.com]] tiene presencia en algunas de las redes sociales más utilizadas y las soluciones acordes a los valores del espacio.
* [Twitter](twitter.com/freejaus): cuenta de usuario
* [Youtube](https://www.youtube.com/user/FreeJaus): cuenta de organización y canal
* [Google+](https://plus.google.com/105506343670425158465): perfil de usuario y página de organización
* [Vimeo](https://vimeo.com/FreeJaus): cuenta de usuario
* [Ikasletxea](http://www.ehu.es/es/web/ikasletxea/freejaus): texto de presentación
