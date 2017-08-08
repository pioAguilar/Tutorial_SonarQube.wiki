# Configurar el servidor y scanner SonarQube 

Son parámetros como dirección, puerto, endpoint, DB, etc. del servido,
Se configuran en el archivo `...\sonarqube-5.6.6\conf\sonar.properties`
Si se dejan los parámetros por default, el servidor correrá desde la dirección: http://localhost:9000

## Parámetros para el servidor SonarQube
No es necesario cambiarlos
Algunos parámetros del servidor de SonarQube son 

Dirección `sonar.web.host=127.0.0.1`<br> 
Ruta `sonar.web.context=/sonar`<br>
Puerto `sonar.web.port=9000`<br><br>

Una vez hecho esto, corremos el servidor con los ejecutables que vienen en el directorio de SonarQube, según el sistema operativo a usar:<br>
**Linux/ macOs (correr como root):** <br>
`cd ...\sonarqube-5.6.6\bin\linux-x86-64`<br>
`chmod +x sonar.sh`<br>
`./sonar.sh`<br>

**Windows (correr como Administrador):**<br>
`...\sonarqube-5.6.6\bin\windows-x86-64\InstallNTService.bat`<br>
`...\sonarqube-5.6.6\bin\windows-x86-64\StartNTService.bat`<br>
`...\sonarqube-5.6.6\bin\windows-x86-64\StartSonar.bat`<br><br>

de esta forma, estaremos corriendo el servidor y se debería ver una página corriendo en local en la siguiente dirección:
http://localhost:9000/


***

## Configuración del SonnarScanner

Para configurar los parámetros de escaneo, se debe editar el archivo de SonarScanner  `...\sonar-scanner-x.x-linux-windows\conf\sonar-scanner.properties`

El archivo se configura según el proyecto a escanear, los parámetros por default vienen comentados con su valor y si son cambiados deben habilitarse y especificar su valor. 
(Los ímbolos `#` son un ,comentario como en bash)
#----- Default SonarQube server<br>
`#sonar.host.url=http://localhost:9000`<br>

`# Metadata requerida del proyecto`<br>
`sonar.projectKey=clave_del_proyecto`<br>
`sonar.projectName=Nombre_Proyecto`<br>
`sonar.projectVersion=1.0`<br>

Directorio del proyecto (la ruta debe ser relativa): `sonar.sources=app` <br>

`#Codificación del proyecto`
`#sonar.sourceEncoding=UTF-8`<br>

`# Parametros adicionales  ` <br>
: Lenguaje de programación `sonar.language=java`

