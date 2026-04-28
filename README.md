# Cholet Survival

Juego de supervivencia en 3D inspirado en la arquitectura cholet de El Alto, Bolivia.

## Descripción

Juego de supervivencia donde el jugador debe enfrentar enemigos en un edificio de 3 pisos con arquitectura cholet característica de Bolivia. El jugador podrá moverse, saltar, y disparar para eliminar enemigos.

## Género

- Supervivencia / Acción 3D

## Requisitos

- Unity 2022.3 LTS o superior
- Visual Studio 2022 o VS Code
- Cinemachine Package

## Controles

| Tecla | Acción |
|------|--------|
| W/A/S/D o Flechas | Movimiento |
| Shift | Correr |
| Espacio | Saltar |
| Clic Izquierdo | Atacar (Raycast) |
| R | Recargar |
| Escape | Pausar / Menú |
| Mouse | Girar cámara |

## Instalación

1. Descargar e instalar Unity 2022.3 LTS
2. Crear nuevo proyecto 3D
3. Importar Cinemachine desde Package Manager
4. Importar assets cholet
5. Copiar scripts de la carpeta Assets/Scripts

## Estructura de Scripts

```
Assets/Scripts/
├── Player/
│   ├── PlayerMovement.cs      - Movimiento fluido + rotación cámara
│   ├── PlayerController.cs  - Máquina de estados (Idle/Run/Jump/Attack)
│   └── WeaponSystem.cs     - Sistema de combate (Raycast)
├── Camera/
│   └── CameraRig.cs       - Cinemachine FreeLook
├── Combat/
│   ├── IDamageable.cs     - Interfaz para daño
│   ├── HealthSystem.cs   - Sistema de salud genérico
│   └── EnemyHealth.cs    - Salud del enemigo
├── AI/
│   └── EnemyAI.cs        - NavMesh Agent (persigue al jugador)
├── Core/
│   ├── GameManager.cs    - Gestión del juego (score, lives, game loop)
│   └── UIManager.cs    - Interfaz de usuario
├── UI/
│   └── UIManager.cs    - UI (HUD, menús, salud, ammo)
└── Events/
    └── GameEvents.cs    - Eventos para desacoplar UI
```

## Capas (Layers)

- Player
- Enemy
- Environment
- Projectile
- UI

## Tags

- Player
- Enemy
- Ground
- Obstacle

##Arquitectura POO

### Herencia
- `MonoBehaviour` - Clase base para todos los scripts

### Interfaces
- `IDamageable` - Implementada por cualquier objeto que pueda recibir daño

### Eventos
- `GameEvents` - Sistema de eventos para desacoplar lógica de UI

## Etapas de Desarrollo

1. ✅ Fundamentos y Locomoción (Etapa 1)
   - PlayerMovement.cs
   - PlayerController.cs
   - CameraRig.cs
   
2. 📋 Sistema de Combate y Animación (Etapa 2)
   - WeaponSystem.cs
   - Animator Controller con Blend Trees
   - Munición y recarga
   
3. 📋 IA Básica e Interacción (Etapa 3)
   - EnemyAI.cs con NavMesh
   - IDamageable interface
   
4. 📋 Game Loop y UI (Etapa 4)
   - UIManager.cs
   - Menú principal
   - Health bar
   - Score counter
   - Game Over / Victory

## Assets Recomendados

- Unity Starter Assets (Third Person Character)
- Mixamo (modelos + animaciones)
- Assets cholet de FreeFBX o itch.io

## Créditos

- Inspirado en la arquitectura de Freddy Mamani (El Alto, Bolivia)
- Programa: Unity 2022.3 LTS
