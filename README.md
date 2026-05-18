# Proyecto Integrador

## Problem Statement

Desarrollo de una aplicación móvil Android nativa que resuelve [descripción del problema a resolver]. La aplicación permite a los usuarios [funcionalidades principales], abordando las necesidades identificadas en el análisis de requisitos.

## Integrantes del Equipo

- [Nombre Integrante 1]
- [Nombre Integrante 2]
- [Nombre Integrante 3]

## Prototipo Figma

[Enlace al prototipo Figma]

## Arquitectura

El proyecto sigue una arquitectura multi-módulo con Clean Architecture y MVVM. Ver `docs/adr/` para los detalles de las decisiones de arquitectura.

## Estructura del Proyecto

```
proyecto-integrador/
├── app/            ← módulo :app (punto de entrada)
├── feature/        ← módulos :feature:*
├── core/           ← módulos :core:domain, :core:data, :core:ui
├── docs/           ← documentación y ADRs
├── gradle/         ← version catalog y wrapper
└── .github/        ← CI/CD y plantillas
```
