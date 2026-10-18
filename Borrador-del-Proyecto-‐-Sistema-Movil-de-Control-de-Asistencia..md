# Sistema Móvil de Control de Asistencia

**Saint Leo University**  
**Carrera:** Ciberseguridad  
**Curso:** Desarrollo de Apps Móviles (COM-437ES-AVO1)  
**Proyecto:** Sistema Móvil de Control de Asistencia  
**Fecha de actualización:** 18 de octubre de 2026

---

## 1. Descripción del proyecto

El presente proyecto consiste en el desarrollo de una aplicación móvil Android destinada al control de asistencia de participantes en actividades, reuniones o grupos.

La aplicación permite registrar nombres, identificar participantes presentes y ausentes, modificar registros y consultar un resumen de asistencia.

Su principal propósito es ofrecer una herramienta sencilla, accesible y funcional que facilite el registro y conteo de participantes.

El desarrollo se realizó utilizando Android Studio y Kotlin, sin requerir bases de datos ni conexión permanente a Internet.

## 2. Exposición del problema

El registro tradicional de asistencia mediante hojas impresas o anotaciones manuales puede ocasionar errores, duplicación de información y dificultades para calcular los resultados de una actividad.

Además, modificar los datos de los participantes puede resultar complicado cuando existen registros escritos manualmente.

Por ello, surge la siguiente pregunta:

**¿Cómo facilitar el registro y conteo de asistencia mediante una aplicación Android sencilla y fácil de utilizar?**

La solución propuesta permite automatizar estas tareas y presentar resultados inmediatos.

## 3. Objetivo general

Desarrollar una aplicación móvil Android que permita registrar participantes, controlar su asistencia y generar un resumen inmediato sin utilizar una base de datos.

## 4. Objetivos específicos

- Diseñar una interfaz sencilla y comprensible.
- Permitir el registro temporal de participantes.
- Registrar los estados presente y ausente.
- Calcular automáticamente los resultados de asistencia.
- Permitir modificar y eliminar participantes.
- Generar un resumen de la sesión.
- Compartir los resultados mediante las funciones de Android.
- Aplicar conocimientos de Kotlin y Android Studio.

## 5. Plataforma y tecnologías utilizadas

**Android Studio:** entorno de desarrollo, compilación y pruebas.

**Kotlin:** lenguaje utilizado para desarrollar las funciones y la lógica de la aplicación.

**Android SDK:** herramientas necesarias para utilizar los componentes del sistema operativo Android.

**Git y GitHub:** control de versiones, almacenamiento del código fuente y documentación académica.

**GitHub Wiki:** publicación y presentación de la documentación del proyecto.

Los archivos XML originales se conservan como parte del desarrollo inicial. Las interfaces funcionales actuales se construyen programáticamente mediante Kotlin.

## 6. Diseño de la aplicación

La aplicación cuenta con cuatro pantallas principales:

### Pantalla de inicio

Presenta el nombre de la aplicación y permite iniciar una sesión nueva, continuar una sesión existente o acceder a la administración.

### Registro de asistencia

Permite agregar participantes, visualizar sus nombres y marcar su estado de asistencia.

También muestra los conteos automáticos de participantes presentes y ausentes.

### Administración

Permite editar nombres, eliminar participantes y reiniciar completamente la sesión, solicitando confirmación para las acciones destructivas.

### Resumen

Presenta los resultados generales y los nombres agrupados según su estado de asistencia.

Incluye la opción de compartir los resultados con otras aplicaciones instaladas en Android.

## 7. Funcionalidades implementadas

Durante el desarrollo se implementaron las siguientes características:

1. Creación y reinicio de sesiones.
2. Registro temporal de participantes.
3. Validación de nombres vacíos y duplicados.
4. Visualización de participantes.
5. Selección de estados presente y ausente.
6. Conteo automático de asistencia.
7. Edición de nombres.
8. Eliminación de participantes.
9. Generación de resúmenes.
10. Compartir información mediante `Intent.ACTION_SEND`.

## 8. Administración temporal de datos

La información se administra mediante un modelo de participantes y el objeto `DatosAsistencia`, implementado en Kotlin.

Los registros permanecen temporalmente en memoria durante la ejecución del proceso de la aplicación.

No existe una base de datos ni almacenamiento permanente. Si Android finaliza el proceso, los datos pueden perderse.

Esta característica forma parte de las limitaciones definidas para la primera versión académica.

## 9. Pruebas realizadas

El proyecto fue compilado utilizando Gradle mediante la tarea `:app:assembleDebug`, obteniendo el resultado **BUILD SUCCESSFUL**.

Se realizaron pruebas manuales utilizando el emulador Android Medium Phone API 36.0.

Durante las pruebas se comprobó:

- Apertura de la pantalla principal.
- Registro de tres participantes.
- Selección de presentes y ausentes.
- Actualización automática de los conteos.
- Visualización de los estados en administración.
- Edición y eliminación de registros.
- Generación del resumen.
- Apertura de las opciones para compartir.
- Reinicio de sesión y eliminación de los datos temporales.

Las pruebas realizadas fueron satisfactorias para las funcionalidades principales.

## 10. Alcance y limitaciones

La primera versión del proyecto se concentra en las funciones fundamentales para el control de asistencia.

No contempla:

- Bases de datos o Firebase.
- Inicio de sesión y autenticación.
- Sincronización en la nube.
- Almacenamiento permanente.
- Geolocalización.
- Inteligencia artificial.
- Reportes PDF.
- Historial permanente de sesiones.

Estas funcionalidades podrán considerarse como posibles mejoras futuras.

## 11. Beneficios de la aplicación

La aplicación presenta varios beneficios potenciales:

- Facilita el registro de participantes.
- Reduce la necesidad de realizar conteos manuales.
- Permite corregir registros durante una actividad.
- Ofrece resultados inmediatos.
- Facilita compartir los datos de asistencia.
- No requiere conexión permanente a Internet para registrar la información.

Su simplicidad permite que pueda utilizarse en diferentes tipos de actividades y reuniones.

## 12. Mejoras futuras

En versiones posteriores podrían incorporarse:

- Almacenamiento permanente mediante una base de datos.
- Historial de sesiones.
- Exportación de reportes.
- Estadísticas de asistencia.
- Autenticación y roles de usuario.
- Sincronización en la nube.
- Mejoras visuales y de accesibilidad.

Estas características no forman parte de la primera versión.

## 13. Conclusión

El proyecto Sistema Móvil de Control de Asistencia demuestra la aplicación práctica de conocimientos fundamentales de desarrollo Android mediante Kotlin.

La aplicación permite registrar participantes, controlar su asistencia, administrar registros y generar resúmenes de manera sencilla.

Las pruebas realizadas evidencian el funcionamiento de las características principales dentro del alcance establecido para el proyecto académico.

Asimismo, el uso de GitHub facilita el control de versiones, la documentación de avances y la organización del desarrollo.

---

## Repositorio del proyecto

**GitHub:** https://github.com/kenavarro/Desarrollo-Movil

**README:** https://github.com/kenavarro/Desarrollo-Movil/blob/main/README.md

**Estado:** Aplicación funcional en pruebas locales.

**Última actualización:** 18 de octubre de 2026.