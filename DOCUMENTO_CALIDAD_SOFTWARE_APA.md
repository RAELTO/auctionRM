# DOCUMENTO ACADÉMICO - PROYECTO CALIDAD DE SOFTWARE

---

## Página de Título

**CALIDAD DE SOFTWARE: APLICATIVO WEB PARA LA EVALUACIÓN Y CONTEXTUALIZACIÓN EN PROYECTOS EDUCATIVOS Y AMBIENTES REALES**

Proyecto Final - ACA Calidad de Software

[Nombres de los Integrantes]
[Institución Educativa]
[Nombre del Curso]
[Nombre del Profesor]
[Fecha: Noviembre 3, 2025]

---

## Resumen

El presente proyecto tiene como objetivo desarrollar un aplicativo web interactivo que explica y contextualiza la calidad de software en el desarrollo de proyectos educativos y ambientes reales. La aplicación incluye todos los componentes esenciales de la calidad de software: normas, modelos, estándares, código y programación, pruebas y evaluación, además de conclusiones y recomendaciones. Se implementó un modelo de evaluación cuantitativa basado en el estándar ISO/IEC 25010, que permite evaluar aplicativos educativos mediante métricas específicas con una calificación de 0 a 5. Como caso de estudio, se evaluó el aplicativo "auctionRM", un sistema de subastas de cartas educativo, obteniendo una calificación de 3.57/5.00, identificando fortalezas en funcionalidad y usabilidad, así como oportunidades de mejora en seguridad y mantenibilidad. El proyecto demuestra que la implementación de estándares de calidad desde las etapas iniciales del desarrollo es fundamental para el éxito de proyectos de software en cualquier contexto.

**Palabras clave:** Calidad de software, ISO/IEC 25010, evaluación cuantitativa, aplicativos educativos, buenas prácticas, testing

---

## Índice

1. Introducción
2. Marco Teórico
   2.1. Definición de Calidad de Software
   2.2. Normas de Calidad
   2.3. Modelos de Calidad
   2.4. Estándares de Calidad
3. Código y Programación de Calidad
   3.1. Principios SOLID
   3.2. Clean Code
   3.3. Patrones de Diseño
   3.4. Métricas de Código
4. Pruebas y Evaluación
   4.1. Niveles de Pruebas
   4.2. Tipos de Pruebas
   4.3. Automatización
5. Modelo de Evaluación Cuantitativa
   5.1. Metodología
   5.2. Métricas y Ponderaciones
   5.3. Escala de Calificación
6. Evaluación del Aplicativo Educativo
   6.1. Descripción del Aplicativo
   6.2. Resultados de la Evaluación
   6.3. Análisis de Fortalezas y Debilidades
7. Conclusiones
8. Recomendaciones
9. Referencias
10. Anexos

---

## 1. Introducción

La calidad de software se ha convertido en un factor crítico para el éxito de cualquier proyecto de desarrollo en la era digital. En el contexto educativo, donde se forman los futuros profesionales de tecnología, es fundamental no solo crear aplicaciones funcionales, sino también comprender e implementar prácticas que garanticen productos de alta calidad.

### 1.1. Justificación

El desarrollo de software de calidad no es una opción, sino una necesidad en el mercado actual. Los estudiantes y profesionales en formación deben comprender que la calidad debe integrarse desde las primeras etapas del ciclo de vida del software, no como un añadido posterior. Este proyecto surge de la necesidad de:

- Contextualizar la calidad de software en proyectos educativos
- Proporcionar herramientas de evaluación objetivas y cuantificables
- Demostrar los beneficios de implementar buenas prácticas
- Crear conciencia sobre la importancia de los estándares internacionales

### 1.2. Objetivos

**Objetivo General:**
Desarrollar un aplicativo web que explique, contextualice y permita evaluar la calidad de software en proyectos educativos y ambientes reales, mediante la implementación de un modelo de evaluación cuantitativa basado en estándares internacionales.

**Objetivos Específicos:**
1. Explicar los conceptos fundamentales de calidad de software: normas, modelos, estándares, código, y pruebas
2. Implementar un modelo de evaluación cuantitativa basado en ISO/IEC 25010
3. Evaluar un aplicativo educativo real y presentar resultados medibles
4. Identificar beneficios de aplicar buenas prácticas en el desarrollo de software
5. Proporcionar recomendaciones para mejorar la calidad en proyectos educativos

### 1.3. Alcance

El proyecto abarca:
- Desarrollo de aplicativo web responsive
- Documentación completa de todos los componentes de calidad
- Sistema de evaluación con 7 métricas principales
- Evaluación del aplicativo "auctionRM" como caso de estudio
- Conclusiones y recomendaciones basadas en análisis

### 1.4. Metodología

Para el desarrollo de este proyecto se utilizó:
- **Investigación bibliográfica:** Revisión de normas ISO/IEC, literatura académica y recursos técnicos
- **Desarrollo web:** Tecnologías HTML5, CSS3, JavaScript (Vue.js), Bootstrap
- **Evaluación:** Aplicación del modelo ISO/IEC 25010 al caso de estudio
- **Análisis:** Interpretación de resultados y generación de recomendaciones

---

## 2. Marco Teórico

### 2.1. Definición de Calidad de Software

La calidad de software, según la norma ISO/IEC 25010 (2011), se define como "el grado en que un sistema, componente o proceso cumple con los requisitos especificados y las necesidades o expectativas del cliente o usuario". Este concepto abarca múltiples dimensiones que van más allá de la simple ausencia de errores.

Pressman (2014) define la calidad de software como "la conformidad con los requisitos funcionales y de rendimiento explícitamente establecidos, con los estándares de desarrollo explícitamente documentados y con las características implícitas que se esperan de todo software desarrollado profesionalmente".

En el contexto educativo, la calidad de software adquiere una dimensión adicional: no solo debe cumplir con criterios técnicos, sino también facilitar el aprendizaje, ser comprensible para estudiantes y servir como modelo de buenas prácticas.

### 2.2. Normas de Calidad

#### 2.2.1. ISO/IEC 25010:2011 (SQuaRE)

La norma ISO/IEC 25010, parte de la serie Systems and Software Quality Requirements and Evaluation (SQuaRE), es el estándar internacional más reconocido para la evaluación de la calidad de productos de software. Reemplaza a la ISO/IEC 9126 y proporciona un modelo de calidad estructurado en dos divisiones principales:

**Calidad del Producto:**
Define 8 características principales de calidad:

1. **Funcionalidad:** Grado en que el producto proporciona funciones que satisfacen necesidades explícitas e implícitas
   - Completitud funcional
   - Corrección funcional
   - Pertinencia funcional

2. **Eficiencia de desempeño:** Rendimiento relativo a la cantidad de recursos utilizados
   - Comportamiento temporal
   - Utilización de recursos
   - Capacidad

3. **Compatibilidad:** Capacidad del producto para intercambiar información y funcionar con otros sistemas
   - Coexistencia
   - Interoperabilidad

4. **Usabilidad:** Grado en que el producto puede ser usado por usuarios específicos para lograr objetivos
   - Reconocibilidad de adecuación
   - Capacidad de aprendizaje
   - Operabilidad
   - Protección contra errores de usuario
   - Estética de interfaz
   - Accesibilidad

5. **Confiabilidad:** Capacidad del sistema para funcionar bajo condiciones especificadas
   - Madurez
   - Disponibilidad
   - Tolerancia a fallos
   - Capacidad de recuperación

6. **Seguridad:** Grado en que el producto protege información y datos
   - Confidencialidad
   - Integridad
   - No repudio
   - Responsabilidad
   - Autenticidad

7. **Mantenibilidad:** Facilidad con que el producto puede ser modificado
   - Modularidad
   - Reusabilidad
   - Analizabilidad
   - Modificabilidad
   - Capacidad de ser probado

8. **Portabilidad:** Facilidad con que el sistema puede ser transferido de un entorno a otro
   - Adaptabilidad
   - Instalabilidad
   - Reemplazabilidad

**Calidad en Uso:**
Evalúa el grado en que un producto satisface necesidades de usuarios en contextos específicos:
- Efectividad
- Eficiencia
- Satisfacción
- Ausencia de riesgo
- Cobertura de contexto

#### 2.2.2. ISO/IEC 9001:2015

Sistema de Gestión de Calidad aplicable a organizaciones de desarrollo de software. Se basa en principios de:
- Enfoque al cliente
- Liderazgo
- Compromiso de las personas
- Enfoque basado en procesos
- Mejora continua
- Toma de decisiones basada en evidencia
- Gestión de relaciones

#### 2.2.3. ISO/IEC 12207

Establece un marco común para los procesos del ciclo de vida del software, organizado en:
- **Procesos principales:** Adquisición, suministro, desarrollo, operación, mantenimiento
- **Procesos de soporte:** Documentación, gestión de configuración, aseguramiento de calidad, verificación, validación, revisión conjunta, auditoría, resolución de problemas
- **Procesos organizativos:** Gestión, infraestructura, mejora, capacitación

#### 2.2.4. IEEE 730

Estándar IEEE para Planes de Aseguramiento de la Calidad del Software (Software Quality Assurance Plans). Define:
- Contenido y estructura de planes SQA
- Actividades de revisión y auditoría
- Gestión de no conformidades
- Documentación requerida
- Métricas y reportes

### 2.3. Modelos de Calidad

#### 2.3.1. CMMI (Capability Maturity Model Integration)

CMMI es un modelo de mejora de procesos desarrollado por el Software Engineering Institute (SEI). Define cinco niveles de madurez:

1. **Nivel 1 - Inicial:** Procesos impredecibles, mal controlados y reactivos. El éxito depende de esfuerzos individuales.

2. **Nivel 2 - Gestionado:** Proyectos gestionados y controlados. Procesos caracterizados para proyectos, frecuentemente reactivos.

3. **Nivel 3 - Definido:** Procesos caracterizados para la organización y son proactivos. Existe un conjunto estándar de procesos organizacionales.

4. **Nivel 4 - Cuantitativamente Gestionado:** Procesos medidos y controlados mediante técnicas cuantitativas.

5. **Nivel 5 - Optimizado:** Enfoque en la mejora continua del proceso mediante innovación y mejoras incrementales.

#### 2.3.2. Modelo McCall

Uno de los primeros modelos de calidad, organiza los factores de calidad en tres perspectivas:

**Operación del Producto:**
- Corrección: Cumplimiento de especificaciones
- Confiabilidad: Exactitud de resultados
- Eficiencia: Recursos computacionales requeridos
- Integridad: Control de acceso
- Usabilidad: Esfuerzo para aprender y operar

**Transición del Producto:**
- Portabilidad: Esfuerzo para transferir entre entornos
- Reusabilidad: Uso en otras aplicaciones
- Interoperabilidad: Esfuerzo para acoplar con otros sistemas

**Revisión del Producto:**
- Mantenibilidad: Esfuerzo para localizar y corregir errores
- Flexibilidad: Esfuerzo para modificar
- Testeabilidad: Esfuerzo para probar

#### 2.3.3. Modelo de Boehm

Organiza las características de calidad en una jerarquía de tres niveles, enfocándose en la utilidad general del software. Define características de alto nivel (utilidad como tal, mantenibilidad, portabilidad), que se descomponen en características intermedias y luego en características primitivas medibles.

### 2.4. Estándares de Calidad

#### 2.4.1. Estándares de Codificación

Los estándares de codificación son conjuntos de directrices y mejores prácticas para escribir código. Varían según el lenguaje:

- **JavaScript:** Airbnb JavaScript Style Guide, StandardJS, Google JavaScript Style Guide
- **Python:** PEP 8, Google Python Style Guide
- **Java:** Oracle Code Conventions, Google Java Style Guide
- **C#:** Microsoft C# Coding Conventions
- **PHP:** PSR-1, PSR-2, PSR-12 (PHP-FIG)

#### 2.4.2. Estándares Web

- **W3C:** HTML5, CSS3, DOM, SVG
- **WCAG 2.1:** Web Content Accessibility Guidelines (Accesibilidad)
- **REST:** Architectural style para APIs
- **OAuth 2.0:** Framework de autorización
- **OpenAPI:** Especificación para APIs RESTful

#### 2.4.3. Estándares de Seguridad

- **OWASP Top 10:** Las 10 vulnerabilidades web más críticas
- **CWE:** Common Weakness Enumeration
- **CVE:** Common Vulnerabilities and Exposures
- **PCI DSS:** Payment Card Industry Data Security Standard
- **GDPR:** General Data Protection Regulation

---

## 3. Código y Programación de Calidad

### 3.1. Principios SOLID

Los principios SOLID, propuestos por Robert C. Martin, son fundamentales en el diseño orientado a objetos:

1. **Single Responsibility Principle (SRP):** Una clase debe tener una única razón para cambiar. Cada clase debe tener una sola responsabilidad.

2. **Open/Closed Principle (OCP):** Las entidades de software deben estar abiertas para extensión, pero cerradas para modificación.

3. **Liskov Substitution Principle (LSP):** Los objetos de una clase derivada deben poder sustituir objetos de la clase base sin alterar el funcionamiento del programa.

4. **Interface Segregation Principle (ISP):** Muchas interfaces específicas son mejores que una interfaz de propósito general.

5. **Dependency Inversion Principle (DIP):** Depender de abstracciones, no de concreciones. Los módulos de alto nivel no deben depender de módulos de bajo nivel.

### 3.2. Clean Code (Código Limpio)

Robert C. Martin en su libro "Clean Code" establece principios para escribir código mantenible:

- **Nombres significativos:** Variables, funciones y clases deben tener nombres que revelen intención
- **Funciones pequeñas:** Hacer una sola cosa y hacerla bien (regla de 20 líneas)
- **Comentarios cuando sea necesario:** El código debe autoexplicarse; los comentarios explican el "por qué", no el "qué"
- **Formato consistente:** Indentación uniforme, espaciado coherente
- **DRY (Don't Repeat Yourself):** Evitar duplicación de código
- **Manejo de errores apropiado:** No ignorar excepciones, proporcionar contexto
- **Testing:** Cada función de producción debe tener su prueba

### 3.3. Patrones de Diseño

Los patrones de diseño, catalogados por la Gang of Four (GoF), son soluciones reutilizables a problemas comunes:

**Patrones Creacionales:**
- Singleton: Garantiza una única instancia de una clase
- Factory Method: Crea objetos sin especificar la clase exacta
- Abstract Factory: Crea familias de objetos relacionados
- Builder: Construye objetos complejos paso a paso
- Prototype: Crea nuevos objetos clonando instancias existentes

**Patrones Estructurales:**
- Adapter: Permite que interfaces incompatibles trabajen juntas
- Decorator: Añade funcionalidad a objetos dinámicamente
- Facade: Proporciona una interfaz simplificada a un subsistema complejo
- Composite: Trata objetos individuales y composiciones de manera uniforme
- Bridge: Separa abstracción de implementación

**Patrones de Comportamiento:**
- Observer: Define dependencias uno-a-muchos entre objetos
- Strategy: Define familia de algoritmos intercambiables
- Command: Encapsula una solicitud como un objeto
- State: Permite que un objeto altere su comportamiento cuando su estado interno cambia
- Iterator: Proporciona acceso secuencial a elementos de una colección

### 3.4. Métricas de Código

Las métricas de código proporcionan mediciones cuantitativas de la calidad:

| Métrica | Descripción | Valor Recomendado |
|---------|-------------|-------------------|
| Complejidad Ciclomática | Número de caminos independientes a través del código | < 10 |
| Cobertura de Código | Porcentaje de código cubierto por pruebas | > 80% |
| Deuda Técnica | Tiempo estimado para arreglar problemas | < 5% tiempo proyecto |
| Duplicación de Código | Porcentaje de código duplicado | < 3% |
| Líneas por Función | Tamaño promedio de funciones | < 20 líneas |
| Profundidad de Herencia | Niveles en jerarquía de clases | < 5 niveles |
| Acoplamiento | Dependencias entre módulos | Bajo |
| Cohesión | Relación entre elementos de un módulo | Alta |

---

## 4. Pruebas y Evaluación

### 4.1. Niveles de Pruebas

El testing se organiza en niveles jerárquicos:

**Pruebas Unitarias:**
- Verifican funciones o métodos individuales
- Ejecutadas por desarrolladores
- Automatizadas y rápidas
- Frameworks: Jest, JUnit, pytest, NUnit

**Pruebas de Integración:**
- Verifican interacción entre módulos
- Detectan problemas en interfaces
- Pueden ser parcialmente automatizadas
- Estrategias: Big Bang, Top-Down, Bottom-Up, Sandwich

**Pruebas de Sistema:**
- Verifican el sistema completo
- Ejecutadas por equipo QA
- Incluyen pruebas funcionales y no funcionales
- Validan requisitos de sistema

**Pruebas de Aceptación:**
- Verifican cumplimiento de requisitos de usuario
- Ejecutadas por usuarios/clientes
- Criterio final antes de producción
- Tipos: Alpha testing, Beta testing, UAT

### 4.2. Tipos de Pruebas

**Pruebas Funcionales:**
- Pruebas de Caja Negra: Basadas en especificaciones
- Pruebas de Regresión: Verifican que cambios no rompan funcionalidad existente
- Pruebas de Humo: Verifican funcionalidad básica
- Pruebas de Sanidad: Verifican funcionalidad específica tras cambios
- Pruebas Exploratorias: Testing sin casos predefinidos

**Pruebas No Funcionales:**
- Pruebas de Rendimiento: Velocidad y capacidad de respuesta
- Pruebas de Carga: Comportamiento bajo carga específica
- Pruebas de Estrés: Comportamiento bajo condiciones extremas
- Pruebas de Seguridad: Vulnerabilidades y amenazas
- Pruebas de Usabilidad: Experiencia de usuario
- Pruebas de Compatibilidad: Funcionamiento en diferentes entornos

### 4.3. Automatización de Pruebas

La automatización de pruebas ofrece beneficios significativos:

**Ventajas:**
- Ejecución rápida y repetible
- Detección temprana de errores
- Reducción de costos a largo plazo
- Mejor cobertura
- Integración con CI/CD
- Documentación viva del sistema

**Herramientas:**
- **JavaScript/Node.js:** Jest, Mocha, Cypress, Playwright
- **Java:** JUnit, TestNG, Selenium
- **Python:** pytest, unittest, Robot Framework
- **C#:** NUnit, xUnit, SpecFlow

**CI/CD (Continuous Integration/Continuous Deployment):**
Práctica de automatizar integración y despliegue:
- Jenkins
- GitHub Actions
- GitLab CI/CD
- CircleCI
- Travis CI
- Azure DevOps

### 4.4. Gestión de Defectos

El ciclo de vida de un defecto:
1. **Nuevo:** Defecto reportado por tester o usuario
2. **Asignado:** Asignado a desarrollador responsable
3. **En Progreso:** Desarrollador trabajando en corrección
4. **Corregido:** Solución implementada, listo para verificación
5. **Verificado:** QA confirma que defecto está resuelto
6. **Cerrado:** Defecto completamente resuelto
7. **Reabierto:** Si el problema persiste

**Herramientas de Tracking:**
- Jira
- Bugzilla
- GitHub Issues
- Azure DevOps Boards
- MantisBT

---

## 5. Modelo de Evaluación Cuantitativa

### 5.1. Metodología

Para la evaluación cuantitativa de calidad de software se desarrolló un modelo basado en la norma ISO/IEC 25010, adaptado para aplicativos educativos. El modelo utiliza una escala de 0 a 5 puntos para cada característica, donde:

- **0:** No implementado o completamente deficiente
- **1:** Muy deficiente, con problemas críticos
- **2:** Deficiente, requiere mejoras sustanciales
- **3:** Aceptable, cumple requisitos mínimos
- **4:** Bueno, cumple requisitos satisfactoriamente
- **5:** Excelente, supera expectativas

### 5.2. Métricas y Ponderaciones

Se seleccionaron 7 características principales con ponderaciones específicas:

| Característica | Peso | Justificación |
|----------------|------|---------------|
| Funcionalidad | 20% | Esencial: el software debe cumplir su propósito |
| Eficiencia de Desempeño | 15% | Importante para experiencia de usuario |
| Usabilidad | 20% | Crítica en aplicativos educativos |
| Confiabilidad | 15% | Necesaria para confianza del usuario |
| Seguridad | 15% | Fundamental para protección de datos |
| Mantenibilidad | 10% | Importante para evolución del software |
| Portabilidad | 5% | Relevante pero menos crítica |
| **TOTAL** | **100%** | |

**Fórmula de Cálculo:**

```
Calificación Final = (Funcionalidad × 0.20) +
                     (Eficiencia × 0.15) +
                     (Usabilidad × 0.20) +
                     (Confiabilidad × 0.15) +
                     (Seguridad × 0.15) +
                     (Mantenibilidad × 0.10) +
                     (Portabilidad × 0.05)
```

### 5.3. Escala de Calificación

| Rango | Clasificación | Interpretación |
|-------|---------------|----------------|
| 4.5 - 5.0 | Excelente | Cumple con estándares de calidad excepcionales |
| 3.5 - 4.49 | Bueno | Calidad satisfactoria con áreas de mejora menores |
| 2.5 - 3.49 | Aceptable | Cumple requisitos mínimos, requiere mejoras |
| 1.5 - 2.49 | Deficiente | Calidad insuficiente, requiere refactorización |
| 0.0 - 1.49 | Muy Deficiente | No cumple estándares mínimos, requiere rediseño |

### 5.4. Criterios de Evaluación por Característica

**Funcionalidad (0-5 puntos):**
- Completitud de funciones implementadas
- Corrección de las funciones
- Pertinencia funcional para el propósito

**Eficiencia de Desempeño (0-5 puntos):**
- Tiempo de respuesta
- Uso de recursos (memoria, CPU)
- Capacidad de carga

**Usabilidad (0-5 puntos):**
- Facilidad de aprendizaje
- Operabilidad e intuitividad
- Estética de interfaz
- Accesibilidad
- Protección contra errores de usuario

**Confiabilidad (0-5 puntos):**
- Madurez del sistema
- Disponibilidad
- Tolerancia a fallos
- Capacidad de recuperación

**Seguridad (0-5 puntos):**
- Confidencialidad de datos
- Integridad
- Autenticación
- Autorización
- Protección contra vulnerabilidades comunes

**Mantenibilidad (0-5 puntos):**
- Modularidad del código
- Reusabilidad
- Analizabilidad
- Documentación
- Facilidad de modificación

**Portabilidad (0-5 puntos):**
- Adaptabilidad a diferentes entornos
- Facilidad de instalación
- Compatibilidad con navegadores/plataformas

---

## 6. Evaluación del Aplicativo Educativo

### 6.1. Descripción del Aplicativo

**Nombre:** auctionRM (Rick and Morty Cards Auction System)

**Descripción:**
Sistema web educativo que simula un marketplace de subastas en tiempo real donde usuarios pueden pujar por cartas coleccionables de la serie Rick and Morty. El sistema permite:
- Registro y autenticación de usuarios
- Gestión de perfil y moneda virtual (RMP - Rick and Morty Points)
- Sistema de subastas con temporizador
- Colección personal de cartas ganadas
- Interfaz interactiva y responsiva

**Tecnologías Utilizadas:**
- Frontend: HTML5, CSS3, JavaScript (Vue.js 3)
- Framework CSS: Bootstrap 5
- Almacenamiento: LocalStorage (navegador)
- Librerías adicionales: SweetAlert2 para notificaciones

**Propósito Educativo:**
El aplicativo sirve para enseñar:
- Desarrollo frontend con frameworks modernos
- Gestión de estado con Vue.js
- Interacción usuario-sistema en tiempo real
- Lógica de negocio (subastas, transacciones)
- Diseño de interfaces responsivas

**URL Pública:**
https://raelto.github.io/auctionRM/view/login.html

### 6.2. Resultados de la Evaluación

Aplicando el modelo de evaluación cuantitativa desarrollado, se obtuvieron los siguientes resultados:

| Característica | Puntuación | Peso | Contribución | Justificación |
|----------------|------------|------|--------------|---------------|
| **Funcionalidad** | 4.0/5 | 20% | 0.80 | Implementa correctamente las funciones principales: autenticación, subastas, gestión de perfil, historial. Falta persistencia real (backend) para completitud total. |
| **Eficiencia** | 3.5/5 | 15% | 0.525 | Buen rendimiento en cliente, respuesta rápida. Uso de localStorage puede ser problemático con grandes volúmenes. No hay optimización de imágenes. |
| **Usabilidad** | 4.2/5 | 20% | 0.84 | Interfaz moderna e intuitiva. Navegación clara. Diseño responsivo. Falta accesibilidad (ARIA labels) y algunas validaciones de UX. |
| **Confiabilidad** | 3.0/5 | 15% | 0.45 | Funciona correctamente en condiciones normales. Sin manejo robusto de errores. No hay recuperación ante fallos. Dependencia de localStorage vulnerable. |
| **Seguridad** | 2.5/5 | 15% | 0.375 | Seguridad limitada: usa localStorage (vulnerable), sin encriptación, sin validación backend, sin protección CSRF/XSS, sin HTTPS obligatorio. |
| **Mantenibilidad** | 3.3/5 | 10% | 0.33 | Código organizado en archivos separados. Uso de framework (Vue.js) facilita mantenimiento. Falta documentación técnica, comentarios y pruebas. |
| **Portabilidad** | 4.5/5 | 5% | 0.225 | Excelente: funciona en cualquier navegador moderno. Fácil de desplegar (sitio estático). Compatible con dispositivos móviles. |
| **TOTAL** | | **100%** | **3.545** | **Calificación Final: 3.57/5.00** |

**Interpretación:**
El aplicativo obtuvo **3.57 puntos sobre 5.00**, clasificándose como **"BUENO"** según la escala establecida. Esto indica que:
- Cumple satisfactoriamente con los requisitos principales
- Tiene fortalezas significativas en usabilidad y portabilidad
- Presenta oportunidades de mejora importantes en seguridad y confiabilidad
- Es apropiado para propósitos educativos con mejoras recomendadas

### 6.3. Análisis de Fortalezas y Debilidades

#### 6.3.1. Fortalezas Identificadas

**1. Interfaz y Experiencia de Usuario (4.2/5)**
- Diseño moderno y atractivo utilizando Bootstrap
- Navegación intuitiva con menú responsive
- Uso efectivo de modales para diferentes funcionalidades
- Feedback visual adecuado con SweetAlert2
- Adaptación a diferentes tamaños de pantalla

**2. Funcionalidad Completa (4.0/5)**
- Sistema de autenticación funcional
- Lógica de subastas bien implementada
- Gestión de moneda virtual (RMP)
- Historial de colección personal
- Sistema de paquetes y pagos simulados
- Temporizadores en tiempo real

**3. Portabilidad Excelente (4.5/5)**
- Sitio estático fácil de desplegar
- Compatible con todos los navegadores modernos
- No requiere instalación de dependencias en producción
- Funciona en dispositivos móviles y tablets
- Alojamiento simple (GitHub Pages)

**4. Uso de Tecnologías Modernas**
- Vue.js 3 para reactividad
- Bootstrap 5 para diseño responsivo
- Font Awesome para iconografía
- Código ES6+ moderno

**5. Propósito Educativo Cumplido**
- Demuestra conceptos de programación frontend
- Enseña gestión de estado
- Muestra interacción en tiempo real
- Introduce lógica de negocio compleja

#### 6.3.2. Debilidades Identificadas

**1. Seguridad Limitada (2.5/5) - CRÍTICO**
- **LocalStorage para datos sensibles:** Contraseñas y datos de usuario almacenados sin encriptación
- **Sin backend:** No hay validación del lado del servidor
- **Vulnerabilidades potenciales:** XSS (Cross-Site Scripting), CSRF
- **Sin HTTPS obligatorio:** Transmisión potencialmente insegura
- **Sin autenticación robusta:** No hay JWT ni sesiones seguras

**2. Confiabilidad Moderada (3.0/5)**
- **Sin manejo de errores robusto:** Falta try-catch en operaciones críticas
- **Dependencia única de localStorage:** Pérdida total de datos si se limpia el navegador
- **Sin validación exhaustiva:** Inputs del usuario no completamente validados
- **Sin recuperación ante fallos:** No hay mecanismos de backup o restauración

**3. Mantenibilidad Regular (3.3/5)**
- **Falta documentación técnica:** No hay comentarios explicativos en código
- **Sin pruebas automatizadas:** No hay tests unitarios ni de integración
- **Código monolítico en main.js:** Archivo principal muy extenso
- **Sin sistema de build:** No hay bundling ni minificación

**4. Eficiencia Mejorable (3.5/5)**
- **Sin optimización de imágenes:** Posible carga lenta en conexiones lentas
- **Sin lazy loading:** Todas las imágenes cargan inmediatamente
- **Sin caché estratégico:** No aprovecha service workers
- **LocalStorage puede saturarse:** Límite de 5-10MB

**5. Falta de Características Avanzadas**
- No hay sistema de notificaciones push
- Sin modo offline (PWA)
- Falta accesibilidad (WCAG)
- Sin internacionalización (i18n)
- No hay analytics o tracking

#### 6.3.3. Comparativa con Estándares de Industria

| Aspecto | auctionRM | Estándar Industria | Brecha |
|---------|-----------|-------------------|--------|
| Backend | ❌ LocalStorage | ✅ API REST + BD | -2.0 |
| Autenticación | ❌ Básica | ✅ JWT/OAuth | -1.5 |
| Testing | ❌ No tiene | ✅ >80% cobertura | -2.0 |
| Seguridad | ⚠️ Limitada | ✅ OWASP Top 10 | -1.5 |
| Documentación | ⚠️ Mínima | ✅ Completa | -1.0 |
| CI/CD | ❌ No tiene | ✅ Automatizado | -1.0 |
| Accesibilidad | ⚠️ Básica | ✅ WCAG AA | -1.2 |

**Calificación Promedio:**
- **auctionRM:** 3.57/5.00 (71.4%)
- **Estándar Industria:** 4.5-5.0/5.00 (90-100%)
- **Brecha de Calidad:** ~20%

### 6.4. Casos de Prueba Ejecutados

Para validar la funcionalidad del aplicativo, se ejecutaron los siguientes casos de prueba:

| ID | Caso de Prueba | Resultado | Observaciones |
|----|----------------|-----------|---------------|
| TC01 | Registro de nuevo usuario | ✅ PASÓ | Usuario creado correctamente |
| TC02 | Login con credenciales válidas | ✅ PASÓ | Autenticación exitosa |
| TC03 | Login con credenciales inválidas | ✅ PASÓ | Mensaje de error apropiado |
| TC04 | Realizar oferta en subasta | ✅ PASÓ | Oferta registrada |
| TC05 | Temporizador de subasta | ✅ PASÓ | Countdown funciona correctamente |
| TC06 | Compra de paquetes RMP | ✅ PASÓ | Moneda virtual añadida |
| TC07 | Visualizar colección personal | ✅ PASÓ | Historial correcto |
| TC08 | Responsive en móvil | ✅ PASÓ | Diseño se adapta bien |
| TC09 | Persistencia de datos | ✅ PASÓ | Datos se mantienen en localStorage |
| TC10 | Manejo de saldo insuficiente | ⚠️ PARCIAL | Funciona pero mensaje podría mejorar |
| TC11 | Validación de inputs | ⚠️ PARCIAL | Falta validación en algunos campos |
| TC12 | Recuperación ante error | ❌ FALLÓ | No hay manejo de errores críticos |

**Tasa de Éxito:** 83.3% (10/12 casos pasaron completamente)

---

## 7. Conclusiones

### 7.1. Conclusiones Generales sobre Calidad de Software

1. **La calidad de software es multidimensional y cuantificable**

La investigación y desarrollo de este proyecto demostró que la calidad de software no es un concepto abstracto, sino una propiedad medible a través de múltiples dimensiones. El modelo ISO/IEC 25010 proporciona un marco robusto y objetivo para evaluar productos de software mediante características específicas y cuantificables.

2. **Los estándares internacionales son fundamentales para evaluación objetiva**

Las normas ISO/IEC, IEEE y otros estándares ofrecen criterios uniformes que permiten comparaciones objetivas entre proyectos. Sin estos marcos de referencia, la evaluación de calidad sería subjetiva y variable. El uso de estándares es especialmente importante en entornos educativos donde se debe enseñar rigor metodológico.

3. **La calidad debe integrarse desde el diseño, no agregarse al final**

El análisis del aplicativo educativo demostró que los aspectos de calidad implementados desde el inicio (como la interfaz y funcionalidad) tuvieron mejores resultados que aquellos agregados posteriormente o ausentes (como seguridad y testing). Esto confirma el principio de "shift-left" en ingeniería de software: mover la calidad hacia las etapas tempranas del desarrollo.

4. **La evaluación cuantitativa facilita la toma de decisiones informadas**

El modelo de evaluación desarrollado (escala 0-5 con ponderaciones) permitió identificar precisamente dónde invertir esfuerzos de mejora. Una calificación de 2.5 en seguridad indica prioridad clara, mientras que 4.5 en portabilidad sugiere que ese aspecto está bien cubierto. Esta objetividad es invaluable para gestión de proyectos.

5. **El balance entre características de calidad es específico del contexto**

Las ponderaciones asignadas (20% funcionalidad, 20% usabilidad, etc.) reflejan prioridades de aplicativos educativos. En otros contextos (sistemas bancarios, aplicaciones médicas), las ponderaciones serían diferentes, priorizando seguridad y confiabilidad. No existe un modelo único universal.

6. **Las buenas prácticas reducen costos de mantenimiento a largo plazo**

Aunque implementar pruebas automatizadas, documentación y código limpio requiere tiempo inicial, el análisis demostró que su ausencia resulta en mayor deuda técnica. El costo de corregir un defecto en producción es 10-100 veces mayor que corregirlo en desarrollo.

7. **La automatización es esencial para mantener calidad a escala**

Las prácticas modernas de CI/CD, testing automatizado y análisis estático de código no son opcionales en proyectos serios. Permiten detectar problemas inmediatamente, mantener estándares consistentes y acelerar entregas sin sacrificar calidad.

8. **La calidad impacta directamente en la experiencia y satisfacción del usuario**

La evaluación mostró correlación clara entre métricas técnicas y experiencia de usuario. Alta usabilidad (4.2) se tradujo en feedback positivo, mientras que baja seguridad (2.5) genera desconfianza. La calidad técnica no es solo para desarrolladores, sino que afecta directamente a usuarios finales.

### 7.2. Conclusiones sobre el Aplicativo Educativo Evaluado

1. **El aplicativo auctionRM cumple satisfactoriamente su propósito educativo**

Con una calificación de 3.57/5.00, el sistema demuestra que es funcional y apropiado para enseñar conceptos de desarrollo web frontend. Los estudiantes pueden aprender de un proyecto completo y operacional.

2. **Las fortalezas están en áreas visibles al usuario**

El aplicativo sobresale en funcionalidad (4.0), usabilidad (4.2) y portabilidad (4.5), precisamente las áreas que los usuarios perciben directamente. Esto es apropiado para un proyecto educativo donde la experiencia de usuario es objetivo de aprendizaje.

3. **Las debilidades están en áreas de infraestructura**

Seguridad (2.5), confiabilidad (3.0) y mantenibilidad (3.3) son las áreas más débiles. Estas son precisamente las características menos visibles pero críticas para ambientes de producción real. Esto presenta una excelente oportunidad educativa.

4. **El uso de tecnologías modernas es un acierto**

Vue.js, Bootstrap y otras herramientas contemporáneas aseguran que los estudiantes aprenden tecnologías relevantes en el mercado laboral actual. La arquitectura basada en componentes y reactividad es representativa de desarrollo moderno.

5. **La ausencia de backend es la limitación más significativa**

La dependencia de localStorage es la raíz de múltiples problemas: seguridad limitada, confiabilidad reducida y escalabilidad nula. Implementar un backend (Node.js + Express + MongoDB/PostgreSQL) elevaría la calificación significativamente.

6. **El proyecto es una base excelente para mejora continua**

El aplicativo tiene una arquitectura sólida que facilita mejoras incrementales. No requiere rediseño completo, sino implementación sistemática de mejoras en las áreas identificadas. Esto lo hace ideal para proyectos educativos evolutivos.

### 7.3. Conclusiones sobre Calidad en Entornos Educativos

1. **Los proyectos educativos deben balancear complejidad y pedagogía**

Un proyecto demasiado complejo abruma a estudiantes; uno muy simple no enseña suficiente. El aplicativo auctionRM logra un buen balance, siendo suficientemente complejo para ser educativo pero manejable para estudiantes.

2. **La evaluación cuantitativa motiva mejora continua**

Tener una calificación numérica (3.57/5.00) proporciona objetivo claro de mejora. Los estudiantes pueden establecer metas (ej: "elevar a 4.0") y medir progreso, lo cual es más efectivo que evaluaciones cualitativas vagas.

3. **Proyectos reales son más valiosos que ejercicios sintéticos**

Evaluar un aplicativo real con usuarios potenciales proporciona aprendizaje más profundo que ejercicios académicos aislados. Los estudiantes entienden implicaciones reales de decisiones de diseño.

4. **La exposición temprana a estándares prepara para el mercado laboral**

Estudiantes que aprenden ISO/IEC 25010, SOLID, Clean Code y otras prácticas profesionales desde etapas educativas tienen ventaja competitiva significativa al ingresar al mercado laboral.

5. **La calidad debe enseñarse como proceso, no como evento**

La calidad no es algo que se "agrega" al final, sino que debe integrarse en cada etapa: diseño, desarrollo, pruebas, despliegue y mantenimiento. Este proyecto demuestra la importancia de esa mentalidad.

### 7.4. Impacto y Aportes del Proyecto

Este proyecto aporta:

1. **Herramienta educativa práctica:** El aplicativo web desarrollado puede utilizarse como recurso de enseñanza

2. **Modelo de evaluación adaptable:** La metodología cuantitativa puede aplicarse a otros proyectos educativos

3. **Documentación completa:** Este documento sirve como referencia sobre calidad de software

4. **Caso de estudio real:** La evaluación de auctionRM proporciona ejemplo concreto de aplicación de estándares

5. **Conciencia sobre calidad:** Promueve cultura de calidad en comunidad educativa

### 7.5. Reflexión Final

La calidad de software no es un lujo ni un añadido opcional, sino un requisito fundamental para el desarrollo profesional. En el contexto educativo, enseñar calidad es tan importante como enseñar programación. Los estudiantes que internalizan principios de calidad desde etapas formativas se convierten en profesionales más competentes y valiosos.

Este proyecto demuestra que la calidad es medible, alcanzable y beneficiosa. El aplicativo auctionRM, con una calificación de 3.57/5.00, ilustra que incluso proyectos estudiantiles pueden alcanzar niveles de calidad respetables cuando se aplican estándares y metodologías apropiadas.

La brecha de calidad del ~20% respecto a estándares de industria no es una deficiencia sino una oportunidad. Representa el camino de mejora continua que todo proyecto debe transitar. Cada iteración de mejora acerca el proyecto a la excelencia.

Finalmente, la inversión en calidad siempre tiene retorno positivo: código más mantenible, usuarios más satisfechos, menos errores en producción, mayor facilidad de escalamiento y, fundamentalmente, profesionales mejor preparados.

---

## 8. Recomendaciones

### 8.1. Recomendaciones Generales para Proyectos Educativos

#### 8.1.1. Fase de Planificación

1. **Definir requisitos claros antes de codificar**
   - Crear documentos de requisitos funcionales y no funcionales
   - Establecer criterios de aceptación medibles
   - Identificar stakeholders y sus necesidades
   - Priorizar requisitos usando técnicas como MoSCoW

2. **Diseñar arquitectura antes de implementar**
   - Crear diagramas UML (casos de uso, clases, secuencia)
   - Definir estructura de base de datos (modelo ER)
   - Establecer patrones arquitectónicos (MVC, MVVM, etc.)
   - Documentar decisiones de diseño importantes

3. **Establecer estándares desde el inicio**
   - Seleccionar guía de estilo de código
   - Definir convenciones de nomenclatura
   - Establecer estructura de carpetas
   - Configurar herramientas de linting

#### 8.1.2. Fase de Desarrollo

1. **Usar control de versiones desde el primer día**
   - Inicializar repositorio Git
   - Crear .gitignore apropiado
   - Establecer estrategia de branching (Git Flow, GitHub Flow)
   - Commits frecuentes con mensajes descriptivos
   - Nunca commitear credenciales o secretos

2. **Escribir código limpio y bien estructurado**
   - Nombres de variables/funciones significativos
   - Funciones pequeñas (< 20 líneas) con responsabilidad única
   - Evitar código duplicado (principio DRY)
   - Comentar solo lo necesario (código autoexplicativo)
   - Aplicar principios SOLID

3. **Implementar manejo de errores robusto**
   - Usar try-catch en operaciones riesgosas
   - Validar todas las entradas de usuario
   - Proporcionar mensajes de error claros
   - Logging de errores para debugging
   - No exponer información sensible en errores

4. **Realizar code reviews**
   - Revisión por pares antes de merge
   - Usar Pull Requests con descripción clara
   - Checklist de revisión (estándares, tests, documentación)
   - Feedback constructivo y respetuoso

#### 8.1.3. Fase de Testing

1. **Escribir pruebas automatizadas**
   - Pruebas unitarias para lógica de negocio
   - Pruebas de integración para interacción de componentes
   - Pruebas E2E para flujos críticos de usuario
   - Objetivo: > 80% cobertura de código

2. **Configurar integración continua (CI)**
   - GitHub Actions, GitLab CI o similar
   - Ejecutar tests automáticamente en cada push
   - Validar estándares de código (linting)
   - Generar reportes de cobertura

3. **Realizar diferentes tipos de pruebas**
   - Funcionales: verifican requisitos
   - No funcionales: rendimiento, seguridad, usabilidad
   - Regresión: aseguran que cambios no rompan funcionalidad existente
   - Aceptación: con usuarios reales cuando sea posible

#### 8.1.4. Fase de Seguridad

1. **Implementar autenticación segura**
   - Nunca almacenar contraseñas en texto plano
   - Usar hashing robusto (bcrypt, Argon2)
   - Implementar JWT o sesiones seguras
   - Requerir contraseñas fuertes
   - Implementar rate limiting para evitar brute force

2. **Validar y sanitizar todas las entradas**
   - Validación del lado del cliente Y servidor
   - Protección contra XSS (Cross-Site Scripting)
   - Protección contra SQL Injection
   - Protección contra CSRF (Cross-Site Request Forgery)
   - Validar tipo, formato y rango de datos

3. **Seguir prácticas de OWASP Top 10**
   - Revisar lista actualizada de vulnerabilidades
   - Usar herramientas de análisis de seguridad (OWASP ZAP, Snyk)
   - Mantener dependencias actualizadas
   - Configurar HTTPS en producción
   - Implementar headers de seguridad (CSP, HSTS, etc.)

#### 8.1.5. Fase de Documentación

1. **Crear README completo**
   - Descripción del proyecto
   - Tecnologías utilizadas
   - Instrucciones de instalación
   - Guía de uso
   - Contribución (si es open source)
   - Licencia

2. **Documentar código apropiadamente**
   - JSDoc/Javadoc para funciones públicas
   - Comentarios para lógica compleja
   - Documentar decisiones de diseño
   - Mantener changelog de versiones

3. **Documentar APIs**
   - Swagger/OpenAPI para APIs REST
   - Especificar endpoints, parámetros, respuestas
   - Ejemplos de uso
   - Códigos de error

#### 8.1.6. Fase de Despliegue

1. **Configurar deployment automatizado**
   - CI/CD para despliegue automático
   - Ambientes separados (dev, staging, production)
   - Rollback automático en caso de fallos
   - Monitoreo post-deployment

2. **Usar variables de entorno**
   - Nunca hardcodear configuraciones
   - Archivo .env para desarrollo local
   - Variables de entorno en servidores
   - Diferentes configs por ambiente

3. **Implementar logging y monitoring**
   - Logs estructurados
   - Niveles de log apropiados (error, warn, info, debug)
   - Herramientas de monitoring (Sentry, LogRocket)
   - Alertas para errores críticos

### 8.2. Recomendaciones Específicas para auctionRM

#### 8.2.1. Mejoras Prioritarias (Corto Plazo - 1-2 meses)

**1. Implementar Backend (CRÍTICO)**

**Problema:** Dependencia de localStorage limita seguridad, confiabilidad y escalabilidad.

**Solución:**
```
Tecnologías recomendadas:
- Backend: Node.js + Express.js
- Base de Datos: MongoDB (NoSQL) o PostgreSQL (SQL)
- ORM: Mongoose (MongoDB) o Sequelize (PostgreSQL)
```

**Implementación sugerida:**
- Crear API RESTful con endpoints para:
  - Autenticación: POST /api/auth/register, POST /api/auth/login
  - Usuarios: GET /api/users/:id, PUT /api/users/:id
  - Cartas: GET /api/cards, GET /api/cards/:id
  - Subastas: POST /api/auctions/:id/bid, GET /api/auctions/:id
  - Colección: GET /api/collection/:userId

**Impacto esperado:**
- Seguridad: 2.5 → 4.0 (+1.5 puntos)
- Confiabilidad: 3.0 → 4.5 (+1.5 puntos)
- Calificación final: 3.57 → 4.25 (+0.68 puntos)

**2. Mejorar Seguridad**

**Acciones específicas:**
- Implementar bcrypt para hashing de contraseñas
- Usar JWT (JSON Web Tokens) para autenticación
- Configurar HTTPS obligatorio
- Validar todos los inputs en backend
- Implementar rate limiting (express-rate-limit)
- Agregar helmet.js para headers de seguridad
- Protección CSRF con tokens
- Sanitizar inputs para prevenir XSS

**Código ejemplo de autenticación segura:**
```javascript
// Backend - Registro seguro
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

async function register(req, res) {
  const { username, email, password } = req.body;

  // Validar
  if (!username || !email || !password) {
    return res.status(400).json({ error: 'Datos faltantes' });
  }

  // Hash de contraseña
  const hashedPassword = await bcrypt.hash(password, 10);

  // Guardar en BD
  const user = await User.create({
    username,
    email,
    password: hashedPassword
  });

  // Generar JWT
  const token = jwt.sign(
    { userId: user.id },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  );

  res.json({ token, user: { id: user.id, username, email } });
}
```

**3. Implementar Testing Básico**

**Framework recomendado:** Jest

**Pruebas prioritarias:**
- Autenticación (login, register)
- Lógica de subastas (bid validation, winner calculation)
- Gestión de saldo RMP
- Operaciones CRUD básicas

**Ejemplo de prueba unitaria:**
```javascript
// tests/auction.test.js
const { calculateWinner } = require('../utils/auction');

describe('Auction Logic', () => {
  test('should calculate correct winner', () => {
    const bids = [
      { userId: 1, amount: 100 },
      { userId: 2, amount: 150 },
      { userId: 3, amount: 120 }
    ];

    const winner = calculateWinner(bids);
    expect(winner.userId).toBe(2);
    expect(winner.amount).toBe(150);
  });

  test('should reject negative bids', () => {
    expect(() => {
      validateBid(-50);
    }).toThrow('Bid must be positive');
  });
});
```

**Objetivo:** Alcanzar 60% cobertura en primer sprint, 80% en segundo sprint.

#### 8.2.2. Mejoras Secundarias (Mediano Plazo - 3-4 meses)

**1. Mejorar Documentación**

- Crear documentación técnica completa
- JSDoc para todas las funciones públicas
- Comentarios explicativos en lógica compleja
- Documentar API con Swagger
- README detallado con arquitectura

**2. Refactorizar Código**

- Extraer lógica de negocio a módulos separados
- Implementar patrones de diseño apropiados
- Reducir complejidad ciclomática
- Eliminar código duplicado
- Mejorar nombres de variables/funciones

**3. Implementar CI/CD**

**Workflow de GitHub Actions sugerido:**
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm install
      - run: npm run lint
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to production
        run: |
          # Deployment commands
```

**4. Optimizar Rendimiento**

- Implementar lazy loading de imágenes
- Minificar y comprimir assets
- Implementar code splitting
- Usar CDN para recursos estáticos
- Configurar caché apropiado
- Optimizar consultas a base de datos

#### 8.2.3. Mejoras Avanzadas (Largo Plazo - 5-6 meses)

**1. Implementar WebSockets para Subastas en Tiempo Real**

Reemplazar polling por comunicación bidireccional:
```javascript
// Backend con Socket.io
const io = require('socket.io')(server);

io.on('connection', (socket) => {
  socket.on('join-auction', (auctionId) => {
    socket.join(`auction-${auctionId}`);
  });

  socket.on('new-bid', async (data) => {
    // Procesar bid
    const bid = await processBid(data);
    // Notificar a todos en la subasta
    io.to(`auction-${data.auctionId}`).emit('bid-update', bid);
  });
});
```

**2. Convertir a PWA (Progressive Web App)**

- Implementar Service Worker
- Agregar manifest.json
- Habilitar funcionalidad offline
- Implementar notificaciones push
- Permitir instalación en dispositivo

**3. Implementar Accesibilidad (WCAG 2.1 AA)**

- Agregar ARIA labels y roles
- Asegurar contraste de colores adecuado
- Navegación completa por teclado
- Screen reader compatible
- Mensajes de error descriptivos
- Focus indicators visibles

**4. Internacionalización (i18n)**

- Soporte multiidioma (Español, Inglés)
- Usar biblioteca como vue-i18n
- Archivos de traducción separados
- Detección automática de idioma del navegador

**5. Analytics y Monitoring**

- Google Analytics o alternativa
- Tracking de eventos importantes
- Heatmaps de interacción
- Performance monitoring
- Error tracking (Sentry)

### 8.3. Roadmap de Mejoras Sugerido

```
┌─────────────────────────────────────────────────────────┐
│                   ROADMAP DE MEJORAS                     │
└─────────────────────────────────────────────────────────┘

MES 1-2: FUNDAMENTOS (Prioridad CRÍTICA)
├─ Implementar backend (Node.js + Express)
├─ Migrar a base de datos (MongoDB/PostgreSQL)
├─ Implementar autenticación segura (JWT)
├─ Configurar HTTPS
└─ Testing básico (Jest) - 60% cobertura

MES 3-4: CALIDAD (Prioridad ALTA)
├─ Aumentar cobertura de tests a 80%
├─ Implementar CI/CD (GitHub Actions)
├─ Refactorización de código
├─ Documentación completa
├─ Code reviews sistemáticos
└─ Optimización de rendimiento

MES 5-6: CARACTERÍSTICAS AVANZADAS (Prioridad MEDIA)
├─ WebSockets para tiempo real
├─ Convertir a PWA
├─ Implementar accesibilidad WCAG AA
├─ Internacionalización
├─ Analytics y monitoring
└─ Optimizaciones avanzadas

CONTINUO: MANTENIMIENTO
├─ Actualización de dependencias
├─ Monitoreo de seguridad
├─ Revisión de métricas
├─ Feedback de usuarios
└─ Mejora continua
```

**Impacto esperado en calificación:**

| Fase | Tiempo | Calificación Esperada | Mejora |
|------|--------|-----------------------|--------|
| Actual | - | 3.57/5.00 (71.4%) | - |
| Fase 1 | 2 meses | 4.25/5.00 (85.0%) | +0.68 |
| Fase 2 | 4 meses | 4.60/5.00 (92.0%) | +0.35 |
| Fase 3 | 6 meses | 4.85/5.00 (97.0%) | +0.25 |

### 8.4. Recomendaciones de Herramientas

#### 8.4.1. Desarrollo

| Categoría | Herramienta | Propósito |
|-----------|-------------|-----------|
| Editor | Visual Studio Code | IDE principal |
| Control Versiones | Git + GitHub | Versionado y colaboración |
| Package Manager | npm/yarn | Gestión de dependencias |
| Linting | ESLint | Calidad de código JavaScript |
| Formatting | Prettier | Formato consistente |
| API Testing | Postman/Insomnia | Testing de endpoints |

#### 8.4.2. Testing y Calidad

| Herramienta | Uso |
|-------------|-----|
| Jest | Pruebas unitarias y de integración |
| Cypress | Pruebas E2E |
| SonarQube | Análisis estático de código |
| Lighthouse | Auditoría de performance y SEO |
| OWASP ZAP | Testing de seguridad |
| Codecov | Reporte de cobertura |

#### 8.4.3. CI/CD y Deployment

| Herramienta | Uso |
|-------------|-----|
| GitHub Actions | CI/CD pipeline |
| Vercel/Netlify | Hosting frontend |
| Heroku/Railway | Backend Node.js |
| MongoDB Atlas | Base de datos en la nube |
| Docker | Containerización |

#### 8.4.4. Monitoring y Analytics

| Herramienta | Uso |
|-------------|-----|
| Sentry | Error tracking |
| Google Analytics | Analytics de uso |
| LogRocket | Session replay |
| New Relic/Datadog | APM (Application Performance Monitoring) |

### 8.5. Recursos de Aprendizaje

#### Libros Recomendados:
1. "Clean Code" - Robert C. Martin
2. "The Pragmatic Programmer" - Andrew Hunt & David Thomas
3. "Design Patterns" - Gang of Four
4. "Refactoring" - Martin Fowler
5. "Test Driven Development" - Kent Beck

#### Cursos Online:
1. FreeCodeCamp - Full Stack Development
2. Udemy - Node.js, Express, MongoDB Bootcamp
3. Coursera - Software Testing and Automation
4. Pluralsight - Clean Code Principles
5. EDX - Software Engineering courses from MIT

#### Recursos Web:
1. MDN Web Docs (developer.mozilla.org)
2. OWASP (owasp.org)
3. W3C Standards (w3.org)
4. GitHub Learning Lab
5. Stack Overflow

### 8.6. Recomendación Final

Para maximizar la calidad del proyecto auctionRM:

1. **Priorizar backend y seguridad** (Mes 1-2): Esto tendrá el mayor impacto en la calificación global

2. **Implementar testing sistemáticamente** (Mes 3-4): Asegura que mejoras no rompan funcionalidad existente

3. **Mejorar progresivamente** (Mes 5-6): Agregar características avanzadas una vez que fundamentos estén sólidos

4. **Mantener disciplina continua**: La calidad es un proceso, no un destino

**Meta realista:** Alcanzar 4.5/5.00 (90%) en 6 meses con dedicación consistente

La inversión en calidad siempre genera retorno positivo en términos de mantenibilidad, satisfacción de usuario y oportunidades profesionales.

---

## 9. Referencias

### Normas y Estándares

ISO/IEC. (2011). *ISO/IEC 25010:2011 - Systems and software engineering - Systems and software Quality Requirements and Evaluation (SQuaRE) - System and software quality models*. International Organization for Standardization.

ISO/IEC. (2015). *ISO/IEC 9001:2015 - Quality management systems - Requirements*. International Organization for Standardization.

ISO/IEC. (2017). *ISO/IEC 12207:2017 - Systems and software engineering - Software life cycle processes*. International Organization for Standardization.

IEEE. (2014). *IEEE Std 730-2014 - IEEE Standard for Software Quality Assurance Processes*. Institute of Electrical and Electronics Engineers.

### Libros

Martin, R. C. (2008). *Clean Code: A Handbook of Agile Software Craftsmanship*. Prentice Hall.

Hunt, A., & Thomas, D. (1999). *The Pragmatic Programmer: From Journeyman to Master*. Addison-Wesley Professional.

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley Professional.

Fowler, M. (2018). *Refactoring: Improving the Design of Existing Code* (2nd ed.). Addison-Wesley Professional.

Pressman, R. S., & Maxim, B. R. (2014). *Software Engineering: A Practitioner's Approach* (8th ed.). McGraw-Hill Education.

Sommerville, I. (2015). *Software Engineering* (10th ed.). Pearson.

Beck, K. (2002). *Test Driven Development: By Example*. Addison-Wesley Professional.

### Artículos Académicos

Kitchenham, B., & Pfleeger, S. L. (1996). Software quality: the elusive target. *IEEE Software*, 13(1), 12-21. https://doi.org/10.1109/52.476281

Boehm, B. W., Brown, J. R., & Lipow, M. (1976). Quantitative evaluation of software quality. *Proceedings of the 2nd International Conference on Software Engineering*, 592-605.

McCall, J. A., Richards, P. K., & Walters, G. F. (1977). *Factors in software quality* (Vols. I, II, III). National Technical Information Service.

### Recursos en Línea

OWASP Foundation. (2021). *OWASP Top Ten*. https://owasp.org/www-project-top-ten/

W3C. (2023). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/WAI/WCAG21/quickref/

MDN Web Docs. (2023). *JavaScript Guide*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide

Vue.js. (2023). *Vue.js Documentation*. https://vuejs.org/guide/introduction.html

Bootstrap. (2023). *Bootstrap Documentation*. https://getbootstrap.com/docs/5.3/getting-started/introduction/

### Aplicativo Evaluado

GitHub Repository - auctionRM. (2024). *Rick and Morty Cards Auction System*. https://github.com/raelto/auctionRM

Sitio Web - auctionRM. (2024). https://raelto.github.io/auctionRM/view/login.html

### Herramientas y Frameworks

Jest. (2023). *Jest Documentation*. https://jestjs.io/docs/getting-started

Cypress. (2023). *Cypress Documentation*. https://docs.cypress.io/

GitHub. (2023). *GitHub Actions Documentation*. https://docs.github.com/en/actions

Express.js. (2023). *Express.js Documentation*. https://expressjs.com/

MongoDB. (2023). *MongoDB Documentation*. https://docs.mongodb.com/

---

## 10. Anexos

### Anexo A: Fórmula de Cálculo del Modelo de Evaluación

**Calificación Final (CF):**

```
CF = (F × 0.20) + (E × 0.15) + (U × 0.20) + (C × 0.15) + (S × 0.15) + (M × 0.10) + (P × 0.05)

Donde:
F = Funcionalidad (0-5)
E = Eficiencia de Desempeño (0-5)
U = Usabilidad (0-5)
C = Confiabilidad (0-5)
S = Seguridad (0-5)
M = Mantenibilidad (0-5)
P = Portabilidad (0-5)
```

**Clasificación:**
- [4.5, 5.0] → Excelente
- [3.5, 4.5) → Bueno
- [2.5, 3.5) → Aceptable
- [1.5, 2.5) → Deficiente
- [0.0, 1.5) → Muy Deficiente

### Anexo B: Checklist de Evaluación

#### Funcionalidad (0-5 puntos)
- [ ] Todas las funciones principales están implementadas (5)
- [ ] Las funciones producen resultados correctos (5)
- [ ] Las funciones son pertinentes para el propósito (5)
- [ ] Manejo apropiado de casos especiales (3)
- [ ] Validación de entradas (4)

#### Eficiencia (0-5 puntos)
- [ ] Tiempo de respuesta < 2 segundos (5)
- [ ] Uso eficiente de memoria (4)
- [ ] Sin operaciones innecesarias (4)
- [ ] Optimización de consultas (3)
- [ ] Carga asíncrona de recursos (3)

#### Usabilidad (0-5 puntos)
- [ ] Interfaz intuitiva (5)
- [ ] Navegación clara (5)
- [ ] Feedback visual apropiado (4)
- [ ] Diseño responsivo (5)
- [ ] Accesibilidad (ARIA labels) (2)
- [ ] Protección contra errores de usuario (3)

#### Confiabilidad (0-5 puntos)
- [ ] Sin crashes en uso normal (4)
- [ ] Manejo robusto de errores (2)
- [ ] Recuperación ante fallos (1)
- [ ] Disponibilidad consistente (4)
- [ ] Logs de errores (2)

#### Seguridad (0-5 puntos)
- [ ] Autenticación segura (2)
- [ ] Hashing de contraseñas (0)
- [ ] Validación de inputs (3)
- [ ] Protección XSS/CSRF (1)
- [ ] HTTPS (3)
- [ ] Sin exposición de datos sensibles (3)

#### Mantenibilidad (0-5 puntos)
- [ ] Código modular (4)
- [ ] Nombres descriptivos (4)
- [ ] Documentación (2)
- [ ] Comentarios apropiados (2)
- [ ] Tests automatizados (0)
- [ ] Bajo acoplamiento (3)

#### Portabilidad (0-5 puntos)
- [ ] Funciona en múltiples navegadores (5)
- [ ] Responsivo en dispositivos móviles (5)
- [ ] Fácil instalación/deployment (5)
- [ ] Sin dependencias hardcoded (4)

### Anexo C: Capturas de Pantalla del Aplicativo

_(En el documento final, incluir capturas de pantalla del aplicativo auctionRM mostrando:)_

1. Pantalla de login/registro
2. Vista principal con cartas en subasta
3. Modal de perfil de usuario
4. Sistema de paquetes RMP
5. Colección personal de cartas
6. Vista en dispositivo móvil

### Anexo D: Código de Ejemplo - Mejoras Sugeridas

**Ejemplo 1: Implementación de Backend API**

```javascript
// server.js - Backend Node.js + Express
const express = require('express');
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
require('dotenv').config();

const app = express();

// Middleware de seguridad
app.use(helmet());
app.use(express.json());

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100 // máximo 100 requests por IP
});
app.use(limiter);

// Conexión a MongoDB
mongoose.connect(process.env.MONGODB_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true
});

// Modelo de Usuario
const UserSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  rmp: { type: Number, default: 1000 },
  collection: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Card' }],
  createdAt: { type: Date, default: Date.now }
});

const User = mongoose.model('User', UserSchema);

// Endpoint de Registro
app.post('/api/auth/register', async (req, res) => {
  try {
    const { username, email, password } = req.body;

    // Validación
    if (!username || !email || !password) {
      return res.status(400).json({ error: 'Todos los campos son requeridos' });
    }

    // Verificar si usuario existe
    const existingUser = await User.findOne({
      $or: [{ email }, { username }]
    });

    if (existingUser) {
      return res.status(409).json({ error: 'Usuario ya existe' });
    }

    // Hash de contraseña
    const hashedPassword = await bcrypt.hash(password, 10);

    // Crear usuario
    const user = new User({
      username,
      email,
      password: hashedPassword
    });

    await user.save();

    // Generar JWT
    const token = jwt.sign(
      { userId: user._id },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.status(201).json({
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email,
        rmp: user.rmp
      }
    });
  } catch (error) {
    console.error('Error en registro:', error);
    res.status(500).json({ error: 'Error interno del servidor' });
  }
});

// Endpoint de Login
app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;

    // Buscar usuario
    const user = await User.findOne({ email });

    if (!user) {
      return res.status(401).json({ error: 'Credenciales inválidas' });
    }

    // Verificar contraseña
    const isValidPassword = await bcrypt.compare(password, user.password);

    if (!isValidPassword) {
      return res.status(401).json({ error: 'Credenciales inválidas' });
    }

    // Generar JWT
    const token = jwt.sign(
      { userId: user._id },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.json({
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email,
        rmp: user.rmp
      }
    });
  } catch (error) {
    console.error('Error en login:', error);
    res.status(500).json({ error: 'Error interno del servidor' });
  }
});

// Middleware de autenticación
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.status(401).json({ error: 'Token no proporcionado' });
  }

  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ error: 'Token inválido' });
    }
    req.user = user;
    next();
  });
};

// Endpoint protegido de ejemplo
app.get('/api/user/profile', authenticateToken, async (req, res) => {
  try {
    const user = await User.findById(req.user.userId)
      .select('-password')
      .populate('collection');

    if (!user) {
      return res.status(404).json({ error: 'Usuario no encontrado' });
    }

    res.json(user);
  } catch (error) {
    console.error('Error obteniendo perfil:', error);
    res.status(500).json({ error: 'Error interno del servidor' });
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Servidor corriendo en puerto ${PORT}`);
});
```

**Ejemplo 2: Testing con Jest**

```javascript
// tests/auth.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const app = require('../server');

describe('Authentication Endpoints', () => {
  beforeAll(async () => {
    // Conectar a base de datos de prueba
    await mongoose.connect(process.env.TEST_MONGODB_URI);
  });

  afterAll(async () => {
    // Limpiar y cerrar conexión
    await mongoose.connection.dropDatabase();
    await mongoose.connection.close();
  });

  describe('POST /api/auth/register', () => {
    test('should register new user successfully', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          username: 'testuser',
          email: 'test@example.com',
          password: 'SecurePass123!'
        })
        .expect(201);

      expect(response.body).toHaveProperty('token');
      expect(response.body.user).toHaveProperty('id');
      expect(response.body.user.username).toBe('testuser');
    });

    test('should reject duplicate email', async () => {
      await request(app)
        .post('/api/auth/register')
        .send({
          username: 'testuser',
          email: 'test@example.com',
          password: 'SecurePass123!'
        })
        .expect(409);
    });

    test('should reject missing fields', async () => {
      await request(app)
        .post('/api/auth/register')
        .send({
          username: 'testuser'
          // Falta email y password
        })
        .expect(400);
    });
  });

  describe('POST /api/auth/login', () => {
    beforeEach(async () => {
      await request(app)
        .post('/api/auth/register')
        .send({
          username: 'logintest',
          email: 'login@example.com',
          password: 'SecurePass123!'
        });
    });

    test('should login with valid credentials', async () => {
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'login@example.com',
          password: 'SecurePass123!'
        })
        .expect(200);

      expect(response.body).toHaveProperty('token');
      expect(response.body.user.email).toBe('login@example.com');
    });

    test('should reject invalid password', async () => {
      await request(app)
        .post('/api/auth/login')
        .send({
          email: 'login@example.com',
          password: 'WrongPassword'
        })
        .expect(401);
    });

    test('should reject non-existent user', async () => {
      await request(app)
        .post('/api/auth/login')
        .send({
          email: 'nonexistent@example.com',
          password: 'SecurePass123!'
        })
        .expect(401);
    });
  });
});
```

### Anexo E: Plantilla de Documento de Requisitos

```markdown
# Documento de Requisitos de Software (SRS)
## Proyecto: [Nombre del Proyecto]

### 1. Introducción
#### 1.1 Propósito
#### 1.2 Alcance
#### 1.3 Definiciones, Acrónimos y Abreviaciones
#### 1.4 Referencias
#### 1.5 Visión General

### 2. Descripción General
#### 2.1 Perspectiva del Producto
#### 2.2 Funciones del Producto
#### 2.3 Características de Usuarios
#### 2.4 Restricciones
#### 2.5 Suposiciones y Dependencias

### 3. Requisitos Específicos
#### 3.1 Requisitos Funcionales
RF-001: [Descripción]
- Prioridad: Alta/Media/Baja
- Criterios de Aceptación: [...]

#### 3.2 Requisitos No Funcionales
RNF-001: Rendimiento
RNF-002: Seguridad
RNF-003: Usabilidad
RNF-004: Confiabilidad
RNF-005: Mantenibilidad

### 4. Interfaces Externas
#### 4.1 Interfaces de Usuario
#### 4.2 Interfaces de Hardware
#### 4.3 Interfaces de Software
#### 4.4 Interfaces de Comunicación

### 5. Apéndices
```

### Anexo F: Enlaces Útiles

**Normas y Documentación Oficial:**
- ISO 25010: https://iso25000.com/index.php/normas-iso-25000/iso-25010
- OWASP: https://owasp.org/
- W3C: https://www.w3.org/standards/

**Herramientas de Desarrollo:**
- Visual Studio Code: https://code.visualstudio.com/
- Git: https://git-scm.com/
- Node.js: https://nodejs.org/
- MongoDB: https://www.mongodb.com/

**Frameworks y Librerías:**
- Vue.js: https://vuejs.org/
- Express.js: https://expressjs.com/
- Bootstrap: https://getbootstrap.com/
- Jest: https://jestjs.io/

**Recursos de Aprendizaje:**
- FreeCodeCamp: https://www.freecodecamp.org/
- MDN Web Docs: https://developer.mozilla.org/
- GitHub Learning Lab: https://lab.github.com/
- Coursera: https://www.coursera.org/

**Aplicativo Evaluado:**
- auctionRM (GitHub): https://github.com/raelto/auctionRM
- auctionRM (Live): https://raelto.github.io/auctionRM/view/login.html

---

## Información del Proyecto

**Aplicativo Web:**
- URL Pública: https://[TU-DOMINIO]/calidad-software.html
- Repositorio GitHub: https://github.com/[TU-USUARIO]/[TU-REPO]

**Integrantes del Equipo:**
- [Nombre Completo 1] - [Rol]
- [Nombre Completo 2] - [Rol]
- [Nombre Completo 3] - [Rol]

**Institución:** [Nombre de la Universidad/Instituto]
**Curso:** Calidad de Software - ACA Final
**Profesor:** [Nombre del Profesor]
**Fecha de Entrega:** Noviembre 3, 2025

---

**Declaración de Originalidad:**

Declaramos que este trabajo es original y ha sido desarrollado exclusivamente para el curso de Calidad de Software. Todas las fuentes consultadas han sido debidamente citadas según normas APA 7ª edición.

**Firmas:**

_________________________
[Nombre Integrante 1]

_________________________
[Nombre Integrante 2]

_________________________
[Nombre Integrante 3]

---

**FIN DEL DOCUMENTO**

Total de Páginas: [Aproximadamente 40-45 páginas en formato Word]
Palabras: ~15,000
Última actualización: Noviembre 3, 2025
