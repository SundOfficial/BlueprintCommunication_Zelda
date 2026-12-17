<div align="center">

# Blueprint Communication | Grupo Zelda

**Proyecto académico de aventura y plataformas en tercera persona.**

![Unreal Engine 5.8](https://img.shields.io/badge/Unreal_Engine-5.8-313131?style=flat-square&logo=unrealengine)
![Blueprints](https://img.shields.io/badge/Desarrollo-Blueprints-2563EB?style=flat-square)
![Niveles](https://img.shields.io/badge/Niveles-3-16803C?style=flat-square)
![Git LFS](https://img.shields.io/badge/Git-LFS-F05032?style=flat-square&logo=git&logoColor=white)

</div>

## Descripción del proyecto

Videojuego inspirado en *The Legend of Zelda*, desarrollado en Unreal Engine mediante Blueprints. El jugador debe superar tres niveles de exploración, acertijos y plataformas utilizando las mecánicas de **Jump** y **Dash** para completar la aventura.

## Mecánicas implementadas

| Mecánica | Descripción |
| :--- | :--- |
| **Jump (Salto)** | Permite superar obstáculos, alcanzar zonas elevadas y desplazarse entre plataformas. |
| **Dash (Impulso)** | Desplazamiento rápido terrestre y aéreo, con tiempo de recarga, efectos de partículas e indicador en el HUD. Se desbloquea en el Nivel 2 y se conserva en el Nivel 3. |

### Controles principales

| Acción | Control |
| :--- | :--- |
| Jump | <kbd>Space</kbd> (Barra espaciadora) |
| Dash | <kbd>Left Shift</kbd> (Shift izquierdo) |
| Entregar la llama en el altar | <kbd>Clic derecho</kbd> |

## Niveles del juego

| Nivel | Contenido y desafíos |
| :--- | :--- |
| **01 · `StartingMap`** | Ampliación y mejoras del nivel introductorio, incorporación de un laberinto y un puzzle de luces. |
| **02 · `Nivel2`** | Transporte de una llama elemental con vida limitada, zonas de viento continuo, tres refugios de recuperación, altar de desbloqueo del Dash, parkour, checkpoints y teletransporte al siguiente nivel. |
| **03 · `Level3`** | Coleccionables en plataformas aéreas, puertas activadas por recolección y palancas, islas y plataformas móviles, retorno al inicio en caso de caída y salto final para completar el juego. |

### Sistemas complementarios

- Menú principal, pantallas de carga y pantalla de victoria con retorno al menú.
- HUD en español con indicadores de coleccionables, vida de la llama y recarga del Dash.
- Efectos visuales de viento y Dash, pantalla de desbloqueo de habilidad y persistencia de habilidades entre niveles.

## Instalación y ejecución

**Requisitos:** Unreal Engine 5.8, Git, Git LFS, teclado y ratón. La versión del motor debe coincidir con la indicada en el archivo `.uproject`.

**1. Clonar el repositorio y descargar sus recursos:**

```bash
git lfs install
git clone https://github.com/SundOfficial/BlueprintCommunication_Zelda.git
cd BlueprintCommunication_Zelda
git lfs pull
```

**2. Ejecutar el juego:**

1. Abrir [`BlueprintCommunication.uproject`](BlueprintCommunication.uproject) con Unreal Engine.
2. Abrir el mapa `Menu_Level` si no se carga automáticamente.
3. Presionar **Play** en el editor y seleccionar **Comenzar Partida**.

> [!NOTE]
> Si Unreal Engine solicita habilitar algún plugin requerido por el proyecto, habilitarlo y reiniciar el editor.

## Integrantes del equipo

- Lucas Steve Rodriguez Zaldivar
- William Adalid Ramos Honorato
- Nathalie Michelle Carbajal Jerezano
