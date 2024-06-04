## 🔸 Lenguaje y framework 

Para la version "final" del producto se decidio migrar todo el servidor de Python-Django, usado inicialmente, a Java con Spring debido a que los integrantes del grupo teniamos mayor afinidad. Ademas, debido a cambios en los requerimientos, era necesario realizar algunas mutaciones en la parte central, en la logica de negocio, lo que implicaba grandes modificaciones. Es por estas razones que se determino que el mejor curso de accion era migrar todo a Java 17 con Spring 3. Este nuevo servidor comparte gran cantidad de endpoints con la version anterior, sin embargo se realizo un ordenamiento y segregacion, teniendo en cuenta la funcionalidad y tipo de recurso, para crear un backend mas robusto y escalable.

## 🔸 Base de datos 

Respecto a las bases de datos, inicialmente, la version web usaba MySQL y la app mobile SQLite, pero al conectar la app mobile al backend, dejo de ser necesaria la base de datos en la aplicacion mobile en si, sino que tanto web como app se conectarian a la base de datos solo a travez del servidor, por lo que se elijio MySQL para tal cometido.