# ADR-003: Estrategia de Persistencia y Sincronización de Datos

## Estado

Aceptado — 17 de mayo de 2026

## Contexto

La aplicación requiere almacenamiento local de datos para funcionamiento offline y
sincronización con un backend REST cuando haya conectividad. Los datos incluyen
entidades de negocio con relaciones complejas (uno a muchos, muchos a muchos),
preferencias de usuario y estado de sincronización.

El equipo necesita decidir:
1. La librería de persistencia local para datos estructurados y preferencias
2. La estrategia de sincronización entre el backend y la base de datos local

## Alternativas consideradas

1. Room (SQLite) + DataStore + WorkManager
   + Room: ORM oficial de Google con soporte para corrutinas y Flow
   + Room: verificación de queries en tiempo de compilación
   + DataStore: reemplazo moderno de SharedPreferences con soporte para Flow
   + WorkManager: trabajos diferibles garantizados incluso tras reinicio del dispositivo
   + Integración nativa entre Room, WorkManager y Hilt
   - Room requiere definición de esquemas SQL, DAOs y entidades
   - Mayor boilerplate inicial comparado con soluciones NoSQL

2. SQLDelight + Multiplatform Settings + Sincronización manual con corrutinas
   + SQLDelight genera código tipado desde archivos .sq
   + Compatible con Kotlin Multiplatform
   - Curva de aprendizaje adicional (sintaxis .sq)
   - Menor integración con el ecosistema Jetpack (Hilt, WorkManager)
   - La sincronización manual con corrutinas requiere manejo explícito del ciclo de vida

3. Realm + Sincronización automática (MongoDB Device Sync)
   + Sincronización out-of-the-box con backend MongoDB
   + Modelo de datos orientado a objetos
   - Dependencia de un ecosistema propietario (MongoDB)
   - Mayor tamaño de APK (~5-10 MB adicionales)
   - El backend del proyecto no usa MongoDB

## Decisión

Se elige Room para la persistencia de datos estructurados, DataStore para preferencias de
usuario y WorkManager para la sincronización periódica con el backend.

Justificación: Room es la solución oficial de Google con verificación en tiempo de
compilación, integración nativa con Flow (reactivo) y soporte de primera clase para Hilt.
DataStore reemplaza SharedPreferences con una API basada en corrutinas, eliminando
operaciones bloqueantes en el hilo principal. WorkManager garantiza la ejecución de tareas
de sincronización incluso si la app se cierra o el dispositivo se reinicia, y permite
definir constraints de red (conectividad WiFi, datos móviles). Este stack evita
dependencias externas adicionales y se alinea con el stack definido en ADR-001.

## Consecuencias

- La definición inicial de entidades, DAOs y migraciones de Room implica un mayor esfuerzo
  de setup comparado con alternativas NoSQL. Este costo se acepta a cambio de type-safety
  y rendimiento en consultas complejas.
- Las migraciones de esquema de Room deben manejarse explícitamente; cualquier cambio en
  las entidades requiere una estrategia de migración (destructiva o progresiva).
  Se acepta el overhead de mantenimiento de migraciones a cambio de integridad de datos.
- La sincronización con WorkManager introduce una latencia inherente (los trabajos se
  ejecutan según constraints del sistema), lo que significa que los datos pueden no estar
  actualizados al instante. Se acepta este comportamiento para operaciones no críticas en
  tiempo real.
- DataStore (Preferences) no está diseñado para grandes volúmenes de datos; se limita su
  uso a configuraciones y preferencias simples del usuario (tema, idioma, tokens de sesión).
