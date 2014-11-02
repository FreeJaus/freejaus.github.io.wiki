### CNAMEs en el alojamiento
    www & freejaus.com
    forja & freejaus.github.io

### Fichero CNAME en git@freejaus.github.io
    forja.freejaus.com

### .htaccess en la raíz
    RewriteEngine on
    RewriteRule ^(.*)$ /landing/$1 [L]

### .htaccess en /landing
    RewriteBase /
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)\.(gif|jpg|png|jpeg)$ /landing/img/$1.$2 [NC]

### .htaccess en el subdirectorio de instalación de wordpress (/news) con un subdominio news.freejaus.com configurado en el alojamiento
    # BEGIN WordPress
    <IfModule mod_rewrite.c>
    # This configuration corresponds to non sub-domain setup
    #RewriteEngine On
    #RewriteBase /news/
    #RewriteRule ^index\.php$ - [L]
    #RewriteCond %{REQUEST_FILENAME} !-f
    #RewriteCond %{REQUEST_FILENAME} !-d
    #RewriteRule . /news/index.php [L]
    # This configuration corresponds to sub-domain setup
    RewriteEngine On
    RewriteBase /
    RewriteRule ^index\.php$ - [L]
    RewriteRule ^wp-admin$ wp-admin/ [R=301,L]
    RewriteCond %{REQUEST_FILENAME} -f [OR]
    RewriteCond %{REQUEST_FILENAME} -d
    RewriteRule ^ - [L]
    RewriteRule ^(wp-(content|includes).*) $1 [L]
    RewriteRule ^(.*\.php)$ wp/$1 [L]
    RewriteRule . index.php [L]
    </IfModule>
    # END WordPress

NOTA: La página funciona correctamente, habiendo indicado en la configuración de Wordpress que freejaus.com/news/ es el directorio de la instalación y news.freejaus.com el subdominio asociado. Sin embargo, al acceder a wp-admin o wp-loogin, la dirección pasa al formato de directorio, desapareciendo el dominio. No hay problema de usabilidad, pero no deja de ser curioso el cambio.

NOTA: Tanto en el caso de la wiki como en wordpress los dominios funcionan, pero si se accede a través de freejaus.com/directorio no se reescribe el subdominio.

favicon.ico