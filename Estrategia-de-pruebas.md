# Descripción app y arquitectura
RedReader, es una apliacion que funciona como una interfaz de Reddit, esta puede funcionar entrando como invitado o como usuario logueado y ver los post de reddit del usuario cometar, interactuar ..etc

Contexto de ejecución del proceso de pruebas
Presupuesto Se estima un total de 8 horas / hombre desarrollar una suite de pruebas adecuada para los objetivos del sprint (parcial).

infraestructura disponible (Servidores locales)

Herramientas a usar Adb(Emulador), ApkDecomplier, Calabash , Reesembler js

Funcional o no funcional?

La pruebas serán funcionales con capturas de pantalla de el resultado de los flujos de ejecución para poder realizar pruebas de regresión visual de la comparación entre las apps

Objetivo de proceso de pruebas
El objetivo en este sprint (parcial) es encontrar la mayor cantidad de bugs insertados en al app modificada, por lo tanto se debe desarrollar una suite de pruebas que permita detectar estos bugs.

Funcionalidades
funcionalidades a probar detectadas en la exploración inicial.

* Ir a la sección de cuenta.
* Ir a la sección de temas.
* Entrar modo visitante
* Ir a la pagina principal.
* Ir a alguna categoría en especifico
* Ir a la sección acerca de de la aplicación
* Ir a mi perfil

# Tipos y niveles de pruebas
A este corte las pruebas serán de tipo manuales (smoke) / End2End desde un nivel de pruebas aceptación / sistema

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| End2End |     ✔️     |   ✔️   |             |          |