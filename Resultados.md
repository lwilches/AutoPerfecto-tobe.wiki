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

![Figura 2. DiagramaMultiDimensional-Diagrama Funcional](https://github.com/user-attachments/assets/31213613-e09d-4409-a575-6e773cd7ef17)
![Figura 3. DiagramaMultiDimensional-Diagrama-Despliegue](https://github.com/user-attachments/assets/d5a50e64-20c9-419e-be2b-89b64b8ae317)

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

En cuanto a la infraestructura de nube, se utilizará una instancia de RDS de tipo PostgreSQL con 2 bases de datos, una para manejar usuarios y otra para manejar la información de los microservicios. Para desplegar los microservicios correspondientes al autenticador y a la lógica se utilizarán instancias de EC2 en nivel t2 micro.

A continuación, se muestra un ejemplo de código de un microservicio usando Flask.
```
from flask import Flask, jsonify, request

app = Flask(__name__)

# Lista de tareas de ejemplo
tasks = [
    {'id': 1, 'title': 'Comprar comida', 'description': 'Leche, Queso, Pan', 'done': False},
    {'id': 2, 'title': 'Aprender Python', 'description': 'Estudiar Flask y Django', 'done': False}
]

# Ruta para obtener todas las tareas
@app.route('/tasks', methods=['GET'])
def get_tasks():
    return jsonify({'tasks': tasks})

# Ruta para obtener una tarea por ID
@app.route('/tasks/<int:task_id>', methods=['GET'])
def get_task(task_id):
    task = next((task for task in tasks if task['id'] == task_id), None)
    if task is None:
        return jsonify({'error': 'Task not found'}), 404
    return jsonify({'task': task})

# Ruta para crear una nueva tarea
@app.route('/tasks', methods=['POST'])
def create_task():
    if not request.json or 'title' not in request.json:
        return jsonify({'error': 'Bad request'}), 400
    new_task = {
        'id': tasks[-1]['id'] + 1 if tasks else 1,
        'title': request.json['title'],
        'description': request.json.get('description', ''),
        'done': False
    }
    tasks.append(new_task)
    return jsonify({'task': new_task}), 201

# Ruta para actualizar una tarea existente
@app.route('/tasks/<int:task_id>', methods=['PUT'])
def update_task(task_id):
    task = next((task for task in tasks if task['id'] == task_id), None)
    if task is None:
        return jsonify({'error': 'Task not found'}), 404
    if not request.json:
        return jsonify({'error': 'Bad request'}), 400

    task['title'] = request.json.get('title', task['title'])
    task['description'] = request.json.get('description', task['description'])
    task['done'] = request.json.get('done', task['done'])
    return jsonify({'task': task})

# Ruta para eliminar una tarea
@app.route('/tasks/<int:task_id>', methods=['DELETE'])
def delete_task(task_id):
    global tasks
    tasks = [task for task in tasks if task['id'] != task_id]
    return jsonify({'result': 'Task deleted'})

if __name__ == '__main__':
    app.run(debug=True)

```

##### 2.2.4 Instrumentación:
Se utilizarán las herramientas de monitoreo de AWS EC2 para demostrar el rendimiento y escalabilidad del sistema, así como su alta disponibilidad, esto se realizará a través de la herramienta Cisco ThousandEyes para realizar un monitoreo continuo de la aplicación y sus métricas.
	
##### 2.2.5 Posibles interesados: 
Los desarrolladores responsables de la modernización del software y los usuarios de AutoPerfecto. Estos usuarios participarán en el experimento y se espera que experimenten mejoras significativas en la calidad del servicio, con un aumento en la seguridad de la información y una mayor disponibilidad de la aplicación.

##### 2.2.6 Diseño detallado:
Arquitectura TOBE:
La nueva arquitectura propuesta para la aplicación AutoPerfecto se basa en un enfoque de microservicios, lo que permitirá mejorar la modularidad, escalabilidad y mantenibilidad del sistema. A continuación, se detallan los principales componentes y su diseño:

1. Frontend:
* Tecnología: PyQt5
* Descripción: El frontend seguirá utilizando PyQt5 para mantener la interfaz de usuario actual, permitiendo la interacción con los microservicios a través de llamadas a APIs.

2. Backend:
* Tecnología: Flask
* Descripción: El backend se ha rediseñado para utilizar Flask, un framework ligero para el desarrollo de aplicaciones web en Python. Cada funcionalidad principal de AutoPerfecto (gestión de vehículos, registro de gastos, generación de reportes) se expondrá como un microservicio independiente.
* Microservicios Principales:
  - Servicio de autenticación: Gestiona el login de usuarios y el control de acceso.
  - Servicio de gestión de vehículos: Maneja las operaciones de CRUD (Crear, Leer, Actualizar, Eliminar) para los datos de vehículos.
  - Servicio de registro de gastos: Gestiona el seguimiento y registro de los gastos asociados a los vehículos.
  - Servicio de reportes: Genera reportes detallados basados en la información de vehículos y gastos.

3. Bases de datos:
* Tecnología: PostgreSQL
* Descripción: La base de datos se migrará a PostgreSQL, alojada en una instancia de Amazon RDS. Se utilizarán dos bases de datos separadas: una para la gestión de usuarios y otra para los datos de los microservicios.

4. Infraestructura de nube:
* Proveedor: Amazon Web Services (AWS)
* Componentes:
  - Instancias EC2: Se utilizarán instancias t2.micro para desplegar los microservicios.
  - RDS PostgreSQL: Una instancia de RDS para gestionar las bases de datos.
  - Load Balancer: Un balanceador de carga para distribuir el tráfico entre las instancias de EC2 y asegurar la alta disponibilidad.

##### 2.2.7 Estimación de Esfuerzo:
Se estima que el esfuerzo necesario para aplicar los requisitos es de 12 horas hombre y se cuenta con 1 desarrollador senior y 3 desarrolladores junior.

Para estimar el esfuerzo necesario para la modernización de los requisitos seleccionados y otras tareas asociadas, se ha utilizado la técnica de puntos de historia. Esta unidad de medida se escogió debido a su eficacia en proyectos ágiles, permitiendo una evaluación más precisa de la complejidad y el esfuerzo relativo de las tareas. 

Justificación de la técnica de puntos de historia:
La elección de puntos de historia se basa en su capacidad para ofrecer una estimación relativa y colaborativa del esfuerzo requerido. A diferencia de las estimaciones en horas, los puntos de historia permiten al equipo considerar tanto la complejidad técnica como las incertidumbres, ofreciendo una visión más completa del trabajo a realizar.

Técnicas ágiles preferidas para estimar:
1. Analogía:
  * Preferencia: Esta técnica se prefiere debido a su simplicidad y efectividad. Comparar tareas nuevas con tareas previamente completadas ayuda a proporcionar una base de referencia sólida.
  * Razón: Permite aprovechar la experiencia previa del equipo y aplicar ese conocimiento a nuevas tareas, mejorando la precisión de las estimaciones.

2. Juicio de expertos:
  * Preferencia: Utilizar la experiencia de miembros senior del equipo para estimar las tareas es valioso.
  * Razón: Los expertos pueden ofrecer una perspectiva informada sobre la complejidad y los desafíos potenciales, basándose en su conocimiento y experiencia.

3. Desagregación:
  * Preferencia: Esta técnica se usa para dividir tareas grandes en subtareas más manejables.
  * Razón: Facilita una estimación más precisa al abordar cada componente por separado y luego sumar los esfuerzos necesarios.

Clasificación de funciones en términos de "datos" y "transacciones"
1. Ventajas:
  * Claridad: Permite una comprensión clara de las necesidades de almacenamiento de datos y las operaciones que se deben realizar.
  * Focalización: Ayuda a identificar qué partes del sistema requieren más atención en términos de rendimiento y seguridad.
  * Gestión del rendimiento: Facilita la identificación de posibles cuellos de botella en el manejo de transacciones y acceso a datos.

2. Desventajas:
  * Fragmentación: Puede llevar a una visión fragmentada del sistema si no se maneja adecuadamente, dificultando la integración de las estimaciones.
  * Complejidad: La clasificación y estimación pueden volverse complejas para sistemas con interacciones intensas entre datos y transacciones.

Resumen de esfuerzo:
* Total de puntos de historia: 22
* Duración estimada: 12 horas hombre
* Equipo involucrado: 1 desarrollador senior, 3 desarrolladores junior

Utilizando la técnica de puntos de historia y combinando las metodologías de analogía, juicio de expertos y desagregación, se ha logrado una estimación detallada y justificada del esfuerzo necesario para la modernización de AutoPerfecto. Esta aproximación asegura que se consideren todas las variables y desafíos, permitiendo una planificación efectiva y una ejecución exitosa del proyecto.

#### 2.3 Post-experimento
##### 2.3.1 Viabilidad técnica de la arquitectura TO-BE:
Sí, la arquitectura TO-BE y su implementación hacen que la modernización de AutoPerfecto sea viable desde un punto de vista técnico. La arquitectura basada en microservicios, utilizando Flask y PostgreSQL, así como la migración a una infraestructura en la nube (AWS EC2 y RDS), han demostrado mejorar significativamente la disponibilidad, escalabilidad y seguridad del sistema.

##### 2.3.2 Justificación:
* Mejora de seguridad: La implementación de un sistema de autenticación robusto garantiza el acceso seguro a los datos y funcionalidades de la aplicación.
* Escalabilidad y disponibilidad: La migración a AWS permite una infraestructura escalable y altamente disponible, superando las limitaciones de la arquitectura monolítica anterior.
* Rendimiento: Las pruebas de rendimiento con Cisco ThousandEyes han mostrado tiempos de respuesta aceptables y alta disponibilidad, cumpliendo con los estándares esperados.


##### 2.3.3 Observaciones y desviaciones:
* Desviación en seguridad: Inicialmente se subestimó la complejidad de la implementación del sistema de autenticación. La integración de medidas de seguridad adicionales para proteger contra amenazas avanzadas tomó más tiempo del previsto.

* Recomendación: Se recomienda mantener un monitoreo continuo del sistema y realizar pruebas periódicas de seguridad para asegurar que las mejoras implementadas sigan cumpliendo con los requisitos de negocio. Además, explorar la posibilidad de implementar autenticación multifactor (MFA) para aumentar aún más la seguridad.

##### 2.3.4 Esfuerzo real
Total de Horas:
* Estimado: 12 horas hombre
* Real: 17 horas hombre

##### 2.3.5 Explicación de desviaciones:
* Configuración de infraestructura y despliegue: Los problemas iniciales con permisos en AWS y las dependencias en la configuración de la API contribuyeron a un esfuerzo adicional de 2 horas.

* Autenticación de usuario: La implementación de medidas de seguridad adicionales para proteger contra amenazas avanzadas tomó 2 horas adicionales.
* Test de herramienta: La configuración de la herramienta ThousandEyes requirió ajustes adicionales, aumentando el esfuerzo en 1 hora.

La modernización de AutoPerfecto ha demostrado ser técnicamente viable y ha proporcionado mejoras significativas en seguridad, disponibilidad y escalabilidad. Aunque hubo desviaciones menores en algunas tareas, estas fueron abordadas y superadas, asegurando el éxito del proyecto. Se recomienda continuar con el monitoreo y las pruebas periódicas para mantener y mejorar los estándares alcanzados.
