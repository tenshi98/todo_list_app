# Aplicación de Gestión de Tareas - Todo List

Una aplicación sencilla y eficiente desarrollada con Flutter para gestionar tareas diarias, permitiendo organizar actividades por categorías y filtrar su estado de completitud.

## Tabla de Contenidos
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Cómo Ejecutar el Proyecto](#cómo-ejecutar-el-proyecto)
- [Ejemplos de Uso](#ejemplos-de-uso)
- [Estructura de Carpetas](#estructura-de-carpetas)
- [Explicación de Módulos](#explicación-de-módulos)
- [Solución de Problemas](#solución-de-problemas)
- [Notas Adicionales](#notas-adicionales)

## Tecnologías Utilizadas
- **Flutter**: Framework para el desarrollo de aplicaciones multiplataforma.
- **Dart**: Lenguaje de programación utilizado por Flutter.
- **Provider**: Librería para la gestión de estado de la aplicación.
- **Cupertino Icons**: Iconografía estilo iOS.

## Características
- **Creación de Tareas**: Permite añadir tareas con un título y una categoría específica.
- **Edición de Tareas**: Capacidad para modificar el título y la categoría de tareas ya creadas.
- **Eliminación de Tareas**: Opción para borrar tareas de la lista.
- **Control de Estado**: Marcar tareas como completadas o pendientes con un solo toque.
- **Filtrado Dinámico**: Filtrar la lista de tareas por:
    - Todas
    - Completadas
    - Pendientes
- **Interfaz Personalizada**: Tema visual definido para mantener la consistencia estética.

## Requisitos
- **Flutter SDK**: Versión compatible con Dart `^3.5.3`.
- **IDE**: Visual Studio Code, Android Studio o IntelliJ IDEA con plugins de Flutter y Dart.
- **Dispositivo/Emulador**: Un dispositivo Android/iOS real, un emulador o un navegador web compatible.

## Instalación
1. Clona el repositorio en tu máquina local:
   ```bash
   git clone https://github.com/tenshi98/todo_list_app.git
   ```
2. Navega hacia la carpeta del proyecto:
   ```bash
   cd todo_list_app
   ```
3. Instala las dependencias del proyecto:
   ```bash
   flutter pub get
   ```

## Configuración
El proyecto viene configurado por defecto para ejecutarse en múltiples plataformas. No se requieren configuraciones adicionales de variables de entorno o claves API para el funcionamiento básico.

## Cómo Ejecutar el Proyecto
Para ejecutar la aplicación en el dispositivo o emulador activo:
```bash
flutter run
```

## Ejemplos de Uso
- **Añadir una tarea**: Haz clic en el botón de agregar, ingresa el nombre de la tarea (ej. "Comprar leche") y la categoría (ej. "Hogar"), luego guarda.
- **Completar una tarea**: En la lista principal, selecciona la tarea para cambiar su estado entre completada y pendiente.
- **Filtrar tareas**: Utiliza el selector de filtro en la pantalla principal para ver solo las tareas pendientes o las ya finalizadas.

## Estructura de Carpetas
```text
todo_list_app/
├── android/               # Configuración específica para Android
├── ios/                   # Configuración específica para iOS
├── linux/                 # Configuración específica para Linux
├── macos/                 # Configuración específica para macOS
├── web/                   # Configuración específica para Web
├── windows/               # Configuración específica para Windows
├── lib/                   # Código fuente de la aplicación
│   ├── models/            # Definiciones de modelos de datos
│   ├── providers/         # Lógica de negocio y gestión de estado
│   ├── screens/           # Pantallas de la interfaz de usuario
│   ├── theme/             # Definiciones de estilos y temas
│   └── widgets/           # Componentes de UI reutilizables
├── test/                  # Pruebas unitarias y de widgets
├── analysis_options.yaml  # Reglas de análisis de código (linter)
├── pubspec.lock           # Versiones exactas de dependencias instaladas
└── pubspec.yaml           # Configuración del proyecto y dependencias
```

## Explicación de Módulos
- `lib/models/`: Contiene la clase `Task`, que define la estructura de una tarea (id, título, categoría y estado).
- `lib/providers/`: Implementa `TaskProvider`, el motor de la aplicación que gestiona la lista de tareas, los filtros y las operaciones de CRUD (Crear, Leer, Actualizar, Borrar).
- `lib/screens/`: Define las vistas principales:
    - `TaskListScreen`: Vista principal donde se listan y filtran las tareas.
    - `TaskFormScreen`: Formulario para crear y editar tareas.
- `lib/theme/`: Contiene `AppTheme`, donde se centralizan los colores y estilos de la aplicación.
- `lib/widgets/`: Componentes pequeños como `TaskItem` y `ElevationButton` para evitar duplicidad de código en las pantallas.

## Solución de Problemas
- **Error de dependencias**: Si encuentras errores al ejecutar, intenta limpiar el proyecto y reinstalar:
  ```bash
  flutter clean
  flutter pub get
  ```
- **Problemas de renderizado**: Asegúrate de que tu emulador esté actualizado y que la versión de Flutter sea la correcta (`flutter doctor`).

## Notas Adicionales
Este proyecto fue diseñado siguiendo el patrón de arquitectura basado en `Provider` para separar la lógica de negocio de la interfaz de usuario, facilitando así el mantenimiento y la escalabilidad.
