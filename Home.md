# 🖥️ Gestión de Memoria y Procesos OS

Aplicación web que simula la gestión de memoria y procesos de un sistema operativo de manera visual e interactiva, asignando procesos y el cálculo de direcciones.

---

## 🎨 Wireframes

<img src="https://github.com/user-attachments/assets/1fc2afff-90b7-4369-9180-468f893d4ed4" width="48%" /> <img src="https://github.com/user-attachments/assets/80da1875-36ad-4b19-bf0a-c5841116fe07" width="48%" />

---

## 💻 Código

### 🔹1. Particiones fijas y dibujo de memoria
El objetivo principal es que por cada proceso que se cree estos tengan su capacidad en megas a la derecha y a la izquierda en bits.

Para ello creamos clases en función de cada tamaño.A esta clase le aplicamos una nueva clase que posicionara la capacidad del proceso en bits a la izquierda, eso lo hacemos con la clase **"info-izq"** anclamos su posición con **"position: relative"** y con **"float:left"** lo empujamos hacia la izquierda. 

El valor de cada partición se calcula mediante en javaScript, con **"getComputedStyle"** puedo seleccionar un elemento creado mediante css, como es el caso del **"::after"**,y con **"getPropertyValue"** puedo acceder al valor del **"content"** para así poder generar el espacio de la partición en función de los megas de la misma.

Para añadir el valor generado en función del tamaño de la partición en la clase **"info-izq"** en el content del after, le he añadido la función **"attr()"** que me permite añadirle un atributo al elemento creado mediante css, así una vez calculado el inicio y el fin de la partición le puedo asignar el valor a dicho atributo con **"Element.setAttribute(name, value)"**.


<img width="700" src="https://github.com/user-attachments/assets/e82e11ab-f56c-4bc1-bc1d-c108c0394933" />


> **Referencias técnicas:**
> * [Pseudo-elemento ::after](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Selectors/::after)
> * [Propiedad Position](https://www.w3schools.com/Css/css_position.asp)
> * [getComputedStyle()](https://developer.mozilla.org/es/docs/Web/API/Window/getComputedStyle)
> * [getPropertyValue()](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration/getPropertyValue)
> * [attr()](https://developer.mozilla.org/es/docs/Web/API/Attr)
> * [setAttribute()](http://developer.mozilla.org/es/docs/Web/API/Element/setAttribute)


---

### 🔹 2.Dibujo de los procesos

En los procesos se ha posicionado su capacidad en megas a la derecha y a la izquierda en bits de la misma manera que en las particiones anteriores, con la diferencia de que estos valores se han generado dinámicamente mediante css. 

La etiqueta span del la clase **"info-izq"** se ha posicionado abajo de la clase padre con lo cual el contenido del **"::after"** de **"info-izq"** queda por encima. Para que el **"::after"** del padre tenga los saltos de linea en el **"content"** se ha utilizado el carácter **"\A"**, secuencia de escape en CSS que representa un salto de línea (Line Feed).En CSS, el símbolo \ inicia una secuencia de escape para caracteres Unicode.
En la tabla Unicode, el valor hexadecimal A (que es 10 en decimal) corresponde al carácter Line Feed (salto de línea).

Para que esto se aplique es necesario añadir y usar el atributo **" white-space: pre"** de esta manera le estamos indicando que respete los espacios en blanco, incluido el salto de linea, sin este atributo el **"\A"** no funcionaria.

<img width="700" src="https://github.com/user-attachments/assets/80d4459e-d0df-4639-b019-803ca0e739fd" />



> **Referencias técnicas:**
> * [Whitespace](https://css-tricks.com/almanac/properties/w/whitespace/)
> * [Salto de linea en CSS](https://www.esthersola.com/como-crear-un-salto-de-linea-con-css/)

---

### 🔹 3. Particiones fijas. Drag and drop.  
El objetivo es hacer que los procesos sean movibles hacia las particiones de memoria, estas recogerán el elementos añadiéndolo a la partición que escuche el evento correspondiente.A su vez estas particiones de memoria guardan el valor restante de su capacidad después de que se le haya añadido un proceso.

Para que que los procesos sean drageables lo principal es que estos tenga el atributo **"draggable="true""**, de esta manera se podrá acceder a dicho proceso y preguntar por el evento **"dragstart"**, con **"dataTransfer.setData()"** asignaremos el elemento del evento y a su vez guardaremos su **"id"**. En las particiones deberos preguntar por 2 eventos el **"dragover"** y el **"drop"**.En el dragover se detendrá el evento para indicarle al navegador que vamos a gestionar la ubicación de ese elemento draggable, así se podrá lanzar el siguiente evento **"drop"** en el cual el proceso arrastrado pasa a ser hijo de la partición en la cual se deja caer dicho elemento.


<img width="700" src="https://github.com/user-attachments/assets/1f1e0d59-2344-48c3-89a1-fb5975f4a025" />



> **Referencias técnicas:**
> * [Dragover](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/dragover_event)
> * [Data Transfer getData](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/getData)
> * [Data Transfer setData](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/setData)
---

### 🔹 4. Particiones fijas. Calculo del espacio disponible. Tooltip. 

El objetivo principal del tooltip es que muestre el espacio restante de la partición tanto si se ha añadido un proceso, para visualizar su capacidad restante como si no.

Para posicionarlo la clase **"tooltip"** tendra un **"position: relative"** asi con **"position: absolute"** lo sacaremos del flujo normal y lo posicionaremos en la parte que tiene que posicionarse el elemento.Para que el tooltip este por encima del elemento en el cual vamos a posicionarlo usamos **"z-index: 1"**, para que no se visualize el tooltip hasta que hagamos hover por el usamos la propiedad **"visibility:hidden"** de la cual cambiaremos su estado a **visible** cuando el usuario pase por encima de la partición correspondiente.

Para posicionar la flecha la sacamos por completo del contenedor con **"bottom:100%"**, con lo cual esta aparecera por la parte de arriba de la caja, para hacer la punta de la flecha usamos **"border-color: transparent  transparent var(--color-toltip) transparent"**. El orden del **border-color** es el siguiente " TOP, RIGHT, BOTTOM, LEFT " con lo cual le indicamos que solo pinte en el bottom.

<img width="700" src="https://github.com/user-attachments/assets/7768aa26-2258-4b55-bd2d-a6a436abca96" />


> **Referencias técnicas:**
> * [Border-color](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/border-color)
> * [visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/visibility)
---

### 🔹 5. Particiones fijas. Limitación drag and drop según espacio. 

El objetivo es que por cada intento de añadir un proceso a una partición mas pequeña que es proceso a añadir este no se añada y avise el usuario.

Esto se calcula en cada evento del drop de la partición, para ello recogemos el **"height"** de la partición con **"parseInt(getComputedStyle(this).height)"** y de la misma manera recogemos el **"height"** del proceso y realizamos el calculo correspondiente, el resultado se añadira al tooltip anterior de manera informativa para el usuario. En caso de que el tamaño restante de la partición sea menor a 0 avisaremos la usuario con un mensaje

<img width="700" src="https://github.com/user-attachments/assets/0568f75a-a078-403e-a386-1b90be705865" />

> **Referencias técnicas:**
> * [getComputedStyle()](https://developer.mozilla.org/es/docs/Web/API/Window/getComputedStyle)

---


### 🔹 6 .Creación de procesos nuevos y creación de particiones nuevas.

Para añadir procesos se ha creado un modal, con los campos necesarios para su creación. EL objetivo es que cuado este modal aparezca el fondo de la pagina quede en otra tonalidad y el modal por encima del contenido de la web.

Aquí la propiedad **"position:fixed"**  ha permitido que el modal quede totalmente anclado por encima del contenido de la web, sin esta propiedad, el modal quedaría en el mismo plano que el contenido de la web y no se vería el fondo del contenido de la web. También para que esta propiedad funcione de esta manera es necesario el uso de la propiedad **"z-index"** en la cual le indicamos que estará por encima de la capas anteriores.

<img width="700" src="https://github.com/user-attachments/assets/2ad2015a-b28a-4fab-b29e-ab29d14e5e0d" />


> **Referencias técnicas:**
> * [position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position)
> * [z-index](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/z-index)

---

### 🔹 7. Particiones fijas. Pantalla reubicación.

EL objetivo de este modal es que el usuario pueda visualizar de forma interactiva como cambia la ubicación de un proceso teniendo en cuenta el registro base del proceso y como incrementa su memoria física respecto a la memoria virtual.

Para ello se ha utilizado la técnica anterior para mostrar el modal sin que el contenido principal de la web deje de visualizarse.Para posicionar la tabla dentro del contenedor de modal he ha utilizado **"positon:absolute"** para que salga del flujo normal, y para posicionar la tabla del contenido los atributos **top** y **left**.

En la celda del resultado por cada cambio que se hace en el input se realiza la operación de registro base + memoria virtual, para que el proceso de la operación sea más perceptible para el usuario se activa una animación cada vez que hay un cambio en dicho input.Esta animación se basa en cambiar la escala del tamaño de la celda.Para que al finalizar la animación mantenga el tamaño establecido en el ultimo keyframe se ha usado **"animation-fill-mode: forwards"**, si esta propiedad el elemento volvería a su estado original antes de la animación.
Para añadir esta animación cada vez que el input escuche el evento asignado **"change"**, ha sido necesario el uso de **"offsetWidth"**,después de quitar la animación para volver a añadírsela al elemento, es necesario ya que al quitar la clase para volver a añadirla y que se ejecute, el navegador puede considerar que no ha habido ningún cambio en el DOM y omitir la animación añadida, con **"offsetWidth"** obligamos al navegador a recalcular el css, con lo cual ahora si recibe el cambio de haber añadido nuevamente la animación **"pop"** de la suma.

<img width="700" src="https://github.com/user-attachments/assets/a093d8c1-bb8d-4657-a97c-7e98cc0c9a00" />


> **Referencias técnicas:**
> * [top](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/top)
> * [left](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/left)
> * [animation-fill-mode](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-fill-mode)




---

### 🔹 8. Tour inicial.

El objetivo de este tour es enseñar al usuario las partes de la app y como se pueden interactuar con ellas.

Para ello en el contenedor del tour se ha utilizado **"position:absolute"** y con **"z-index:100"** lo posicionamos por encima del contenido.Para que esta capa quede translucida, en el brackgroun-color le ponemos un valor en el alpha, lo que hace que el fondo quede con una capa media que nos permite seguir visualizando el fondo.
Para las cajas que contienen la información del contenido a explicar, se le ha añadido un span, este span contiene una flecha que apunta hacia el elemento a explicar.Para poder colocar esta flecha donde nos plazca en el contenedor de la instrucción se le ha añadido **position:absolute**.Este span tiene 4 clases adicionales, que son las encargadas de  posicionar nuestra flechita en la dirección que queramos. Para posicionar estas clases se ha usado **"transform: rotate(90deg)"** el valor se ha ido cambiando según la orientación del mismo.

Para pasar de un instrucción a otra se ha hecho con valores numéricos con javaScript y dependiendo de la instrucción en la que nos encontremos pasara a la instrucción que le corresponda activando y desactivando la caja de instrucción que le siga con **"display: none"** y **"display:block"**.En la paso del tour para las explicaciones se ha usado esta misma propiedad para mostrar contenido necesario a mostrar al usuario como los modales de creación de particiones y procesos.

En el proceso de pasar de una instrucción a otra también se le ha añadido una animación con el objetivo de que su aparición dinámica sea mas suave visualmente.Esta animación también sea hecho con **"transform: scale(0)"** y **"animation-fill-mode: forwards"**.

En la instrucción 7 se muestra como se puede añadir un proceso a una animación para ello también se ha hecho uso de las animaciones para hacer el efecto de drag del proceso sobre la partición.Para hacer la animación de movimiento se ha usado la propiedades **"left"** y **"bottom"**, también para que esta animación sobresalga de la veladura del fondo de la web se ha añadido **"z-index"**.En la finalización de dicha animación se ha añadido un evento para cuando esta termine, el proceso movido se añada a la partición con **"appendChild"** y pasando a la siguiente instrucción de manera automática.

<img width="700" src="https://github.com/user-attachments/assets/b04a5ef3-c7ad-4f1f-ba4d-8b37f03800f4" />

> **Referencias técnicas:**

> * [transform](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/transform)
> * [display](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/display)
> * [animation-fill-mode](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-fill-mode)

---

### 🔹 9. Procesos. Dibujo tablas para procesos. Tabla de llegada. Colocación de los elementos.

Para posicionar las tablas se ha seguido el mismo planteamiento usado anteriormente, el contenedor principal que contiene las distintas tablas tiene la propiedad  **"position: relative"**, y a su vez los contenedores dentro del mismo **"position:absolute"** para posicionar cada elemento de manera individual según la necesidad.


<img width="700" src="https://github.com/user-attachments/assets/f808b848-3840-4dcb-8485-87c6e4ae3605" />

> **Referencias técnicas:**
> * [Propiedad Position](https://www.w3schools.com/Css/css_position.asp)
---

### 🔹 10.Procesos. Añadido de filas en función de las filas de la tabla de llegada. Aumento de columnas.

EL objetivo principal es que el usuario añada procesos y que por cada proceso se añada una fila a las tablas de algoritmos de planificación.Para ello se le ha asignado a cada tabla un id único.Primero se añadirá la fila a la tabla de procesos, con **"querySelector"**  accederemos al **tbody** de la tabla de procesos, creamos un **tr** con **"createElement"** y por cada celda que tiene nuestra tabla, en este caso 3 celdas, añadimos un **td**.

Para añadir las filas correspondientes a las tablas de cada algoritmo llamamos una función pasándole como parámetro el id de cada tabla, de esta manera accedemos al id de cada tabla y con ello a su tbody. La complejidad en este momento esta en acceder a los **td**, para ello con **querySelectorAll** hacemos lo siguiente -> **"querySelectorAll("table#" + tablaId + " tbody tr:first-child td").length"**, accedemos a la tabla y a su **tbody**, cogemos su primer hijo en este caso el primer **tr** y muy **importante** contamos cuantos **td** tiene el **tr**, este valor es el que nos va a marcar la longitud de nuestras tablas ya que esta longitud podrá variar dependiendo de cada tabla ya que también se podrán añadir columnas a cada tabla de algoritmos planificados. De esta manera  crearemos tantos **td** como cantidad de td tengamos en el **tr** inicial de la tabla.Para que estos **td** sean visibles les añadimos **"&nbsp"** esto nos crea un espacio en cada celda creada para que sean visibles.

Ahora el segundo objetivo es poder añadir columnas a nuestras tablas de algoritmos de forma dinámica, para ello vamos a seguir ligeramente la metodología anterior, acceder a cada tabla por su id, y añadir a cada  **tr** de la tabla en cuestión un **"td"** mediante su ID,ahora viene la complejidad para ello tenemos que acceder al  ultimo de **"td"** del **"tr"** y lo hacemos asi **"document.querySelector("table#" + tablaId + " tbody tr:first-child").cells.length - 1;"** 


<img width="700" src="https://github.com/user-attachments/assets/28e3b852-8615-4619-b35e-3c60b8677024" />



> **Referencias técnicas:**
> * [first-child](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Selectors/:first-child)
> * [&nbsp](https://www.w3schools.com/html/html_entities.asp)

---
### 🔹 11.Procesos. Captura del ratón y representación.

El objetivo es que  cuando el usuario haga click en una celda de cualquiera de las tablas de algoritmos planificados se añada una "E" y si hace dobleClick una "X".
Para ello se accede al DOM y por cada celda de nuestra fila de la tabla preguntamos por los eventos **"click"** y **"dblclick"** con un **"innerText"** escribimos en esa celda el carácter en cuestión.
Para que esta acción se mas notable para el usuario se ha reutilizado el la animación "pop" usada en la suma de la reubicación, y para ello se ha utilizado la misma técnica de añadido de la animación usando **"void filaTiempos.cells[index].offsetWidth"** para que el DOM recalcule el css.

<img width="700" src="https://github.com/user-attachments/assets/a785f403-ab34-40e4-bfd1-d0d5bc050ea3" />

> **Referencias técnicas:**
> * [addEventeListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
> * [innerText](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText)
