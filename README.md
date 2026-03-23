# GreenTech-MVP-Sostenible_Version_Ismael_Frias_Fernandez

## 1. Contexto y Auditoría Técnica
El MVP original presentaba graves deficiencias de "bloatware" (software inflado). Se utilizaban frameworks mastodónticos (Bootstrap, jQuery, Moment.js, FontAwesome) para resolver problemas triviales de interfaz. Este sobrepeso digital requiere mayor potencia de procesamiento, acelerando el agotamiento de baterías en dispositivos móviles y fomentando la obsolescencia programada.

## 2. Solución Aplicada (Ecodiseño)
Se ha aplicado una refactorización basada en los principios de las Web Sustainability Guidelines (WSG) [1]:
* **Eliminación de dependencias:** Transición a Vanilla JS y CSS nativo.
* **Optimización de recursos:** Sustitución de iconografía pesada por SVGs en línea y reducción de peticiones HTTP en fuentes tipográficas.
* **Eficiencia de red:** Implementación de *lazy loading* (`loading="lazy"`) y asincronía visual (`decoding="async"`) en imágenes de alta resolución.

## 3. Impacto Físico y Economía Circular (ASG)
La optimización del código trasciende la pantalla y tiene un impacto directo en el mundo físico [2]:
* **Reducción del Carbono Embebido:** Al requerir menor ancho de banda, se disminuye la carga de trabajo de los servidores y nodos de red, reduciendo el consumo energético de la infraestructura global.
* **Prevención de la Obsolescencia Programada:** Un código ligero permite que dispositivos de gama baja o antiguos procesen la web con fluidez. Evitar que el usuario perciba su teléfono como "lento" retrasa la compra de nuevo hardware, reduciendo significativamente la generación de basura electrónica (e-waste) [3].

## Referencias
[1] W3C, "Web Sustainability Guidelines (WSG) 1.0," World Wide Web Consortium, 2023. [Online]. Available: https://www.w3.org/TR/wsgl/
[2] Green Software Foundation, "Green Software Practitioner Course," 2024. [Online]. Available: https://learn.greensoftware.foundation/
[3] R. Verdecchia, P. Lago, I. Malavolta, y G. Procaccianti, "Green IT and Green Software Engineering: A Systematic Mapping Study," arXiv preprint arXiv:2102.04945, 2021. [Online]. Available: https://arxiv.org/abs/2102.04945
