# **Wiki GestUsers**

* **[Loader](https://github.com/Arquisoft/Loader_e4a.git)**, Este módulo se encarga de cargar los datos de los agentes que podrán enviar incidencias al sistema.
* **[Agents](https://github.com/Arquisoft/Loader_e4a.git)**,  que consiste en un servicio Web REST que permitirá consultar y obtener información de los agentes que participan en el sistema.
* **[InciManager](https://github.com/Arquisoft/InciManager_e4a.git)** Se encargará de tramitar las incidencias que serán enviadas por los agentes. Este se comunicará con [Agents](https://github.com/Arquisoft/Loader_e4a.git) para comprobar que los agentes dados de alta en el sistema si tienen permisos para enviar incidencias.
* **[InciDashboard](https://github.com/Arquisoft/InciDashboard_e4a.git)** Se comunica con el módulo Incidence Manager para recibir las incidencias del sistema con sus propiedades, y de esta manera poder visualizarlas, gestionarlas y asignarlas a operarios.* **InciDashboard** Se comunica con el módulo Incidence Manager para recibir las incidencias del sistema con sus propiedades, y de esta manera poder visualizarlas, gestionarlas y asignarlas a operarios.

Los estudiantes deberán implementar el software descrito en este documento en dos equipos de 3-5 personas durante 3 semanas. Un equipo desarrollará el módulo Loader e InciManager y otro equipo desarrollará el módulo Agents y InciDashboard.

En los próximos entregables, los estudiantes crearán la arquitectura e implementarán un prototipo del resto del sistema de participación ciudadana del cual formará parte el sistema actual.

## Authors

* Pablo Amorín Triana (UO237060)
* Hugo Perez Fernandez (UO250708)
* Ivan Casielles Alvarez (UO251063)
* Mirza Ojeda Vieira (UO251443)
* Antonio Payá González (UO251065)
