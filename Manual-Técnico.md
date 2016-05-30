# Manual técnico del la aplicación:


## Arquitectura funcional de la aplicación:
La aplicación cuenta con las siguientes funcionalidades y módulos:
* Modulo para agregar notas.
* Modulo para editar notas.
* Modulo para eliminar notas.
* Modulo para compartir notas creadas.
* Modulo para almacenar las notas en una base de datos.

La principal funcionalidad de crear una nueva nota y compartirla se describe a continuación:
* Iniciar la aplicación, aparecerá la pagina para configurar el servidor.
* Configurar los datos del servidor, y aparecerá la pagina principal de las notas.
* Hacer click sobre el botón de agregar una nueva nota, o sacudir el móvil.
* Llena los campos del título y el contenido de la nota.
* Se crea la nota nueva y aparece en la pantalla principal de la aplicación.
* Hacer click a la nota creada.
* Seleccionar la opción por la que se desea compartir la nota del menú desplegable.
* Compartir la nota.


## Arquitectura de componentes: 
A continuación se presenta el diagrama de componentes de la aplicación y la descripción de cada componente.
![Diagrama de componentes](https://github.com/gulostale/CloudPad-V2/blob/master/screens/Diagrama.png)
* AboutActivity: Es la actividad que se lanza para mostrar la información de la aplicación.
* CreateNoteActivity: Es la actividad que se lanza para llenar los datos de la nueva nota.
* EditNoteActivity: Es la actividad que se lanza para modificar los datos de una nota creada.
* NoteAcivity: Es la actividad principal que realiza las funciones de una nota tales como editar y borrar.
* NotesListViewActivity: Es la actividad que muestra la lista de todas las notas creadas.
* SelectedSingleNoteActivity: Es la actividad que se lanza al mantener presionado una nota de la lista de notas.
* SettingsActivity: Es la actividad que se lanza para configurar el servidor en el cual se guardaran las notas.
* AboutFragmentContributingTab: Es la clase que llena la información de la vista de contribuciones.
* AboutFragmentCreditsTab: Es la clase que llena la información de la vista de créditos.
* AboutFragmentLicenseTab: Es la clase que llena la información de la vista de licencia.
* AllNotesWidget: Es la clase que muestra todas las notas de un widget.
* SingleNoteWidget: Es la clase que muestra una nota de un widget.
* DBStatus: Es la clase que contiene la variables del estado de la base de datos.
* Item: Es la interfaz que implementa la nota.
* ItemAdapter: Es el adaptador de las listas de Item.
* Note: Es la entidad que se utiliza en la aplicación para representar a las notas.
* SectionItem: Es la clase que contiene el titulo de las entidades.
* NoteServerSyncHelper: Es la clase que se encarga de sincronizar las notas creadas con el servidor.
* NoteSQLiteOpenHelper: Es la clase que se encarga de acceder a la base de datos para agregar, modificar y eliminar notas.
* ICallBack: Es la interfaz que sirve para volver a recargas las notas.
* NotesClient: Es la clase que se encarga de la comunicación con el servidor para  descargar y subir notas. 
* NotesClientUtil: Es la clase que se encarga de las validaciones con el servidor.
* NoteUtil: Es la clase que se encarga de las validación de la sintaxis de los datos introducidos.


## Elementos externos, librerías de terceros: 
No tiene.