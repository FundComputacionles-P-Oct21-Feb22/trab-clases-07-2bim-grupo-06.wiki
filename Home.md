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
* Mayor involucramiento de los usuarios.
* Posiblemente menos fallas y costo.
* Interfaz gráfica estándar.

**Desventajas:**
* Comprar puede ser más caro que construir.
* Costo de herramientas integradas y equipo necesario.
* Progreso más difícil de medir.
* Menos eficiente.
* Menor precisión científica.
* Riesgo de revertirse a las prácticas sin control de antaño. 

## Tipos de Metodologías - Agiles 

El Manifiesto Ágil describe, a grandes rasgos, cuáles son los principios en los que se basan los métodos reconocidos como ágiles. Este manifiesto propone un enfoque orientado hacia la participación del usuario y del cliente, más que hacia los procesos las herramientas, trabajando más en el software y menos en la documentación, colaborando más con los clientes en el en cambio, negocie y responda a los cambios sacrificando mano de obra si es necesario, el “Manifiesto Ágil” define los cuatro valores principales por los cuales deben guiarse las metodologías ágiles.

![](https://www.luisan.net/blog/wp-content/uploads/2019/08/metodologias-agiles-1200.jpg)

**Ventajas:**

1.Simplificación de la sobrecarga de procesos

2.Calidad mejorada

3.Mejorar la previsibilidad a través de una mejor gestión del riesgo

4.Mejor perfil de productividad 

5.Capacidad para aprovechar las inversiones realizadas

6.Realimentación continua con el cliente 

7.Equipo motivado


### PROGRAMACION EXTREMA

La programación extrema puede marcar un gran avance en la ingeniería de software. Esta nueva forma de trabajar fue creada por Beck, Ward Cunninghamn y Ron Jeffries a finales de los 90, La programación extrema ha pasado de ser una idea para un único proyecto a inundar todas las fábricas de software.
![](https://www.diegocalvo.es/wp-content/uploads/2018/04/Metodolog%C3%ADa-XP-Programaci%C3%B3n-Extrema.jpg)  

### SCRUM

El concepto de Scrum se originó en los procesos de desarrollo utilizados en productos exitosos en Japón y Estados Unidos. La metodología de trabajo Scrum tuvo sus principios básicos en la década de 1980, que fue desarrollado debido a su necesidad de reingeniería de procesos por Goldratt, Takeuchi Nonaka.
![](https://i0.wp.com/itsoftware.com.co/content/wp-content/uploads/2016/07/scrum1.jpg)

### CRYSTAL

Crystal Clear es la encarnación más simplificada del y la que tiene la mayor cantidad de documentación disponible. Se define con un gran énfasis en el y muy ligeramente en comparación con los entregables, crystal ejecuta iteraciones cortas con comentarios frecuentes de usuarios/clientes, lo que minimiza la necesidad de productos intermedios.

![](https://isi2018.files.wordpress.com/2018/04/fondo.png?w=736)

### Kanban

Esta metodología se originó a partir de la aplicación de procesos JIT diseñados por la empresa automotriz Toyota, en los cuales se utilizaron mapas visuales para identificar las necesidades en la cadena productiva. Kanban se basa en la idea de que el trabajo en él debe ser limitado y que nosotros solo debemos comenzar algo nuevo una vez que se haya entregado o movido un bloque de trabajo a otra función más adelante en la cadena .

![](https://tecnosoluciones.com/wp-content/uploads/2020/07/Cabecera-Art%C3%ADculos-3.jpg)

### FEATURE DRIVEN DEVELOPMENT (FDD)

La metodología ágil FDD, con sus siglas en inglés Driven Development, fue impulsada por Jeff de Luca y Meter Coad en los años 80,Al igual que otras metodologías adaptativas, se centra en iteraciones cortas que ofrecen una funcionalidad tangible. Este enfoque no se enfoca en obtener el sino más bien en cómo se logran las fases y compilación. Sin embargo, fue diseñado para funcionar con otro software de desarrollo y no requiere el uso de ningún proceso específico.

### ADAPTIVE SOFTWARE DEVELOPMENT (ASD)

Esta metodología se basa en la idea de que las necesidades del cliente cambian constantemente durante el desarrollo y la entrega del proyecto. Esta técnica fue desarrollada por Jim Highsmith y Bayer a principios de la década de 1990. La novedad de esta metodología es que no es realmente una metodología de desarrollo de software, sino un método/técnica de inculcar una cultura adaptativa en el negocio.

![](http://4.bp.blogspot.com/-gieDKNPAgiM/TtcCr5uhywI/AAAAAAAAAN8/gnICFABpGAU/s1600/das1.jpg)

### LEAN DEVELOPMENT (LD) Y LEAN SOFTWARE DEVELOPMENT (LSD)

El desarrollo Lean es una adaptación a entornos de software de el método de producción que tiene Toyota para pequeños equipos de programadores. Se basa principalmente en construir un equipo fuerte, altamente preparado, capaz de realizar cualquier tarea en poco tiempo, dejando todo a la eficiencia y la calidad de los componentes del equipo e ignorando los procesos burocráticos que normalmente implican tener un sistema de producción predefinido.

![](http://www.netmind.net/es/wp-content/uploads/2016/09/Principios-lean-software-development.png)

### PROCESO UNIFICADO DE DESARROLLO SOFTWARE

El proceso de desarrollo unificado es una metodología de software basada en componentes e interfaces bien . Junto con el lenguaje de modelado unificado , es el estándar más utilizado para el análisis , la implementación y la documentación de objetos. sistemas orientados. Es un proceso que puede ser especializado para una variedad de sistemas de software, en diferentes áreas de aplicación, diferentes organizaciones, diferentes niveles de habilidad y diferentes tamaños.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/Fases_y_Flujos_de_trabajo_en_PUR.svg/400px-Fases_y_Flujos_de_trabajo_en_PUR.svg.png)


## Bibliografía

Gabriel, E., & Pacienzia. (Diciembre, 2015). Recuperado de https://repositorio.uca.edu.ar/bitstream/123456789/522/1/metodologias-desarrollo-software.pdf

‌



