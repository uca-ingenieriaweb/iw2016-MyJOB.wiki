# Entregable 2

## Documento de requisitos

**1.- Requisitos de información**

 Una Empresa de Trabajo Temporal (ETT) desea implantar un sistema online para la gestión de ofertas de empleo y demandas, desde donde las empresas podrían gestionar las ofertas y los usuarios particulares podrán presentar sus solicitudes para los diferentes puestos ofertados. Una vez que la aplicación estuviese lista para su despliegue, la entidad pretende ofrecer su uso gratuitamente para los desempleados, mientras que las empresas que quieran publicitar sus ofertas en el sistema tendrían que establecer previamente un acuerdo de colaboración. A continuación se presentan los requisitos de información, los requisitos funcionales y los no funcionales previstos para el proyecto.
	
* **Requisitos de información:** Las entidades fundamentales y las relaciones existentes entre las mismas representan el modelo de negocio o dominio alrededor del sistema que se pretende construir. En el caso que nos trata, el dominio es el de las ofertas y demandas de empleo que se gestionan desde una determinada ETT. 	
	
* **Empresas:** Las empresas son las encargadas de registrar en la plataforma las ofertas de empleo. Las empresas se identificarán por su nombre, CIF, email de contacto, actividad profesional, número de empleados y otros datos adicionales. Las empresas pueden disponer de diferentes localizaciones, desde donde ofrecen sus servicios o desarrollan sus productos. 	

* **Ofertas de trabajo:** Las ofertas de empleo son peticiones explícitas de personal 	cualificado por parte de una empresa para cubrir una determinada necesidad. Una oferta de empleo se acompaña de información relativa al puesto de trabajo, la tipología de contrato, el sueldo bruto, la fecha aproximada de inicio de las actividades, el número de vacantes disponibles y el perfil (formación y/o experiencia previa) requerido para la misma. Asimismo, se podrá definir un periodo de fechas durante el cual la oferta estará accesible en la plataforma. Las ofertas de empleo podrán estar en diferentes estados: 	
    * En espera: cuando la oferta es dada de alta pero todavía no está accesible para poder realizar inscripciones 			
    * Activa: cuando la oferta es dada de alta en el sistema y es accesible para su consulta por parte de los demandantes de empleo 			
    * Detenida: cuando la oferta de trabajo es detenida (de forma explícita) temporalmente a la espera de volver a estar abierta o bien, porque la fecha actual es posterior a la fecha de cierre de la oferta 			
    * Cancelada: cuando la oferta es anulada por la empresa por algún determinado motivo	
    * En Trámite: cuando se ha comenzado a tramitar las inscripciones de candidato	
Resuelta: cuando se ha(n) propuesto candidato(s) para incorporarse en el/los puesto(s) de trabajo ofertado(s) 	

* **Demandantes de empleo:** Los demandantes de empleo son todos aquellos inscritos en la plataforma que buscan un puesto de trabajo. Estos demandantes deberán aportar una serie de datos como son su nombre completo, fecha de nacimiento, sexo, dirección actual, email y teléfono de contacto. Los demandantes de empleo podrán inscribirse en las ofertas y en cada momento conocer en qué estado se encuentra su inscripción: 	

    * Recibida: cuando el demandante de empleo se inscribe en una determinada oferta
    * Retirada: cuando el demandante de empleo retira su candidatura a un determinado puesto de trabajo
    * En estudio: cuando el gestor de la empresa ha accedido a consultar el perfil del demandante de empleo
    * Descartada: cuando el gestor de la empresa ha decidido no tener en disposición al usuario demandante
    * Aceptada: cuando el gestor de la empresa propone al demandante como candidato propuesto a la plaza 

* **Perfiles (curriculum vitae):** Los demandantes de empleo podran incluir un texto a modo de resumen de su trayectoria, una foto y una lista de puestos de trabajo que podrian desempeñar. El curriculum vitae incluye los datos relativos a la formación academica y a la experiencia profesional. Con respecto a la formación académica, se registran los títulos académicos, asiı como los cursos de especialización de idiomas realizados. Con respecto a la experiencia profesional, se registran los nombres de las empresas en el que el demandante haya trabajado previamente, junto con fechas de inicio y finalización de cada contrato y el puesto de trabajo desempeñado. 

**2.- Requisitos funcionales**

* **Registrar empresas:** El sistema permitirá a los usuarios autorizados registrar nuevas empresas y editar los datos asociados a las mismas. 

* **Publicar ofertas de trabajo:** El sistema permitirá a los usuarios autorizados registrar nuevas ofertas de trabajo y editar sus datos. Asimismo, el sistema permitirá cambiar el estado de la oferta de trabajo, según avance su tramitación.
 
* **Registrar demandantes de empleo:** El sistema permitirá a los usuarios registrarse como demandantes de empleo en la plataforma. 

* **Editar perfil de demandante:** El sistema permitirá a los usuarios autorizados a editar su perfil de demandante para gestionar todos los datos que componen su perfil: puestos de trabajo que podrıa desempeñar, CV, etc. 

* **Buscar candidatos:** El sistema permitirá los usuarios autorizados buscar posibles candidatos para las ofertas, según determinados criterios de búsqueda, que podrıan ser los definidos en la propia oferta de trabajo u otros. 

* **Consultar perfil de demandantes:** El sistema permitirá a los usuarios autorizados a consultar el perfil completo de los demandantes de empleo. 

* **Buscar ofertas de trabajo:** El sistema permitirá a los usuarios autorizados localizar ofertas de trabajo según determinados criterios de búsqueda, tales como empresa, titulación requerida, puesto de trabajo, localización, etc.

* **Consultar caracterısticas del trabajo ofertado:** El sistema permitirá a los usuarios autorizados visualizar las caracterısticas y condiciones particulares del puesto de trabajo ofertado, así como los datos de interés de la propia empresa.
 
* **Inscribir en ofertas:** El sistema permitirá a los usuarios autorizados a inscribirse en ofertas de trabajo ya sea tras una búsqueda de ofertas en el sistema, o después de recibir una notificación automática y confirmar su aceptación. 

* **Tramitar inscripciones:** El sistema permitirá a los usuarios autorizados descartar o aceptar la candidatura de los demandantes a las ofertas de empleo. 

* **Enviar notificaciones:** El sistema deberá realizar notificaciones mediante email según determinados eventos. Por ejemplo: cuando el gestor busque y proponga posibles candidatos para la oferta, para informar a los que tienen una inscripción en curso que la misma se encuentra en estudio, para notificar cuando su candidatura ha sido descartada o cuando esta haya sido la finalmente aceptada. Asimismo, cuando el gestor cambie el estado de las ofertas de empleo se enviaran notificaciones automáticas a los implicados. 


**Casos de uso**

**CU-01 Nombre:** Registrar empresas

**Descripción:** El sistema permitirá los usuarios autorizados registrar nuevas empresas y editar los datos asociados a las mismas.

**Actores:**  El usuario de la aplicación.

**Flujo Básico:**
* Registrar nuevas empresas
* Editar los datos asociados a las mismas

**Flujo Alternativo:**
* Si el usuario no está autorizado se cancela el registro de la empresa


**CU-02 Nombre:** Publicar ofertas de trabajo:

**Descripción:** El sistema permitirá a los usuarios autorizados registrar nuevas ofertas de trabajo y editar sus datos. Asimismo, el sistema permitirá cambiar el estado de la oferta de trabajo, según avance su tramitación.

**Actores:** El usuario de la aplicación. 

**Flujo Básico:** 
* Registrar nuevas ofertas de trabajo
* Editar los datos de la oferta de trabajo
* Cambiar estado de la oferta de trabajo

**Flujo Alternativo: **
* Si el usuario no está autorizado se cancela el registro de la oferta de trabajo.


**CU-03 Nombre:** Registrar demandantes de empleo

**Actores:** El usuario de la aplicación. 

* Descripción: El sistema permitirá a los usuarios registrarse como demandantes de empleo en la plataforma.

* Flujo Básico: 
* Registrarse como demandantes de empleo.

**Flujo Alternativo:**


**CU-04 Nombre:** Editar perfil de demandante

**Descripción:** El sistema permitirá a los usuarios autorizados a editar su perfil de demandante para gestionar todos los datos que componen su perfil: puestos de trabajo que podrıa desempeñar, CV, etc. 

**Actores:** El usuario de la aplicación. 

**Flujos Básico: **
* Editar perfil del demandante

**Flujos Alternativo: **
* Si el usuario no está autorizado se cancela el poder editar el perfil de demandante.


**CU-05 Nombre:** Buscar candidatos

**Descripción:** El sistema permitirá los usuarios autorizados buscar posibles candidatos para las ofertas, según determinados criterios de búsqueda, que podrían ser los definidos en la propia oferta de trabajo u otros.

**Actores:** El usuario de la aplicación.

**Flujos Básico:**
* Buscar candidatos para las ofertas, según determinados criterios de búsqueda.

**Flujos Alternativo:**
* Si el usuario no está autorizado se cancela la búsqueda de candidatos.


**CU-06 Nombre:** Consultar perfil de demandantes

**Descripción:** El sistema permitirá a los usuarios autorizados a consultar el perfil completo de los demandantes de empleo. 

**Actores:** El usuario de la aplicación.
**Flujos Básico:**
* Consultar el perfil completo de los demandantes de empleo

**Flujos Alternativo:**
* Si el usuario no está autorizado se cancela la consulta del perfil de los demandantes de empleo.


**CU-07 Nombre:** Buscar ofertas de trabajo

**Descripción:** El sistema permitirá a los usuarios autorizados localizar ofertas de trabajo según determinados criterios de búsqueda, tales como empresa, titulación requerida, puesto de trabajo, localización, etc.

**Actores:** El usuario de la aplicación

**Flujos Básico:**
* Localizar ofertas de trabajo.

**Flujos Alternativo:**
* Si el usuario no está autorizado se cancela localización de ofertas de empleo.



**CU-08 Nombre:** Consultar caracterısticas del trabajo ofertado 

**Descripción:** El sistema permitirá a los usuarios autorizados visualizar las caracterısticas y condiciones particulares del puesto de trabajo ofertado, así como los datos de interés de la propia empresa.

**Actores:** El usuario de la aplicación.

**Flujos Básico:**
* Visualizar las características de un puesto de trabajo ofertado
* Visualizar datos de interés de la empresa con el puesto de trabajo ofertado.

**Flujos Alternativo: **
* Si el usuario no está autorizado se cancela la visualización de la oferta.




**CU-09 Nombre:** Inscribir en ofertas

**Descripción:** El sistema permitirá a los usuarios autorizados a inscribirse en ofertas de trabajo ya sea tras una búsqueda de ofertas en el sistema, o después de recibir una notificación automática y confirmar su aceptación.

**Actores:** El usuario de la aplicación

**Flujo Básico: **
* El sistema permite inscribirse en ofertas de trabajo
* Búsqueda de ofertas en el sistema
* Notificación automática
* Confirmar su aceptación 

**Flujo Alternativo: **
* Si el usuario no está autorizado se cancela la inscripción de la oferta.
* No recibe o confirma aceptación.


**CU-10 Nombre:** Tramitar inscripciones

**Descripción:** El sistema permitirá a los usuarios autorizados descartar o aceptar la candidatura de los demandantes a las ofertas de empleo.

**Actores:** El usuario de la aplicación

**Flujo Básico:**
* Descartar la candidatura de los demandantes a las ofertas de empleo.
* Aceptar la candidatura de los demandantes a las ofertas de empleo.

**Flujo Alternativo:**
* Si el usuario no está autorizado no puede descartar o aceptar ninguna candidatura.


**CU-11 Nombre:** Enviar notificaciones

**Descripción:** El sistema deberá realizar notificaciones mediante email según determinados eventos. Por ejemplo: cuando el gestor busque y proponga posibles candidatos para la oferta, para informar a los que tienen una inscripción en curso que la misma se encuentra en estudio, para notificar cuando su candidatura ha sido descartada o cuando esta haya sido la finalmente aceptada. Asimismo, cuando el gestor cambie el estado de las ofertas de empleo se enviaran notificaciones automáticas a los implicados. 
Actores: El usuario de la aplicación

**Flujo Básico: **
* Realiza notificaciones según determinados eventos.
* Realiza notificación de los cambios de estado de las ofertas.

**Flujo Alternativo:**
* Si el usuario no está autorizado se cancelan las notificaciones.


**4. Requisitos no funcionales**
				
**Seguridad **
	
1. Los datos de la aplicación solo podrán ser accedidos y modificados por aquellas personas autorizadas para ello. Los perfiles de usuario de la aplicación serán los siguientes: usuario invitado, usuario demandante, gestor empresa, gestor ETT y administrador.

2. El perfil de usuario invitado será  el que corresponda a los usuarios que aún no se hayan registrado e iniciado sesion en la aplicación. Estos usuarios podrán ver las ofertas disponibles, información de las empresas y, como es lógico, registrarse en la aplicación. Una vez que el usuario inicia sesión, podrá hacer las operaciones disponibles para el rol de usuario que le corresponda en la plataforma.

3. El usuario demandante de empleo podrá, además de lo indicado anteriormente, editar su perfil de demanda, donde podrá incluir toda la información que considere adecuada para mejorar sus posibilidades de encontrar empleo. Además, podrá  inscribirse en las ofertas de trabajo que considere de interés.

4. El usuario gestor de empresa tendrá  la posibilidad de publicar ofertas de trabajo, buscar candidatos, consultar el perfil de los demandantes que se ajusten a sus necesidades y tramitar las inscripciones.

5. El usuario gestor ETT será el responsable de registrar los datos de las empresas en el sistema y, en algunos casos, llevar toda la gestión de las ofertas de empleo que realizarıa el rol anterior, búsqueda de candidatos, etc.

6. El perfil de administrador tendrá acceso a todas las operaciones de mantenimiento (altas, bajas, modificaciones y consultas) de todas las entidades y relaciones del modelo de la aplicacion, ası como cambiar todos los parámetros que sean configurables.

**Interoperabilidad **

1. La aplicación deberá seguir una Arquitectura Orientada a Servicios, de forma que todas las funcionalidades de la aplicación deberán estar accesibles, además de a través de la interfaz de usuario, mediante llamadas a servicios web que cumplan con la arquitectura ReST.

2. Se valorará la utilización de los servicios web desde la propia aplicación o bien, desde aplicaciones externas. En el primer caso, serıa necesario incluir elementos de interacción asıncrona (AJAX) en la propia interfaz del cliente de modo que, por ejemplo, al rellenar la provincia o ciudad del demandante de empleo, automáticamente se filtren los valores aplicables conforme el usuario los teclea en el campo oportuno. En el segundo caso, se podrıan recuperar datos de la plataforma para que aparezcan en otras aplicaciones web o móviles de interfaz reducida.

3. También será valorable el hacer uso de datos procedentes de sistemas externos a la hora de poblar la base de datos del sistema.			
					
**Fiabilidad **
				
1. Se realiza un correcto tratamiento de los errores originados por el usuario.

2. Se controlan los posibles fallos que puedan producirse ante una caıda de los sistemas o componentes externos con los que se interactuan, tales como la propia base de datos.

3. Las peticiones concurrentes de acceso a la base de datos deben dejar a la aplicación siempre en un estado consistente.
				
**Portabilidad **
	
1. Es recomendable que el sitio web sea multi-idioma, presentando los textos de la interfaz de usuario en castellano y en inglés. Asimismo, el tratamiento de fechas y números se hace de forma adecuada.

2. El código fuente no presenta instrucciones dependientes de los entornos que puedan, por ejemplo, acceder de manera no controlada a comandos del sistema operativo o a ficheros en el servidor.

3. Se evitan problemas de codificación al usar el juego de caracteres estándar UTF-8 en el código fuente del proyecto.

4. La aplicación deberá cumplir con los estándares marcados por el WWW Consortium (HTML 4.0 o superior, CSS 2.0, etc.), para maximizar su correcto uso en distintos navegadores.
				
**Eficiencia **

1. Las consultas a la base de datos deberán estar optimizadas para evitar, por ejemplo, el problema de las N+1 consultas que surge con el uso de los motores ORM sin configurar. La base de datos deberá disponer de un pool de conexiones configurables.

2. Se utilizan soluciones estándar o ad-hoc para cacheo de datos que permitan mejorar el rendimiento del sistema.
			
**Operabilidad **


1. El sitio web deberá tener una estructura clara, ordenando el contenido y las funciones de la aplicación en pestañas o apartados que abarquen todas las funcionalidades disponibles, según el perfil de seguridad del usuario conectado.

2. El sitio web de la aplicacion debera estar lo mas personalizado posible para ir en consonancia con la imagen corporativa de la empresa de empleo temporal y deberá poderse explotarse y administrarse empleando cualquier navegador web.

3. Es deseable que se incorporen en el sistema elementos visuales enriquecidos que permitan una mejor interacción para el usuario, tales como diseños maestro/detalle, componentes visuales geográficos, etc.

4. El sitio web deberá cumplir con las normas de accesibilidad para aplicaciones web (WAI 2.0) definidas por el WWW Consortium, debiendo cumplir como mınimo el nivel A.
				
**Mantenibilidad **
				
1. En la implementación de las clases del modelo se respetan los principios clásicos de diseño (alta cohesión, bajo acoplamiento, etc.), y se aplican patrones de diseño habituales, como el Active Record o el Data Access Object.

2. Los elementos de la vista de la aplicación respetan siempre el patrón Decorator, Composite View o ViewHelper a través del uso de templates/layouts y tags, sin repetir código en las vistas u otras malas practicas (anti-patrones) de programación.
3. Los controladores del sistema delegan las peticiones de lógica de negocio sobre el modelo y envian los datos al usuario a través de las vistas de la aplicación, sin incluir código de acceso a datos o de presentación en los propios controladores.
		
