En este apartado se presentan un conjunto de entidades de código con defectos identificadas.
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad \[subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una.
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|Alta concentración de defectos|Subsistema|org.freeplane.view|Paquete completo|458 clases, 3302 métodos|InCode|
|Complejidad Estructural|Subsistema|org.freeplane.core|Paquete completo|511 clases, 2844 métodos|InCode|
|Problemas de diseño en extensiones|Subsistema|org.freeplane.plugins|Paquete completo|248 clases, 1753 métodos|InCode|

### 

### Clases con defectos



**Defectos dentro de clases- Medibles**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|Clase demasiado grande (Large Class) |Clase |org.freeplane.view.swing.map.cloud.CloudView |Clase completa  |Severity = 6, número de métodos elevado |Incode + PMD Rule: TooManyMethod (line 42) |
|Clase demasiado grande (Large Class) |Clase |org.freeplane.core.utilTextUtils |Clase completa, a partir de la línea 20 |Alto número de metodos utilitarios y baja cohesion La clase posee una gran cantidad de metodos, es considerado para su refactorización |Eclipse PMD |
|Clase demasiado larga (Large Class) |Clase |org.freeplane.plugin.script.ScriptEditor |Clase completa |Acumulación de responsabilidades (UI y lógica) y elevado número de métodos |Eclipse PMD + Inspeccion manual |
|||||||
|||||||
|||||||

**Defectos dentro de clases- Complejidad innecesaria**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



**Defectos dentro de clases -  Duplicación**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|Magic Number|Método|org.freeplane.view.swing.map.MapView|Linea 2875 aproximadamente|Uso de valores literales en condiciones|Analisis de PMD (AvoidLiteralsInIfCondition)|
|Magic Number|Método|org.freeplane.core.util.TextUtils|Lineas: 284,286 y 288|Uso de los valores literales en las condiciones (handle Unicode)|Análisis de PMD en Eclipse (AvoidLiteralsInIfCondition)|
|Magic Numbre|Método|org.freeplane.plugin.script.ScriptEditor.java|Linea: 13|Uso de valores literales directamente en el código. Presenta una baja cohesión|InCode|



**Defectos dentro de clases -  Lógica condicional**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



**Defectos entre clases - Datos**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|Data Class|Clase|org.freeplane.view.swing.TextPainter|Empieza en la línea 32|Baja encapsulación  y acceso a muchos datos a través de métodos de acceso de getters/Setters|InCode + Análisis de PMD|
|Data Class|Clase|org.freeplane.core.util.IndexPar|Líneas aproximadas: De la 52-87|NOA bajo, lo que implica baja encapsulación debido a alto número de atributos públicos y una alta cohesión|InCode + Análisis de PMD|
|Data Class|Clase|org.freeplane.plugin.scripts.addons.AddOnProperties|Lineas: 17-58|La clase presenta una baja encapsulación al centrarse en el almacenamiento de datos mediante atributos y métodos de acceso (getters/setters)|InCode + Análisis de PMD|



**Defectos entre clases – Herencia**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



**Defectos entre clases – Responsabilidad**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|Feature Envy|Método|org.freeplane.view.swing.features.time.mindmapmode.nodelist.NodeListWithReplacement.getNodeHoldersAt(int row)|Método completo|Alto acoplamiento y uso intensivo de datos externos|InCode + inspección manual|



**Defectos entre clases- Adecuación al cambio**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



**Defectos entre clases- Biblioteca de clases**

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



### Métodos con defectos

|C1|C2|C3|C4|C5|C6|
|-|-|-|-|-|-|
|||||||
|||||||
|||||||
|||||||
|||||||
|||||||



