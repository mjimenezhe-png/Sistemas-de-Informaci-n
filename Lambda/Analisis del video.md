# 🎥 Análisis del Vídeo: Introducción a AWS Lambda

El vídeo explica **qué es el servicio AWS Lambda**, cómo funciona dentro de la plataforma **Amazon Web Services (AWS)**, cuáles son sus características principales y proporciona ejemplos de uso.

---

## Puntos Clave del Vídeo

* **AWS Lambda** es un **servicio de cómputo dirigido por eventos** que permite ejecutar código sin tener que aprovisionar o administrar servidores (**"serverless"**).
* La ventaja principal es **pagar solo por el tiempo de ejecución** del código, así como la capacidad de **escalar automáticamente** según la demanda.
* **Componentes:**
    * La **función Lambda** (el código).
    * El **desencadenador/evento** (ej. subida a almacenamiento, petición HTTP, etc.).
    * La configuración de **memoria/tiempo de ejecución**.
    * La **infraestructura subyacente es gestionada por AWS**.
* **Ejemplos de uso:** Procesar datos en almacenamiento (S3), responder a peticiones API (con API Gateway), integrar microservicios, tareas de *backend* ligero.
* **Aspectos cubiertos:** Tiempo máximo de ejecución (hasta 15 minutos), asignación de memoria, escalado automático, la "no afinidad" a instancias específicas, y el enfoque del desarrollador en el **código** y no en la **infraestructura**.

---

## ⚙️ Aspectos Técnicos Importantes

* **Configuración de Memoria y CPU:** Es esencial configurarla correctamente, ya que en AWS Lambda la **CPU va ligada a la asignación de memoria** ($\text{Más memoria} \implies \text{Más CPU}$), lo cual impacta directamente en el rendimiento.
* **Diseño sin estado *("Stateless")*:** Las funciones deben diseñarse **sin estado**, ya que cada invocación puede ocurrir en un entorno diferente y **no se garantiza la retención de datos en memoria** entre invocaciones.
* **Tiempos de Ejecución:** Tienen un **tiempo máximo de ejecución** (máx. 15 minutos).
* **Costos:** Aunque es generalmente **eficiente en costos** ("barato"), es vital modelar correctamente el uso. Un número muy alto de invocaciones o una asignación de memoria excesiva pueden incrementar los costos.
* **Modelo *Serverless*:** Implica que el arquitecto debe **pensar de manera diferente** que al administrar servidores tradicionales.

---

## ✨ Buenas Prácticas

* Mantener las funciones **ligeras**.
* Diseñar pensando en **eventos**.
* Evitar **estados persistentes** dentro de la misma función.
* **Combinar Lambda con otros servicios de AWS** (como API Gateway, S3, DynamoDB) para construir arquitecturas más amplias y robustas.

---

## Conclusión

En general, este vídeo es **excelente** para entender qué es Lambda, cómo funciona y por qué es una tecnología clave en el contexto *cloud/serverless*. Permite pensar en cómo diseñar sistemas **escalables, eficientes en coste y automatizados**.
