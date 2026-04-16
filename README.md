# 👻 Fantasmín

**Fantasmín** es un videojuego 2D estilo *survivor-like* desarrollado en **Java** utilizando **Swing** como biblioteca gráfica.
El proyecto fue realizado como trabajo académico universitario y consiste en un juego de supervivencia en tiempo real inspirado en el género popularizado por *Vampire Survivors*.

El jugador controla un personaje que debe sobrevivir a oleadas crecientes de enemigos mientras aumenta progresivamente la dificultad del entorno.

---

# 🎮 Gameplay

El objetivo del juego es **sobrevivir el mayor tiempo posible** evitando enemigos que aparecen de forma continua y progresiva.

Durante la partida:

* el jugador puede desplazarse libremente por el mapa
* los enemigos aparecen dinámicamente
* aumenta la dificultad con el paso del tiempo
* el sistema mantiene actualización en tiempo real mediante game loop
* se detectan colisiones entre entidades
* el juego finaliza cuando el jugador pierde toda su vida

El diseño sigue la lógica clásica del género:

```
Survival Arena / Survivor-like
```

---

# 🧠 Objetivos académicos del proyecto

Este proyecto fue desarrollado para aplicar conceptos fundamentales de programación de videojuegos en Java:

* implementación de game loop
* manejo de input por teclado
* renderizado con Swing
* programación orientada a objetos
* sistema de entidades (player / enemigos)
* detección de colisiones
* spawning dinámico de enemigos
* control de estado del juego
* arquitectura modular del código

---

# ⚙️ Tecnologías utilizadas

Lenguaje:

```
Python
```

Biblioteca gráfica:

```
Pygame
```

IDE compatible:

```
Visual Studio
```

Control de versiones:

```
Git
GitHub
```

---

# 🏗️ Arquitectura del proyecto

El proyecto está organizado siguiendo una estructura modular basada en entidades del juego.

Componentes principales:

### GamePanel

Responsable de:

* ejecución del game loop
* actualización del estado del juego
* renderizado en pantalla
* control del framerate
* coordinación entre entidades

Actúa como núcleo del motor del juego.

---

### Player

Representa la entidad controlada por el usuario.

Gestiona:

* movimiento
* posición
* colisiones
* interacción con enemigos
* estado de vida

---

### Enemy

Define el comportamiento de los enemigos.

Incluye:

* desplazamiento automático hacia el jugador
* detección de impacto
* actualización por frame
* interacción con el sistema de colisiones

---

### InputHandler / KeyHandler

Administra la entrada por teclado:

Permite:

* movimiento del jugador
* control en tiempo real
* integración directa con el game loop

---

Responsable de:

* dibujar entidades
* actualizar sprites
* refrescar pantalla
* mantener coherencia visual del frame actual

---

# 🔁 Game Loop

El juego utiliza un **game loop manual basado en tiempo** para garantizar actualización constante:

Responsabilidades del loop:

* actualizar entidades
* verificar colisiones
* generar enemigos
* refrescar pantalla
* mantener fluidez del gameplay

Este loop permite comportamiento en tiempo real independiente de la velocidad de entrada del usuario.

---

# 👾 Sistema de enemigos

Los enemigos:

* aparecen dinámicamente
* persiguen al jugador
* incrementan la presión progresivamente
* forman la base del sistema de dificultad incremental

Esto genera una experiencia típica del género survivor-like.

---

# 💥 Sistema de colisiones

El juego implementa detección de colisiones entre:

```
Player ↔ Enemies
```

Cuando ocurre una colisión:

* se reduce la vida del jugador
* se evalúa condición de derrota

---

# 🚀 Cómo ejecutar el proyecto

1. Clonar el repositorio:

```
git clone https://github.com/ManuelMagide/fantasmin.git
```

2. Abrir el proyecto en:

```
Visual Studio
```

3. Ejecutar:

```
Main.py
```

El juego inicia automáticamente en ventana Swing.

---

# 🎯 Funcionalidades implementadas

Actualmente el juego incluye:

✔ movimiento del jugador
✔ enemigos con comportamiento automático
✔ game loop en tiempo real
✔ detección de colisiones
✔ renderizado continuo
✔ sistema de derrota
✔ generación dinámica de enemigos

---

# 🔮 Posibles mejoras futuras

El proyecto permite extender funcionalidades como:

* sistema de habilidades
* power-ups
* múltiples tipos de enemigos
* sistema de puntuación
* menú principal
* sonidos y música
* animaciones avanzadas
* mapas adicionales
* guardado de progreso

---

# 👨‍💻 Autor

**Manuel Magide**

Proyecto desarrollado como trabajo práctico universitario.

Repositorio:

```
https://github.com/ManuelMagide/fantasmin
```

---

# 📄 Licencia

Proyecto desarrollado con fines educativos.
Uso permitido como material de aprendizaje.
