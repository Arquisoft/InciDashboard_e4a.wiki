# **Wiki GestUsers**

Se trata de un sistema Informático de análisis de incidencias que estará dividido en cuatro módulos:

* **Loader**: Cargará los datos de los agentes que podrán enviar incidencias al sistema. Podrá haber diferentes tipos de agentes: personas físicas, entidades, sensores, etc.
Cada tipo de usuario estará identificado por una palabra clave.

* **Agents**: Servicio Web _REST_ que permitirá consultar y
obtener información de los agentes, anteriormente citados, que participan en el sistema.

* **InciManager** Se encargará de tramitar las incidencias que serán enviadas por los agentes. Este se comunicará con _Agents_ para comprobar que los agentes dados de alta en el sistema si tienen permisos para enviar incidencias.

En este repositorio nos centraremos en el desarrollo de ambos módulos, Loader y Agents.

## Authors

* Pablo Amorín Triana (UO237060)
* Hugo Perez Fernandez (UO250708)
* Ivan Casielles Alvarez (UO251063)
* Mirza Ojeda Vieira (UO251443)
* Antonio Payá González (UO251065)
