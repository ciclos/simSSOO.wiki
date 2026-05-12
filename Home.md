# 🖥️ Gestión de Memoria y Procesos OS

Aplicación web que simula la gestión de memoria y procesos de un sistema operativo de manera visual e interactiva, asignando procesos y el cálculo de direcciones.

---

## 🎨 Wireframes

<img src="https://github.com/user-attachments/assets/1fc2afff-90b7-4369-9180-468f893d4ed4" width="48%" /> <img src="https://github.com/user-attachments/assets/80da1875-36ad-4b19-bf0a-c5841116fe07" width="48%" />

---

## 💻 Código

### 🔹 COMMIT 1: Particiones fijas y dibujo de memoria
El objetivo principal es que por cada proceso que se cree estos tengan su capacidad en megas a la derecha y a la izquierda en bits.

Para ello creamos clases en función de cada tamaño.A esta clase le aplicamos una nueva clase que posicionara la capacidad del proceso en bits a la izquierda, eso lo hacemos con la clase **"info-izq"** anclamos su posición con **"position: relative"** y con **"float:left"** lo empujamos hacia la izquierda. 

El valor de cada partición se calcula mediante en javaScript, con **"getComputedStyle"** que me permite seleccionar un elemento creado mediante css, como es el caso del **"::after"**,y con **"getPropertyValue"** puedo acceder al  valor del **"content"** para así  poder generar el espacio de la partición en función de los megas de la misma.

Para añadir el valor generado en función del tamaño de la partición en la clase **"info-izq"** en el content del after, le he añadido la función **"attr()"** que me permite añadirle un atributo al elemento creado mediante css, así una vez calculado el inicio y el fin de la partición le puedo asignar el valor a dicho atributo con **"Element.setAttribute(name, value)"**


<img width="700" src="https://github.com/user-attachments/assets/e82e11ab-f56c-4bc1-bc1d-c108c0394933" />


#### 📍 Pestaña lateral derecha de memoria


> **Referencias técnicas:**
> * [Pseudo-elemento ::after](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Selectors/::after)
> * [Propiedad Position](https://www.w3schools.com/Css/css_position.asp)
> * [getComputedStyle()](https://developer.mozilla.org/es/docs/Web/API/Window/getComputedStyle)
> * [getPropertyValue()](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration/getPropertyValue)
> * [attr()](https://developer.mozilla.org/es/docs/Web/API/Attr)
> * [setAttribute()](http://developer.mozilla.org/es/docs/Web/API/Element/setAttribute)



#### 📍 Información izquierda de memoria

> **Referencias técnicas:**
> * [Whitespace](https://css-tricks.com/almanac/properties/w/whitespace/)
> * [Salto de linea en CSS](https://www.esthersola.com/como-crear-un-salto-de-linea-con-css/)
---

### 🔹 COMMIT 2: Dibujo de los procesos

<img src="https://github.com/user-attachments/assets/840e414f-c678-427d-8c5a-692f28219db7"  width="700"/>


#### 📍 Información izquierda de proceso

<img   src="https://github.com/user-attachments/assets/345a08f9-813d-4721-a888-891512a6b32d" width="700"/>

### 🔹 COMMIT 3: Particiones fijas. Drag and drop.  

<img src="https://github.com/user-attachments/assets/6d43fca5-1501-4a94-b873-74323e5773cf" width="700" />

#### 📍 Evento dragover 

<img src="https://github.com/user-attachments/assets/f322a729-5c32-4d83-98a0-ba3b065e3d8b" width="700"/>

#### 📍 Evento dragstart

<img src="https://github.com/user-attachments/assets/249cc8a4-6a29-426d-a5ea-d17229d32afb" width="700"/>

> **Referencias técnicas:**
> * [Dragover](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/dragover_event)
> * [Data Transfer getData](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/getData)
> * [Data Transfer setData](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/setData)
---
