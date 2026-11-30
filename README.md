# 🖥️ HARDWARELAB — Administración de Hardware y Optimización del Sistema Operativo

Portal educativo interactivo diseñado para comprender la arquitectura interna del computador y dominar la administración y optimización de Windows mediante herramientas gráficas, **CMD** y **PowerShell**.

* **Asignatura:** Sistemas Operativos
* **Curso:** 3.º Medio — Especialidad Programación
* **Integrantes:** Jorge Araya y Fabián Alvarado

---

## 📋 Descripción del proyecto

**HARDWARELAB** integra teoría técnica, guías de optimización, referencia de comandos de consola, laboratorios prácticos y una evaluación interactiva para aprender a identificar recursos físicos, diagnosticar cuellos de botella y mantener un sistema operativo ágil y estable.

---

## 📚 Módulos y contenidos

El portal está dividido en **9 secciones teóricas y prácticas**:

1. **Inicio:** Presentación general del portal y objetivos de aprendizaje.
2. **Introducción:** Conceptos clave sobre administración de hardware, optimización del sistema e importancia del mantenimiento preventivo.
3. **Componentes de hardware:** Arquitectura interna y función de **CPU**, **Memoria RAM**, **HDD**, **SSD**, **GPU** y **Placa madre (Motherboard)**.
4. **Optimización del sistema:** Buenas prácticas en Windows (planes de energía, Sensor de almacenamiento, controladores, aplicaciones de inicio, procesos activos y consumo de memoria).
5. **Herramientas y comandos:** Referencia rápida con filtros por consola (**CMD** y **PowerShell**) y opción de copiado directo.
6. **Laboratorio práctico:** 5 tutoriales guiados paso a paso con espacios designados para adjuntar capturas de pantalla reales del equipo:
   * *Práctica 1:* Consultar procesador (`Win32_Processor`)
   * *Práctica 2:* Consultar memoria RAM (`Win32_PhysicalMemory`)
   * *Práctica 3:* Consultar discos (`Win32_DiskDrive` y `Get-Volume`)
   * *Práctica 4:* Consultar procesos activos (`tasklist` y `Get-Process`)
   * *Práctica 5:* Consultar servicios de Windows (`Get-Service`)
7. **Diagnóstico y soluciones:** Guía de resolución de problemas frecuentes (arranque lento, CPU al 100 %, poca RAM disponible y falta de espacio en disco).
8. **Evaluación de conocimientos:** Cuestionario interactivo de **10 preguntas de selección múltiple** con verificación automática de puntaje y opción de reinicio.
9. **Bibliografía:** Enlaces de referencia a la documentación oficial de Microsoft Learn.

---

## 💻 Comandos abordados

### Símbolo del sistema (CMD)
* `systeminfo` — Resumen completo del sistema operativo y hardware.
* `tasklist` — Listado de procesos en ejecución, PID y uso de memoria.
* `driverquery` — Enumeración de controladores (drivers) instalados.

### Windows PowerShell
* `Get-Process` — Inspección y ordenamiento de procesos por consumo de CPU o RAM.
* `Get-Service` — Consulta del estado de los servicios del sistema en segundo plano.
* `Get-CimInstance Win32_Processor` — Detalles físicos y lógicos del procesador.
* `Get-CimInstance Win32_PhysicalMemory` — Especificaciones de los módulos de RAM instalados.
* `Get-CimInstance Win32_DiskDrive` — Información de unidades de almacenamiento físicas e interfaz.

---

## 🚀 Cómo ejecutar el proyecto localmente

1. Clona este repositorio en tu equipo:
   ```bash
   git clone https://github.com
   ```
2. Abre la carpeta del proyecto.
3. Ejecuta el archivo `index.html` directamente en tu navegador web preferido (Chrome, Edge, Firefox) o ábrelo utilizando una extensión como **Live Server** en Visual Studio Code.

---

## 📖 Referencias oficiales

* [Documentación oficial de PowerShell — Microsoft Learn](https://microsoft.com)
* [Referencia del módulo CimCmdlets (`Get-CimInstance`)](https://microsoft.commodule/cimcmdlets/get-ciminstance)
* [Comandos de consola CMD en Windows](https://microsoft.com)
