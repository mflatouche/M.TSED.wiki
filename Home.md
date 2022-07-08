M.TSED
Curso básico de Transporte de Sedimentos en HEC-RAS 1D

<div align="center">
<br><img alt="R.LTWB" src="https://github.com/rcfdtools/R.LTWB/blob/main/.icons/R.LTWB.svg" width="250px">
<br><b>Balance  hidrológico  de  largo  plazo  para  estimación  de  caudales  medios  usando  SIG.</b><br>Long-term water balance by r.cfdtools@gmail.com<br><br>  
</div>

# Introducción
En este curso aprenderás a modelar transporte de sedimentos en cauces en una dimensión utilizando la herramienta HEC-RAS. El curso está divido en tres módulos: en el primer módulo aprenderás los conceptos básicos para entender los procesos y factores que afectan el transporte de sedimentos en un cauce aluvial, en el segundo módulo se presentan algunas ecuaciones para el cálculo del potencial de transporte de sedimentos y ejemplos de cómo utilizarlas, y en el tercer módulo aprenderás a utilizar la herramienta HEC-RAS para el transporte de sedimentos en 1D aplicado a un caso de estudio.

## Requerimientos
* [HEC-RAS 6.2](https://www.hec.usace.army.mil/software/hec-ras/download.aspx)

# Sección 1 - Definiciones básicas
En este módulo aprenderás los conceptos básicos para entender los procesos y factores que afectan el transporte de sedimentos en un cauce aluvial.

|Tema|Descripción|
|----|----|
|Clasificación de ríos y cauces| Clasificación de los cauces y los patrones de cauce con base en los criterios de Schumm.|
|Transporte de sedimentos| Clasificación del transporte de sedimentos según el origen del material y el modo de transporte. Terminología del transporte de sedimentos.|
|Potencia de la corriente| Definición y usos|
|Predicción sobre la respuesta general de un río al cambio| Estimaciones cualitativas. Explicación de las relaciones generales. Analogía de la balanza de Lane. Ejemplo|
|Movimiento incipiente| Estudio del movimiento incipiente. Aproximación de esfuerzos cortantes de Shields.|
|Acorazamiento| Explicación del proceso de acorazamiento de un lecho.|

# Sección 2 - Cálculo del potencial de transporte de sedimentos
En este módulo aprenderás el origen de algunas ecuaciones de estimación del potencial de transporte de sedimentos y cómo utilizarlas.

|Tema|Descripción|
|----|----|
|Transporte por arrastre| Ecuaciones: Meyer-Peter and Müller (MPM) y Wilcock and Crowe. Ejemplos|
|Transporte por suspensión| Ecuaciones: |
|Transporte total| Ecuaciones: Ackers and White, Engelund-Hansen, Laursen-Copeland, Toffaleti, MPM-Toffaleti y Yang|

# Sección 3 - Modelo de transporte de sedimentos en HEC-RAS 1D
En este último módulo crearás un modelo de transporte de sedimentos para el caso de estudio presentado.

|Tema|Descripción|
|----|----|
|Funcionamiento del modelo de HEC-RAS 1D| Explicación de las ecuaciones básicas que utiliza HEC-RAS para realizar el cálculo del transporte de sedimentos.|
|Presentación caso de estudio| Contexto general del proyecto que se va a realizar.|
|Información de campo| Información de campo necesaria para construir el modelo de transporte de sedimentos en 1D.|
|Datos del modelo. Archivo de geometría| Generación del archivo de geometría del modelo.|
|Datos del modelo. Archivo de caudal| Generación del archivo de caudal del modelo. Diferencias entre modelación con flujo "quasi-unsteady" y flujo "unsteady". Computational increment.|
|Datos del modelo. Archivo de sedimentos| Generación del archivo de sedimentos del modelo. Consideraciones. Bed Change Options.|
|Crear plan de transporte de sedimentos| Definir un plan de transporte de sedimentos y ejecutarlo. Opciones de cálculo. Sediment Output Options.|
|Visualización e interpretación de resultados| Opciones de visualización de resultados. Time series, cross sections, profiles.|

# Referencias
* Federal Agency Stream Restoration Working Group. (2001). *Stream Corridor Restoration: Principles, Processes, and Practices*. FISRWG. Obtenido de United States Department of Agriculture: https://www.nrcs.usda.gov/wps/portal/nrcs/detailfull/national/water/manage/restoration/?cid=stelprdb1043448
* Hydrologic Engineering Center. (s.f.). Hydrologic Engineering Center's (CEIWR-HEC) River Analysis System (HEC-RAS). Obtenido de 1D Sediment Transport Technical Reference Manual: https://www.hec.usace.army.mil/confluence/rasdocs/rassed1d/1d-sediment-transport-technical-reference-manual
* Rodríguez Díaz, H. A. (2010). *Hidráulica Fluvial. Fundamentos y aplicaciones. Socavación. Colombia: Editorial Escuela Colombiana de Ingeniería*.
