# Metodologías de desarrollo de software
Una metodología es un conjunto integrado de técnicas y métodos que permite abordar de forma homogénea y abierta cada una de las actividades del ciclo de vida de un proyecto de desarrollo. Es un proceso de software detallado y completo.

Si esto se aplica a la ingeniería del software, podemos destacar que una metodología:
* Optimiza el proceso y el producto software.
* Métodos que guían en la planificación y en el desarrollo del software.
* Define qué hacer, cómo y cuándo durante todo el desarrollo y mantenimiento de un proyecto. 
## Tipos de Metodologías - Tradicionales 
### WATERFALL (CASCADA)
En Ingeniería de software el desarrollo en cascada, es denominado así por la posición de las fases en el desarrollo de esta, que parecen caer en cascada “por gravedad” hacia las siguientes fases. Es el enfoque metodológico que ordena rigurosamente las etapas del proceso para el desarrollo de software, de tal forma que el inicio de cada etapa debe esperar a la finalización de la etapa anterior. El modelo cascada te permite organizar tu trabajo de forma vertical de arriba a abajo. Esto significa que una actividad se ejecuta secuencialmente y no es posible pasar a la siguiente actividad hasta que
se haya validado la actividad anterior. El mayor beneficio es que cada paso que dé se realizará de manera segura y ahorrará tiempo.

![](https://1.bp.blogspot.com/-R6X3WkjrjEo/YI7HwA7-sBI/AAAAAAAAXP8/7YcmzCxBUN4fmSq9TpikXnOj_QHivyQgwCLcBGAsYHQ/w1200-h630-p-k-no-nu/metodologia-waterfall-1.png)
**Desventajas:**
* Los proyectos reales raramente siguen el flujo secuencial que propone el modelo, siempre hay iteraciones y se crean problemas en la aplicación del paradigma.
* Normalmente, es difícil para el cliente establecer explícitamente al principio todos los requisitos. El ciclo de vida clásico lo requiere y tiene dificultades en acomodar posibles incertidumbres que pueden existir al comienzo de muchos productos.
* El cliente debe tener paciencia. Hasta llegar a las etapas finales del proyecto, no estará disponible una versión operativa del programa. Un error importante no detectado hasta que el programa esté funcionando puede ser desastroso.

### PROTOTYPING 
Un prototipo es una versión preliminar de un sistema de información con fines de demostración o evaluación. Esto es dado a los usuarios, clientes o representantes de ellos, posibilitando que ellos experimenten con el prototipo. Estos individuos luego proveen la retroalimentación sobre lo que a
ellos les gustó y no les gustó acerca del prototipo proporcionado, quienes capturan en la documentación actual de la especificación de requerimientos la información entregada por los usuarios para el desarrollo del sistema real.

![](https://www.khomp.com/wp-content/uploads/2017/05/metodologia-design-thinking-ESP.png)

**Ventajas:**
* Útiles cuando los requerimientos son cambiantes.
* Cuando no se conoce bien la aplicación.
* Cuando el usuario no se quiere comprometer con los requerimientos.
* Cuando se quiere probar una arquitectura o tecnología.
* Cuando se requiere rapidez en el desarrollo. 

**Desventajas:**
* No se conoce cuando se tendrá un producto aceptable.
* No se sabe cuántas iteraciones serán necesarias.
* Da una falsa ilusión al usuario sobre la velocidad del desarrollo.
* Se puede volver el producto aún y cuando no esté con los estándares. 

### SPIRAL
Toma las ventajas del modelo de desarrollo en cascada y el de prototipos añadiéndole el concepto de análisis de riesgo.
Se definen cuatro actividades:

**Planificación:** en la que se recolectan los requisitos iniciales o nuevos requisitos a añadir en esta
iteración.

**Análisis de riesgo:** basándonos en los requisitos decidimos si somos capaces o no de desarrollar el software y se toma la decisión de continuar o no continuar.

**Ingeniería:** en el que se desarrolla un prototipo basado en los requisitos obtenidos en la fase de planificación.

**Evaluación del cliente:** el cliente comenta el prototipo. Si está conforme con él se acaba el proceso, si no se añaden los nuevos requisitos en la siguiente iteración

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/39/ModeloEspiral.svg/359px-ModeloEspiral.svg.png)

### INCREMENTAL
Permite construir el proyecto en etapas incrementales en donde cada etapa agrega funcionalidad. Estas etapas, consisten en requerimientos, diseño, codificación, pruebas y entrega. Permite entregar al cliente un producto más rápido en comparación del modelo en cascada. 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSw6WFIUEJsvSha8Xu_IrJtOqwsl7PIEyXLqTZWYDXpT5liZOZ2MX6RbTkj57oESwAJ24I&usqp=CAU)

**Ventajas:**
* La solución se va mejorando en forma progresiva a través de las múltiples iteraciones, incrementa el entendimiento del problema y de la solución por medio de los refinamientos sucesivos.
* Los clientes no esperan hasta el fin del desarrollo para utilizar el sistema. Pueden empezar a usarlo desde el primer incremento.
* Los clientes pueden aclarar los requisitos que no tengan claros, conforme ven las entregas del sistema.
* Se disminuye el riesgo de fracaso de todo el proyecto, ya que se puede distribuir en cada incremento.
* Las partes más importantes del sistema son entregadas primero, por lo cual se realizan más pruebas en estos módulos y se disminuye el riesgo de fallos.

**Desventaja:**
* Requiere de mucha planeación, tanto administrativa como técnica
* Requiere de metas claras para conocer el estado del proyecto.
* Es un proceso de desarrollo de software, creado en respuesta a las debilidades del modelo tradicional de cascada.

### Diseño Rápido de Aplicaciones (RAD)
La metodología de desarrollo conocida como diseño rápido de aplicaciones RAD (rapid application development) ha tomado gran auge debido a la necesidad que tienen las instituciones de crear aplicaciones funcionales en un plazo de tiempo corto. RAD es un ciclo de desarrollo diseñado para crear aplicaciones de computadoras de alta calidad. 

**Fases del RAD** 
1. Modelado de gestión
1. Modelado de datos
1. Modelado de proceso
1. Generación de aplicaciones
1. Pruebas de entrega

![](https://estilos-de.com/wp-content/uploads/2016/10/estilos-desarrollo_5.jpg)

**Ventajas:**

* Comprar puede ahorrar dinero en comparación con construir.
* Los entregables pueden ser fácilmente trasladados a otra plataforma.
* El desarrollo se realiza a un nivel de abstracción mayor.
* Visibilidad temprana.
* Mayor flexibilidad.
* Menor codificación manual.
* Mayor involucramiento de los usuarios.
* Posiblemente menos fallas.
* Posiblemente menor costo.
* Ciclos de desarrollo más pequeños.
* Interfaz gráfica estándar.

**Desventajas:**
* Comprar puede ser más caro que construir.
* Costo de herramientas integradas y equipo necesario.
* Progreso más difícil de medir.
* Menos eficiente.
* Menor precisión científica.
* Riesgo de revertirse a las prácticas sin control de antaño. 




