# T4_1 - Bar Order App: Manual de Usuario

## 1. Explicación de la aplicación
Esta aplicación permite gestionar los pedidos de un bar, de manera que el personal pueda anotar qué pide cada mesa, ver el total acumulado y organizar el trabajo desde un dispositivo móvil.
Acciones más importantes:

### Ver lista de pedidos 
Al abrir la aplicación, aparece la pantalla principal, donde se ven todos los pedidos. 
- Por cada pedido se muestra el número de mesa, cuántos productos contiene y el importe total.
- **Acción**: Al pulsa el botón **"Nuevo pedido"** vas a la pantalla de "Crear Pedido".

### Crear nuevo pedido 
En la pantalla de "Crear Pedido" Puedes añadir un nuevo pedido cubriendo los datos:
1. Introduce el **número de mesa** en el cuadro de texto.
2. La aplicación validará que el número sea correcto (mayor a 0 y que no esté ya ocupada).
3. Pulsa en **"Añadir productos"** para ir al catálogo de productos.

### Selección de productos 
En la pantalla de Añadir Productos se muestra una lista de productos:
- Usa los desplegables para elegir la cantidad de cada producto (de 0 a 20).
- Al terminar, pulsa **"Confirmar"** para añadir los productos al pedido, o **"Cancelar"** si quieres salir sin guardar los cambios.

### Resumen del pedido 
Antes de guardar el pedido puedes pulsar en el botón **"Ver resumen"**.
- Aparecerá el pedido con sus detalles: los productos con sus cantidades y precios, además del precio final.
- Puedes pulsar en **"Confirmar"** para volver a la vista de Crear Pedido, y desde ahí puedes volver a modificar algún dato, pulsar **"Confirmar"** para añadir el pedido a la lista inicial, o **"Cancelar"** si quieres salir sin guardar los cambios.

| Lista de Pedidos| Crear Pedido | Selección Productos | Detalle del pedido | Resumen Pedido |
| :---: | :---: | :---: | :---: |:---: |
| <img src="https://github.com/user-attachments/assets/17d9c168-d74e-4959-b9e2-21d354bc72d9" width="160"> |<img src="https://github.com/user-attachments/assets/fb2a250f-ca1a-4180-9100-69fceb314898" width="160">  | <img  src="https://github.com/user-attachments/assets/35660b4b-7433-49b1-8779-d9b47007bdef" width="160">|<img  src="https://github.com/user-attachments/assets/d695df22-3ede-41a2-a808-00a82141d8ed"  width="160"> |<img src="https://github.com/user-attachments/assets/05a5b7b5-04f8-46cb-8d02-926258f8b280" width="160"> |

---

### Guía de elementos de navegación
Los componentes que permiten la navegación en la aplicación son:

| Elemento | Ubicación | Función |
| :--- | :--- | :--- |
| **Botón "Nuevo pedido"** | Lista de Pedidos | Inicia el flujo para crear un nuevo Pedido. |
| **Campo "Nº de Mesa"** | Crear Pedido | Identifica la mesa del pedido. |
| **Botón "Añadir productos"** | Crear Pedido | Navega hacia el catálogo de selección. |
| **Selectores de Cantidad** | Selección Productos | Desplegables para elegir unidades (de 0 a 20). |
| **Botón "Confirmar"** | Selección Productos | Guarda la selección y regresa al detalle. |
| **Botón "Ver resumen"** | Crear Pedido | Muestra el desglose final antes de guardar. |
| **Botón "Guardar pedido"** | Crear Pedido | Finaliza el proceso y añade el pedido en la lista de pedidos. |
| **Botón "Volver"** | Resumen Pedido | Regresa a la pantalla anterior desde el resumen. |

---