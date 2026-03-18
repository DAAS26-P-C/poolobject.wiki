## Conclusiones SonarQube

SonarQube es una herramienta de análisis estático de código ampliamente utilizada para evaluar la calidad del software de forma continua. Soporta más de 40 lenguajes de programación y se integra con plataformas como GitHub, GitLab, Bitbucket y Azure DevOps, estando disponible tanto en versión local como en la nube.



Su principal fortaleza es la profundidad del análisis que ofrece, proporcionando más de 50 métricas relacionadas con bugs, vulnerabilidades, code smells, cobertura, duplicaciones y complejidad. Además, permite configurar reglas de calidad mediante Quality Profiles y establecer condiciones mediante Quality Gates, lo que facilita el control automático de la calidad del código. También ofrece diversos indicadores gráficos que permiten visualizar el estado y evolución del proyecto, así como exportación de resultados en formatos como XML y JSON.



SonarQube destaca especialmente en el análisis de deuda técnica, ya que no solo la identifica, sino que también la cuantifica en términos de esfuerzo necesario para su corrección. Asimismo, permite gestionar los issues detectados, incluyendo la clasificación de falsos positivos y revisiones manuales.



En cuanto a estándares, cubre de forma completa varias características del modelo ISO/IEC 25000, como mantenibilidad, seguridad y fiabilidad. Su versión Community es de código abierto bajo licencia LGPL v3, aunque también dispone de versiones comerciales con funcionalidades avanzadas.



En resumen, SonarQube es una herramienta muy completa y potente para el análisis de calidad del código, especialmente adecuada para proyectos que requieren un control exhaustivo y detallado, siendo más avanzada que otras herramientas como Codacy en términos de profundidad y capacidad de configuración.



## Conclusiones CodeScene

CodeScene es una herramienta orientada al análisis evolutivo del código y a la priorización de la deuda técnica. Soporta 32 lenguajes y se integra de forma nativa con GitHub, GitLab, Bitbucket y Azure DevOps, disponible tanto en Cloud como On-Premise.

Su punto diferencial es el análisis basado en el histórico de Git, identificando Hotspots (zonas del código que cambian frecuentemente y tienen peor calidad). Su métrica principal, Code Health, agrega más de 25 factores como complejidad, duplicación y acoplamiento en una puntuación del 1 al 10, además de estimar el esfuerzo necesario para remediar la deuda técnica.

Sin embargo, no es una herramienta de seguridad: no detecta vulnerabilidades ni bugs por análisis estático, y su cobertura del estándar ISO/IEC 25000 se limita principalmente a Maintainability. Su licencia es comercial por suscripción basada en autores activos, aunque gratuita para proyectos open source.

En resumen, CodeScene es ideal cuando el objetivo es reducir deuda técnica y mejorar la mantenibilidad, pero no sustituye a herramientas como SonarQube en seguridad o detección de bugs.



## Conclusiones Codacy

Codacy es una herramienta de análisis estático de código enfocada en mejorar la calidad del software mediante la detección automática de problemas como vulnerabilidades, code smells y duplicaciones. Soporta más de 40 lenguajes de programación y se integra de forma nativa con plataformas como GitHub, GitLab y Bitbucket, estando disponible como servicio en la nube.



Su punto fuerte es la facilidad de uso y su integración directa con repositorios, analizando el código automáticamente cada vez que se realizan cambios. Proporciona métricas como complejidad, duplicación y cobertura, además de ofrecer indicadores gráficos que permiten visualizar la evolución del proyecto. También permite exportar resultados en formato CSV y gestionar los issues detectados, incluyendo la posibilidad de marcar falsos positivos. Aunque no calcula la deuda técnica de forma explícita como otras herramientas, sí permite identificarla a través de problemas de mantenibilidad.



En cuanto a estándares, Codacy cubre parcialmente el modelo ISO/IEC 25000, principalmente en aspectos de mantenibilidad, seguridad y fiabilidad. Su modelo de licencia combina opciones gratuitas y comerciales, siendo accesible para proyectos open source.



En resumen, Codacy es una herramienta adecuada para integrar control de calidad de forma sencilla en proyectos modernos, especialmente en entornos colaborativos, aunque ofrece un análisis menos profundo que herramientas como SonarQube en ciertos aspectos avanzados



## Conclusiones Code Climate (Qlty Actualmente)

Code Climate, actualmente conocido como Qlty, es una herramienta de análisis estático de código orientada a mejorar la calidad del software mediante la detección de problemas de mantenibilidad y buenas prácticas. Soporta más de 10 lenguajes de programación y se integra principalmente con plataformas como GitHub y GitLab, estando disponible como servicio en la nube.

Su principal ventaja es la simplicidad y facilidad de integración, proporcionando métricas relacionadas con la calidad del código como complejidad, duplicación y cobertura. Además, ofrece diversos indicadores gráficos que permiten visualizar el estado del proyecto y su evolución a lo largo del tiempo, así como exportación de resultados en formatos como HTML y JSON.

Code Climate permite configurar reglas de análisis y gestionar los issues detectados, incluyendo la posibilidad de marcar falsos positivos. También ofrece funcionalidades relacionadas con la deuda técnica, ayudando a identificar problemas de mantenibilidad, aunque su análisis es menos detallado que el de herramientas más completas como SonarQube.

En cuanto a estándares, cubre parcialmente el modelo ISO/IEC 25000, principalmente en aspectos de mantenibilidad y seguridad. Su modelo de licencia es freemium, combinando funcionalidades gratuitas con opciones de pago más avanzadas.

En resumen, Code Climate (Qlty) es una herramienta adecuada para proyectos que buscan una integración sencilla y un análisis básico de calidad de código, aunque con menor profundidad y capacidad de configuración en comparación con herramientas como SonarQube.



## Conclusión de general

Tras evaluar las cuatro herramientas, queda claro que cada una ocupa un nicho diferente dentro del análisis de calidad del software. SonarQube es la opción más completa y potente, con soporte para más de 40 lenguajes, más de 50 métricas, cobertura amplia del estándar ISO/IEC 25000 y capacidades avanzadas de configuración mediante Quality Profiles y Quality Gates, siendo la más adecuada para entornos empresariales que requieren un control exhaustivo del código.

CodeScene destaca por su enfoque único basado en el histórico de Git, siendo especialmente útil para priorizar la deuda técnica mediante Hotspots y Code Health, aunque no cubre seguridad ni detección de bugs por análisis estático. Codacy representa un punto intermedio: fácil de integrar y usar, con soporte para más de 40 lenguajes y cobertura parcial de métricas de mantenibilidad, seguridad y fiabilidad, aunque con menor profundidad que SonarQube. Por último, Code Climate (Qlty) es la opción más sencilla, adecuada para proyectos que buscan una integración rápida y un análisis básico de calidad, pero con las capacidades más limitadas del grupo.

En resumen, la elección de una herramienta u otra dependerá del objetivo del equipo: si se prioriza seguridad y análisis profundo, SonarQube es la mejor opción; si el foco es la mantenibilidad y la deuda técnica, CodeScene es la más indicada; y si se busca simplicidad de integración, Codacy o Qlty son alternativas válidas.

