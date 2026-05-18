# ADR-002: Estrategia de Arquitectura — Módulo Único vs Multi-Módulo

## Estado

Aceptado — 17 de mayo de 2026

## Contexto

El proyecto es desarrollado por 3 integrantes en 16 semanas.
La aplicación tiene 5 funcionalidades principales.
El equipo tiene experiencia intermedia con arquitectura multi-módulo en proyectos académicos previos.

La estructura de módulos impacta directamente en:
- Velocidad de compilación (build times)
- Separación de responsabilidades
- Facilidad de testing
- Curva de aprendizaje para nuevos integrantes
- Complejidad de configuración Gradle

## Alternativas consideradas

1. Módulo único con separación de capas por paquetes (MVVM + Clean Architecture)
   + Configuración simple, sin overhead de módulos Gradle
   + Menor curva de aprendizaje para equipos pequeños
   + Sin problemas de dependencias circulares entre módulos
   - Tiempos de build crecen linealmente con el proyecto
   - Límites entre capas difusos, propenso a acoplamiento accidental
   - Reutilización de código limitada fuera del módulo app
   - Testing de capas internas requiere compilar todo el proyecto

2. Multi-módulo (app + feature:* + core:*)
   + Build incremental paralelo: solo se recompilan módulos modificados
   + Separación estricta de responsabilidades mediante dependencias explícitas
   + Testing aislado por módulo con tiempos de ejecución reducidos
   + Reutilización de módulos core en múltiples features
   + Escalabilidad: nuevos features se agregan como módulos sin afectar existentes
   - Mayor complejidad de configuración inicial (múltiples build.gradle.kts)
   - Requiere disciplina para evitar dependencias circulares
   - Overhead de navegación entre módulos en el IDE

## Decisión

Se elige la arquitectura multi-módulo con la siguiente estructura:

```
:app               → módulo aplicación (entry point, DI, navegación)
:core:domain       → entidades, casos de uso, interfaces de repositorio
:core:data         → implementaciones de repositorio, fuentes de datos
:core:ui           → componentes UI compartidos, tema, design system
:feature:*         → pantallas y ViewModels por funcionalidad
```

Justificación: Dado que el proyecto tiene 5 funcionalidades bien delimitadas y un plazo de
16 semanas, la separación en módulos permite que los integrantes trabajen en features
distintas sin conflictos de merge frecuentes. Los módulos core centralizan el código
compartido evitando duplicación. El build incremental reduce los tiempos de espera durante
el desarrollo diario, lo que es crítico en un proyecto de este tamaño.

## Consecuencias

- La configuración inicial de Gradle requiere más archivos build.gradle.kts y un version
  catalog centralizado, lo que agrega overhead de setup. Este costo se paga una vez al
  inicio y se diluye en el resto del proyecto.
- Se debe mantener disciplina estricta en las dependencias entre módulos: :core:domain no
  debe depender de frameworks Android, :feature:* solo debe depender de :core:domain
  (interfaces) y :core:ui (componentes compartidos).
- Los tests unitarios de :core:domain pueden ejecutarse como tests JVM puros (sin Robolectric
  ni emulador), acelerando significativamente el ciclo de TDD.
- La navegación entre features debe implementarse mediante un módulo :app que orqueste las
  rutas, evitando dependencias directas feature-a-feature.
