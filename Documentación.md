# Recursos y documentación correspondientes a todo el desarrollo del proyecto.

## Trabajo en equipo

:small_orange_diamond: **Tablero de Sprint Retrospectives de 2024**

En éste [link](https://www.figma.com/board/ZfpverBXow4xSbDdRhk9jG/Retrospective-One-Drop-Mobile-App---2024?node-id=1208-1116&t=emKHrHP7j8mpNw4j-0) se puede acceder al Tablero de Sprint Retrospective del 1º semestre de 2024. Decidimos realizar Retrospectives cada 2 sprints.


## Documentación

:small_orange_diamond: **Documento IEEE 830 correspondiente a TODO el proyecto**

En éste [link](https://docs.google.com/document/d/1osBcaCYlugKHNrzTfUBZit3BKx4n_ulV/edit) pueden consultar el Documento de Especificación de requisitos de software de nuestra app.


## Correspondiente al servidor
:small_orange_diamond: **Lenguaje y framework**
 Para la version "final" del producto se decidio migrar todo el servidor de Python-Django, usado inicialmente, a Java con Spring debido a que los integrantes del grupo teniamos mayor afinidad. Ademas, debido a cambios en los requerimientos, era necesario realizar algunas mutaciones en la parte central, en la logica de negocio, lo que implicaba grandes modificaciones. Es por estas razones que se determino que el mejor curso de accion era migrar todo a Java 17 con Spring 3. Este nuevo servidor comparte gran cantidad de endpoints con la version anterior, sin embargo se realizo un ordenamiento y segregacion, teniendo en cuenta la funcionalidad y tipo de recurso, para crear un backend mas robusto y escalable.

:small_orange_diamond: **Base de datos**
Respecto a las bases de datos, inicialmente, la version web usaba MySQL y la app mobile SQLite, pero al conectar la app mobile al backend, dejo de ser necesaria la base de datos en la aplicacion mobile en si, sino que tanto web como app se conectarian a la base de datos solo a travez del servidor, por lo que se elijio MySQL para tal cometido.

:small_orange_diamond: **Seguridad**
Sobre la seguridad del servidor, se uso Spring security, para la authenticacion y autorizacion de los usuarios, y se decidio por una arquitectura stateless usando Json Web Tokens para asegurar los endpoints. Esta arquitectura se basa en el envio y recepcion de Tokens, firmados por el servidor y con expiracion automatica. Este framework permite una forma robusta de manejar usuarios, sus roles y contraseñas cifradas, pero a la vez nos permite adaptar los datos de los usuarios a la logica de negocio planeada por nuestro sistema, logrando una seguridad especificamente configurada para One Drop. Tambien permitio aplicar el sistema de recuperacion de contraseñas de manera segura.



## Correspondiente a la Aplicación Mobile

### Diagramas de clases y de casos de uso

:small_orange_diamond: **Se puede visualizar en el Anexo I del documento IEEE830 en este [link](https://docs.google.com/document/d/1osBcaCYlugKHNrzTfUBZit3BKx4n_ulV/edit#heading=h.7lbpic2qsy3j)**


### Diseño UX/UI 

:small_orange_diamond: **FigJam de UX/UI**

En éste [link](https://www.figma.com/file/nRXLY6bOIZlvhSqIacjufT/OneDrop---SiteMap-2024-(Copy)?type=whiteboard&node-id=1-1281&t=BFbpOEvsToVBQU50-0) se puede consultar el sitemap del proyecto 2024.

En éste [link](https://www.figma.com/file/P8ddNqzvb3Y7mMRowuaC6e/Prototipado---OneDrop?type=whiteboard&node-id=0-1&t=Cj2sR7g6h6gcHpfC-0) se puede acceder al tablero en donde resumimos el trabajo de diseño previo a comenzar a trabajar en el código de la app. Aquí encontraran wireframes de baja y media fidelidad, [userflow](https://drive.google.com/file/d/1f5RvUztFeeDzS97BDfCEYJ8x23QjIK3R/view?usp=sharing) y [mapa de arquitectura de información](https://drive.google.com/file/d/1oXApp6SJJkz85_5BLzVN2fkGXuRojMmU/view?usp=sharing). 

:small_orange_diamond: **Figma de Diseño**

En este [link](https://www.figma.com/file/dB58vhbAfMUcd69yFqaLMC/OneDrop-MOBILE?type=design&node-id=0%3A1&mode=design&t=nbeeaaU1wUb1Rc0e-1) mostramos el design file en donde trabajamos los wireframes de media fidelidad. 

:small_orange_diamond: **Prototipado**

En este [link](https://www.figma.com/proto/dB58vhbAfMUcd69yFqaLMC/OneDrop-MOBILE---Wireframes-MEDIA-fidelidad?node-id=212-23&starting-point-node-id=212%3A23) mostramos el prototipo final. 

:small_orange_diamond: **Video de navegación**

En este [link](https://drive.google.com/file/d/1oN7qcwKfRRAk2HpRAKRL-ml3Zgyir0a0/view?usp=sharing) se puede ver una demo de la navegación y parte del código de la app. 
_*Si en ésta oportunidad el video no tiene audio, fue porque nos concentramos en probar y mostrar la navegación por todas las activities y no era requisito que fuera comentado.*_


### Bases de Datos

_*Migramos los modelos originales de Lucidchart a Figma para facilitar su visualización. También se puede visualizar en el Anexo III del documento IEEE830*_

:small_orange_diamond: **Modelo Entidad-Relación**

En este [link](https://www.figma.com/file/0f2UlsaGdyzMe3toTD9nGk/MODELO-ENTIDAD-RELACION-ONEDROP?type=design&node-id=0-1&mode=design&t=4ISQIXwkjT0deIF5-0) se puede acceder al Design file. 

:small_orange_diamond: **Modelo Relacional**

En este [link](https://www.figma.com/file/KkkPGvnYyXotXuSsNcpnHi/MODELO-RELACIONAL-ONEDROP?type=design&mode=design&t=zyMNqu7FQs8BO0nC-1) se puede acceder al Design file. 

:small_orange_diamond: **Script de la BBDD**


Este año, al unir el funcionamiento de la web con la aplicacion movil, se decidio mantener MySQL y descartar SQLite, debido a que la aplicacion movil dejara de almacenar en el dispositivo la informacion y ahora solo actuara como un cliente del servidor que correra MySQL.
(falta agregar)
Se puede acceder a una copia desde la carpeta Documentacion/Aplicacion_Mobile del repositorio grupal. 




## Correspondiente a la Aplicación Web

### Diagramas de clases y de casos de uso

:small_orange_diamond:  En el siguiente [link](https://drive.google.com/file/d/13PoQR2ZuLiiorlQrWgQGbOxWBPCgIO51/view?usp=sharing) podrá acceder al Diagrama de Clases.

:small_orange_diamond:  En el siguiente [link](https://drive.google.com/file/d/1iZHIzkzmpCmGFpOtuX06VyMfv9i4bWNr/view?usp=sharing) podrá acceder a los Casos de Uso.

### Diseño UX/UI 

En éste [link](https://www.figma.com/file/nRXLY6bOIZlvhSqIacjufT/OneDrop---SiteMap-2024-(Copy)?type=whiteboard&node-id=1-1281&t=BFbpOEvsToVBQU50-0) se puede consultar el sitemap de la aplicacion web.

:small_orange_diamond: **FigJam de UX/UI**

En éste [link](https://www.figma.com/file/P8ddNqzvb3Y7mMRowuaC6e/Prototipado---OneDrop?type=whiteboard&node-id=0-1&t=Cj2sR7g6h6gcHpfC-0) se puede acceder al tablero en donde resumimos el trabajo de diseño previo a comenzar a trabajar en el código de la app. Aquí encontraran wireframes de baja y media fidelidad, [userflow](https://drive.google.com/drive/folders/1ANUXfuIqwwncvyIFUOdxqh51cRdqTU3o) y [mapa de arquitectura de información](https://drive.google.com/drive/folders/1ANUXfuIqwwncvyIFUOdxqh51cRdqTU3o). 

:small_orange_diamond: **Figma de Diseño**

(Pendiente de revision)

:small_orange_diamond: **Prototipado**

(Pendiente de revision)

:small_orange_diamond: **Video de navegación**

(Pendiente de revision)


### Bases de Datos

:small_orange_diamond: **Modelo Entidad-Relación**

En este [link](https://drive.google.com/file/d/13p_UnzZaQ0ZcQJnkeutSiP5ZXmvDgPSH/view?usp=sharing) se puede acceder al archivo. 

:small_orange_diamond: **Modelo Relacional**

En este [link](https://drive.google.com/file/d/1kkODCKq7C-7WWs0AnnCoSWb1JZMbY5b2/view?usp=sharing) se puede acceder al archivo.

:small_orange_diamond: **Script de la BBDD**

Se puede acceder a una copia desde la carpeta Documentacion/Aplicacion_Web del repositorio grupal. 
(falta agregar)


## Carpeta de DRIVE Grupal 2024

En este [link](https://drive.google.com/drive/folders/1mCOvBZbKLPgL9WWx5rXioQ-r4YIWykMJ) socializamos nuestra carpeta grupal de Google Drive, en donde se encuentra un copia de la documentación solicitada en cada Sprint. 











