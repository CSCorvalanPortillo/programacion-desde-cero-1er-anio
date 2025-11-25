# Proyecto Didáctico: Introducción a la Programación desde Cero  
### Taller de TICs – 1º año de Secundaria (Orientación Electrónica)

Este repositorio documenta un **trabajo práctico desarrollado en el Taller de TICs de 1º año**, orientado a introducir a los estudiantes en la **lógica de programación desde cero** mediante el uso de sensores, actuadores y situaciones de la vida cotidiana.

El proyecto fue llevado adelante conjuntamente por el equipo docente compuesto por:  
**• Docente técnico:** Carla Sofía Corvalán Portillo  
**• Docente técnico:** Sebastián Del Rincón

---

## 🧩 ¿De qué trata este trabajo práctico?

En primer año, muchos estudiantes se acercan por primera vez a la programación. Por eso, este trabajo práctico propone:

- Comprender la lógica de causa–efecto.  
- Observar cómo un programa puede controlar elementos del mundo físico.  
- Conocer sensores y actuadores a partir de ejemplos cotidianos cercanos a su experiencia.  
- Relacionar programación, electrónica y contexto real.  

El kit utilizado fue **Mis Ladrillos – Robótica**, disponible gracias a un proyecto institucional presentado por un docente de la escuela.

---

## 🎒 Enfoque pedagógico del Taller de TICs

### ✔ Programación sin sintaxis
Trabajamos con **mBlock** para que el foco esté en la lógica, no en el código. Esto permite que los estudiantes de 1º año puedan crear programas funcionales sin frustrarse por cuestiones técnicas.

### ✔ Pensar con el cuerpo y los sentidos
Las experiencias de clase conectan **lo que el estudiante piensa**, **lo que arma** y **lo que observa** en el prototipo real:

- luces que reaccionan a la oscuridad,  
- sensores que detectan movimiento,  
- actuadores que responden a una acción humana.

### ✔ Sensores y actuadores del mundo cotidiano
En cada actividad relacionamos el componente con su aplicación real:

- **LDR (fotoresistor):** luminaria pública.  
- **Ultrasonido:** puertas automáticas, estacionamiento asistido.  
- **Pulsador:** timbres, interruptores, controles domésticos.  
- **LEDs:** señalización, indicadores, paneles.

---

## 🎡 Proyectos presentados en TESLÁPOLIS

Los siguientes prototipos fueron desarrollados en el Taller y presentados por los estudiantes durante la feria anual de tecnología **TESLÁPOLIS**. Cada GIF ilustra un comportamiento real del sistema creado.

---

## 🔦 1. Luz de pasillo con sensor nocturno  
Simula una luz de pasillo que solo se activa en la oscuridad cuando una persona pisa una placa de presión.

**Componentes utilizados:**  
- Pulsador (placa de presión simulada)  
- LDR  
- LED  

![Luz de pasillo con sensor nocturno](gifs/luz_pasillo_nocturno.gif)

---

## 🪜 2. Luz de escalera combinada  
Permite encender la luz desde arriba o desde abajo. Una vez activada, se mantiene encendida por un tiempo y luego se apaga sola.

**Componentes utilizados:**  
- 2 pulsadores  
- LED  

![Luz de escalera combinada](gifs/luz_escalera_combinada.gif)

---

## 🚰 3. Dispenser automático de jabón y agua  
Simula un sistema de higiene manos–libres: el servomotor acciona el “jabón”, y un sensor infrarrojo detecta la proximidad de las manos para activar la “canilla” (LED azul).

**Componentes utilizados:**  
- Servomotor (dispenser de jabón)  
- Sensor infrarrojo  
- LED azul (agua)  

![Dispenser automático](gifs/dispenser_automatico.gif)

---

## 🚗 4. Auto seguidor de línea  
Robot móvil que utiliza dos sensores infrarrojos para detectar una línea de referencia y corregir su trayectoria, controlando los dos motores DC.

**Componentes utilizados:**  
- 2 motores DC  
- 2 sensores infrarrojos  

![Auto seguidor de línea](gifs/auto_seguidor_linea.gif)

---

## 📄 Material incluido

- `INTRODUCCIÓN A LA PROGRAMACIÓN.pdf` — Documento base del trabajo práctico.  
- Carpeta `gifs/` — Contiene las animaciones utilizadas en este README.  
- Este README — que explica el enfoque pedagógico y muestra los resultados.

---

## 🏫 ¿Por qué compartir este proyecto?

Porque enseñar programación en primer año es enseñar:

- a **pensar paso a paso**,  
- a **relacionar tecnología con su entorno**,  
- a **experimentar y construir significado**,  
- a **equivocarse sin miedo** y volver a intentar.

Este repositorio busca mostrar una forma posible, accesible y motivadora de introducir la programación a estudiantes que están dando sus primeros pasos.

---

## 🙌 Agradecimientos

Agradecemos a:

- el docente que obtuvo y facilitó el kit **Mis Ladrillos**,  
- nuestras autoridades institucionales por apoyar el Taller de TICs,  
- los estudiantes de 1º año, por su creatividad y curiosidad,  
- **TESLÁPOLIS**, la feria donde estos proyectos toman vida pública.

