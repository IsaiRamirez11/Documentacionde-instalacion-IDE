# Actividad 3 — Configuración de un Entorno de Desarrollo Integrado (IDE)

**Alumno:** Isai Ramírez Palma  
**Grupo:** 2 IRD G1  
**Fecha:** 1/15/26  
**Unidad:** 1  

---

## 1. IDE seleccionado

- **IDE:** Visual Studio Code  
- **Versión:** Setup-x64-1.107.1 
- **Sistema operativo:** Windows 11  
- **Otras herramientas** Git & GitHub


---

## 2. Justificación

Se eligió **Visual Studio Code** como Entorno de Desarrollo Integrado debido a los siguientes criterios:

- **Criterio 1: Ligero y multiplataforma**  
  Visual Studio Code funciona de manera eficiente en Windows, Linux y macOS, consumiendo pocos recursos del sistema.

- **Criterio 2: Integración nativa con Git y GitHub**  
  Permite el control de versiones directamente desde el editor, facilitando el uso de repositorios, commits y sincronización con GitHub.

- **Criterio 3: Amplio ecosistema de extensiones**  
  Cuenta con miles de extensiones que permiten adaptar el IDE a distintos lenguajes y necesidades de desarrollo.

---

## 3. Requisitos previos

- **Sistema operativo:** Windows 10 o superior  
- **Software adicional:**  
  - Git instalado en el sistema  
- **Permisos:**  
  - Permisos de administrador para instalar software  

---

## 4. Instalación  

### Instalación de Git

1. Descargar Git desde el sitio oficial: https://git-scm.com  
2. Ejecutar el instalador.
3. Seleccionar opciones por defecto.


![Ejecucion del instalador de git ](img/GIT_1.png)


![Ejecucion del instalador de git ](img/GIT_2.png)
4. En esta seccion se selecciona VSC 


![Ejecucion del instalador de git ](img/GIT_3.png)
5. Finalizar la instalación.


![Ejecucion del instalador de git ](img/GIT_4.png)



### Instalación de Visual Studio Code

1. Descargar Visual Studio Code desde: https://code.visualstudio.com  
2. Ejecutar el archivo `.exe`.
3. Aceptar términos y condiciones.

![Ejecucion del instalador de git ](img/VS1.png)

4. Marcar la opción **"Agregar a PATH"**.

![Ejecucion del instalador de git ](img/VS2.png)

5. Finalizar la instalación.

---

###  Verificación

- **¿Cómo comprobé que funciona?**  
  se abre el CMD y se ejecutó el comando `git --version` .

![Ejecucion del instalador de git ](img/confGIT1.png)

- **Configuracion de git a traves de comandos** 
Se abre el git BASH y se ejecutó el siguienete comando . `git config  -- global user.email "Isai Ramirez Palma"` .
para configurar el nombre del usuario.
![Ejecucion del instalador de git ](img/GITUSUARIO.png)
Se ejecutó los siguienete comando . `git config  -- global user.email "chaimovil.rp11@gmail.com"` .
para la configuracion del email.
![Ejecucion del instalador de git ](img/GITCORREO.png)
Se ejecutó los siguienete comando . ` git config --global core.editor "code --wait"`.
para la configuracion de el editor por defecto.
![Ejecucion del instalador de git ](img/GITDEFAULT.png)


- **Configuracion de VSC "Extensiones"** 
Se abre VSC y nos vamos a la seccion de extensiones donde en el buscador de extensiones debemos buscar las que a continuacion se muestran en la imagen: .
para configurar el nombre del usuario.

##  Extensiones instaladas en Visual Studio Code

### 1. Jupyter – Jupyter Slide Show support for VS Code (Microsoft)
**Justificación:**  
Esta extensión permite trabajar con notebooks de Jupyter directamente desde Visual Studio Code, facilitando la creación y visualización de contenido interactivo como presentaciones, celdas de código y resultados.

**¿Por qué usarla?**
- Permite integrar código, texto y resultados en un solo archivo.
- Es útil para presentaciones técnicas y prácticas escolares.
- Evita depender del navegador para usar Jupyter.

---

### 2. Live Server (Ritwick Dey)
**Justificación:**  
Live Server permite levantar un servidor local para visualizar proyectos web en tiempo real.

**¿Por qué usarla?**
- Refresca automáticamente el navegador al guardar cambios.
- Facilita el desarrollo de proyectos con HTML, CSS y JavaScript.
- Reduce el tiempo de prueba y error.

---

### 3. Material Icon Theme (Philipp Kief)
**Justificación:**  
Mejora la interfaz visual del editor mostrando íconos según el tipo de archivo.

**¿Por qué usarla?**
- Permite identificar archivos y carpetas fácilmente.
- Mejora la organización visual del proyecto.
- Hace el entorno más intuitivo y profesional.

---

### 4. Pylance (Microsoft)
**Justificación:**  
Pylance es un motor de análisis de código que mejora el rendimiento del desarrollo en Python.

**¿Por qué usarla?**
- Detecta errores en tiempo real.
- Ofrece autocompletado avanzado.
- Mejora la calidad del código.

---

### 5. Python (Microsoft)
**Justificación:**  
Es la extensión principal para el desarrollo de aplicaciones en Python dentro de Visual Studio Code.

**¿Por qué usarla?**
- Permite ejecutar scripts Python.
- Facilita la depuración de código.
- Integra herramientas de desarrollo.

---

### 6. Python Debugger (Microsoft)
**Justificación:**  
Permite depurar programas en Python paso a paso dentro de Visual Studio Code.

**¿Por qué usarla?**
- Ayuda a detectar errores lógicos.
- Permite inspeccionar variables durante la ejecución.
- Facilita el aprendizaje del lenguaje.

---

### 7. Python Environments (Microsoft)
**Justificación:**  
Permite administrar diferentes entornos de Python desde el editor.

**¿Por qué usarla?**
- Facilita el cambio entre versiones de Python.
- Evita conflictos entre proyectos.
- Mejora la organización del entorno de trabajo.

---

### 8. Spanish Language Pack for Visual Studio Code (Microsoft)
**Justificación:**  
Traduce la interfaz de Visual Studio Code al idioma español.

**¿Por qué usarla?**
- Facilita el uso del editor a usuarios hispanohablantes.
- Mejora la comprensión de opciones y menús.
- Reduce errores por barreras de idioma.

---

### 9. Error Lens (Alexander)
**Justificación:**  
Muestra errores y advertencias directamente en la línea de código.

**¿Por qué usarla?**
- Permite identificar errores de forma inmediata.
- Mejora la legibilidad de problemas.
- Acelera la corrección de errores.

---
![Ejecucion del instalador de git ](img/ExtensionesVSC.png)
![Ejecucion del instalador de git ](img/ExtensionesVSC2.png)

## Conclusión final

La correcta configuración del Entorno de Desarrollo Integrado (IDE) es fundamental para trabajar de manera eficiente en el desarrollo de software. A través de la instalación de Visual Studio Code, Git y las extensiones adecuadas, se logró crear un entorno de trabajo funcional, organizado y acorde a las necesidades académicas y profesionales. El uso de extensiones permite mejorar la productividad, facilitar la detección de errores y optimizar el proceso de desarrollo. En conclusión, contar con un IDE bien configurado ayuda a mejorar la calidad del código, el aprendizaje y el desempeño del desarrollador.










