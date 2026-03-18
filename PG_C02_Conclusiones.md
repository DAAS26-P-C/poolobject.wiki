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



## Conclusiones Code Climate



## Conclusión de general

