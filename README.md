# 🎮 POKECLICK - Videojuego 2D

## Contexto
Este videojuego fue desarrollado como **examen final de las Unidades III y IV** de la materia **Graficación** (ISC) 
del Instituto Tecnológico de Pachuca. El objetivo del examen era crear un videojuego 2D interactivo utilizando la API 
**Canvas** de HTML5, aplicando animaciones, detección de colisiones, manejo de audio e imágenes, y publicarlo en GitHub Pages.

## Objetivo
Desarrollar un videojuego 2D inmersivo llamado **Pokeclick**, donde el jugador debe atrapar el mayor número posible de Pokéballs que se desplazan constantemente por la pantalla, manteniendo siempre **25 objetos** activos.

## Justificación
El juego cumple con todos los requisitos solicitados en el examen:
- 25 objetos 2D en movimiento con **4 direcciones + movimiento circular**.
- Aleatoriedad en aparición/desaparición y velocidad diferente por objeto.
- Rebote y animación de explosión al colisionar.
- Eliminación de objetos con clic del mouse (siempre se mantienen 25 Pokéballs).
- Imagen de fondo, música de fondo y favicon.
- Puntero personalizado.
- Contador de objetos clickeados.
- Pantalla de inicio con imagen `fondo2.jpg`.
- Uso de Bootstrap para una interfaz limpia y responsiva.
- Control de versiones con Git y GitHub.

## Operación del Videojuego

### Cómo jugar:
1. Al abrir la página aparece una **pantalla de inicio** con la imagen `fondo2.jpg`.
2. Haz clic en el botón **"INICIAR JUEGO"**.
3. La música de fondo comienza automáticamente.
4. Haz clic sobre las **Pokéballs** para atraparlas.
5. Cada vez que atrapas una, desaparece y aparece otra en una posición aleatoria (siempre hay 25).
6. Las Pokéballs se mueven en **5 tipos diferentes**:
   - Arriba (vertical)
   - Abajo (vertical)
   - Horizontal (izquierda y derecha)
   - Diagonal
   - Circular
7. Si dos Pokéballs chocan, rebotan y se muestra una **animación de explosión**.
8. El contador muestra cuántas Pokéballs has atrapado.

**Recomendación:** Usa el mouse para una mejor experiencia.

## Tecnologías utilizadas
- HTML5 + Canvas 2D
- JavaScript (vanilla)
- Bootstrap 5 (en línea)
- CSS3
- Git + GitHub + GitHub Pages

## Equipo de desarrollo
- **Leon Meneses Luis Angel** - 23200854  
- **Vazquez Rivera Gildardo Jose** - 23200903  
- **Cortes Garcia Alberto Fabrizio** - 23201269
