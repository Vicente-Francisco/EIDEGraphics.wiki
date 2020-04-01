# 1.- Presentación (breve)

Trataremos en este ‘blog’ de explicar como se ha desarrollado y puesto a punto una ‘aplicación’ (o ‘programa’, o ‘librería’ -que es lo que es en realidad-) para captura de parámetros físicos (conversión analógico digital) empleando python como lenguaje de programación. Como hardware se emplean -sucesivamente- A) un Raspberry sin hardware añadido para el bus oneWire, B) la raspberry más una conversor analógico digital tipo ADS1115 y C) la raspberry conectada a un arduino ProMini; en el primer caso los sensores son del tipo DS18B20, para los otros dos se emplean media docena de sensores convencionales -temperatura, tensión- que se describen en su momento. Como se irá explicando en el blog, se hace mucho énfasis en la justificación de la arquitectura de (clases que componen) la librería y del desarroloo de las clases, cuestiones que habitualmente resultan las más complejas en este tipo de aplicaciones.


*     • Como guía de prácticas de programación en cursos de grado medio (formación profesional); es posible que incluso en ciertas especialidades de grados universitarios sirva para idéntica finalidad.
*     • Para aficionados a (o profesionales de) la programación que deseen mejorar o comprobar sus conocimientos de OOP.
*     • Profesionales en el campo de la ‘adquisición de datos’; aunque el hardware a emplear no tiene grado industrial (no, al menos, el que especificamente se ha empleado para elaborar este blog), no es descartable que pueda ser de su interés. 
