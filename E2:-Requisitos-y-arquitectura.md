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

* **Perfiles (curriculum vitae):** Los demandantes de empleo podran incluir un texto a modo de resumen de su trayectoria, una foto y una lista de puestos de trabajo que podrian desempeñar. El curriculum vitae incluye los datos relativos a la formación academica y a la experiencia profesional. Con respecto a la formación académica, se registran los títulos académicos, asiı como los cursos de especialización de idiomas realizados. Con respecto a la experiencia profesional, se registran los nombres de las empresas en el que el demandante haya trabajado previamente, junto con fechas de inicio y finalización de cada contrato y el puesto de trabajo desempeñado. 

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

* **Enviar notificaciones:** El sistema deberá realizar notificaciones mediante email según determinados eventos. Por ejemplo: cuando el gestor busque y proponga posibles candidatos para la oferta, para informar a los que tienen una inscripción en curso que la misma se encuentra en estudio, para notificar cuando su candidatura ha sido descartada o cuando esta haya sido la finalmente aceptada. Asimismo, cuando el gestor cambie el estado de las ofertas de empleo se enviaran notificaciones automáticas a los implicados. 