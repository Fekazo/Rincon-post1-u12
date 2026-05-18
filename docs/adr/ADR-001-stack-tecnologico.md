# ADR-001: Stack Tecnológico del Proyecto

## Estado

Aceptado — 17 de mayo de 2026

## Contexto

El proyecto consiste en una aplicación móvil Android nativa desarrollada por 3 integrantes
en un lapso de 16 semanas. La aplicación tiene 5 funcionalidades principales que requieren
interfaz de usuario moderna, persistencia local de datos, comunicación con APIs REST y
arquitectura mantenible. El equipo tiene experiencia intermedia con desarrollo Android
nativo y Jetpack Compose.

## Alternativas consideradas

1. Kotlin Multiplatform (KMP) + Compose Multiplatform
   + Código compartido entre Android e iOS
   + Ecosistema en crecimiento
   - Madurez menor en iOS y tooling
   - Curva de aprendizaje adicional para el equipo
   - Mayor complejidad de configuración

2. Kotlin/JVM nativo + Jetpack Compose + Hilt + Room + Retrofit
   + Stack oficial de Google con soporte completo
   + Documentación abundante y comunidad activa
   + Integración nativa con tooling de Android Studio
   + Menor riesgo técnico para el plazo del proyecto
   - Solo plataforma Android
   - Sin reutilización de código para iOS

3. Flutter + Dart
   + Multiplataforma consolidado
   + Hot reload rápido
   - Lenguaje Dart con menor adopción en el equipo
   - Ecosistema de librerías diferente al nativo

## Decisión

Se elige Kotlin/JVM nativo con Jetpack Compose, Hilt, Room y Retrofit.

Justificación: El proyecto tiene alcance y plazo definidos (16 semanas). El equipo posee
experiencia previa con el stack nativo de Android, lo que reduce el riesgo de retrasos por
curva de aprendizaje. Jetpack Compose ofrece un toolkit UI declarativo moderno que acelera
el desarrollo de interfaces. Hilt simplifica la inyección de dependencias con integración
nativa para ViewModel y Compose. Room proporciona una capa de persistencia robusta con
soporte para corrutinas, y Retrofit es el cliente HTTP más adoptado en el ecosistema
Android.

## Consecuencias

- La aplicación solo estará disponible en Android, limitando el alcance a un solo ecosistema
  móvil. Este trade-off se acepta dado el plazo del proyecto y la experiencia del equipo.
- Se asume la dependencia del ecosistema Google/Jetpack, lo que implica mantenerse al día
  con las actualizaciones de las librerías.
- La productividad del equipo se maximiza al utilizar herramientas conocidas, reduciendo
  la fricción en la fase de desarrollo.
- La arquitectura Clean Architecture + MVVM elegida en ADR-002 se beneficia de la
  integración nativa entre Hilt, ViewModel y Compose.
