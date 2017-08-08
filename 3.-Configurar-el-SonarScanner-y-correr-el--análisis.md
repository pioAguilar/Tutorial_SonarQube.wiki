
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

