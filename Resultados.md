### 2. Resultados
#### 2.1 Diseñar la arquitectura de destino
La aplicación para modernizar “AutoPerfecto” es un software legado monolítico, cuya arquitectura y diseño presenta las siguientes tecnologías:
· Capa de Vista: Desarrollada utilizando PyQt5, un framework de desarrollo de aplicaciones GUI para Python. 
· Capa de Modelo: Implementada en Python3, que maneja la lógica de negocio y procesamiento de datos. 
· Capa de Datos: Utiliza SQLite como motor de base de datos, adecuado para aplicaciones de tamaño mediano con requisitos de base de datos embebida. 

La arquitectura ASIS del software legado se muestra a continuación y se compone de las 3 capas descritas con anterioridad, desplegadas en un único dispositivo.

![Figura 1. Diagrama de Componentes ASIS](https://github.com/user-attachments/assets/2f335fa1-b79e-4a7a-b8e5-d9cd421e467e)

La aplicación de AutoPerfecto incluye las siguientes funcionalidades: 
* Gestión de Vehículos: Permite a los usuarios agregar, actualizar y eliminar información sobre sus vehículos. 
* Registro de Gastos: Facilita el seguimiento de los gastos asociados a cada vehículo, incluyendo mantenimientos, reparaciones y seguros.
* Reportes: Genera reportes detallados sobre el estado de los vehículos y los costos asociados. 

El código legado de la aplicación AutoPerfecto se ha almacenado en un repositorio en GitHub que se puede explorar a través del siguiente enlace: [Repositorio GitHub - AutoPerfecto.](https://github.com/areyna004/AutoPerfecto) 

A continuación, se describen los desafíos y limitaciones de arquitectura que se descubrieron en la aplicación legado y que se tomaron en cuenta en el diseño de la arquitectura TOBE:
* Base de Datos creada en la computadora del usuario y sin posibilidad de respaldos o recuperación.
* Falta de seguridad para el acceso a datos

A continuación, se muestran los diagramas de funcional y de despliegue TOBE para la modernización de AutoPerfecto.

![Figura 2. Diagrama Funcional TOBE](https://github.com/user-attachments/assets/94c4cd0d-4950-491e-8b54-ca271b6b9ddf)
![Figura 3. Diagrama Despliegue TOBE](https://github.com/user-attachments/assets/600b55ac-750a-45ff-81a9-567a1fae437e)

#### 2.2 Realizar el experimento
A continuación, se describen los pasos y consideraciones para el experimento, empezando por la etapa pre experimento y post experimento.

##### 2.2.1 Propósito:
La intención del experimento es validar la arquitectura TOBE propuesta para la aplicación AutoPerfecto, la cual está diseñada e implementada como monolito y proyectada para ser instalada en la computadora del usuario final. Los principales objetivos de la modernización son mejorar la seguridad de las cuentas y el control de acceso a los datos, así como migrar las bases de datos y el backend de la aplicación a la nube para optimizar su rendimiento y permitir a los usuarios acceder a su información desde diferentes dispositivos. Asimismo, se busca incrementar la disponibilidad y la escalabilidad del sistema.

##### 2.2.2 Requisitos:
1. El primer requisito está relacionado con la seguridad del sistema, esto debido a que AutoPerfecto no cuenta con ninguna infraestructura y componente de software de la aplicación para garantizar la seguridad de los datos, por lo que cualquier persona con acceso al equipo donde se instale la aplicación puede acceder a la información y editarla, sin ningún tipo de autenticación y log de acceso a los datos. Por lo tanto, la implementación de un login tiene una alta prioridad para el negocio.

2. El segundo requisito es exponer las funcionalidades de la aplicación en microservicios, los cuales serán consumidos por medio de APIs, permitiendo así desacoplar el BackEnd y dar acceso a las funcionalidades e información desde cualquier dispositivo con la aplicación.

##### 2.2.3 Descripción:
Tecnologías/Frameworks. Para la aplicación modernizada se usará Flask para exponer las funcionalidades de los microservicios, los cuales mantendrán usando Python. La base de datos se cambiará a PostgreSQL y el frontend mantendrá su estructura con PYQT5
	
Mapeos, ejemplos e infraestructura. A continuación, se muestra el mapeo de los componentes entre el sistema legado y el modernizado.

![Figura 4. Mapeo de los componentes entre el sistema legado y el modernizado.](https://github.com/user-attachments/assets/e9beec46-03a4-4172-b633-05fa98ef4670)
