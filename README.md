[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/ldLXoPBi)

# Disneco

**Name:** Jose Alejandro Melo  

> Compara, conversa y sigue tus pedidos.

**Disneco** combina las palabras **distribuidores**, **negocios** y **comunicación**. Es una plataforma web que busca facilitar la relación comercial entre pequeños negocios y sus distribuidores mediante la comparación de ofertas, la comunicación directa y el seguimiento de pedidos.

## Enlaces del proyecto

- [Wireframe anotado en Figma](https://www.figma.com/design/YT6df1iNeXWS55ksIbrIaM/Untitled?node-id=4-26&t=jYCmcgsgUhXlxhji-1)
- [Página de Disneco en GitHub Pages](https://dsaw-2026-2.github.io/hw1-team-readme-and-project-kickoff-JoseAlejandroMeloM/)

## Problema

Los administradores de pequeños comercios no cuentan con un espacio centralizado para comparar ofertas de distribuidores, conversar sobre productos específicos y hacer seguimiento a sus pedidos y entregas.

El problema fue identificado a partir de información recopilada sobre **Sol y Luna**, una papelería de Chía, durante la clase de Desarrollo de Aplicaciones Web del profesor **Miguel Alfonso Varela Fonseca**. Actualmente, la administradora debe contactar a los proveedores por separado y comparar manualmente variables como el precio, la referencia, la presentación, la cantidad mínima, la disponibilidad, la forma de pago y el tiempo de entrega.

Una papelería puede manejar pedidos de aproximadamente 1.500 productos, organizados en lotes y distribuidos entre varios proveedores. La información queda separada entre conversaciones, llamadas, facturas, notas y una plataforma de ventas que administra el inventario del negocio, pero no permite comparar ni gestionar la información de los distribuidores. Esto consume tiempo, dificulta reconocer productos con descripciones parecidas y aumenta el riesgo de perder las condiciones acordadas o desconocer el estado de una entrega.

## Usuarios objetivo

### Usuario principal: administrador de un pequeño comercio

Propietarios o administradores de papelerías y otros comercios minoristas de Chía que compran grandes cantidades de productos a varios distribuidores. La administradora de la papelería Sol y Luna es el usuario de referencia inicial.

### Usuario secundario: distribuidor o proveedor

Distribuidores que atienden pequeños comercios en Chía y necesitan publicar sus ofertas, responder consultas, confirmar pedidos y comunicar el avance de las entregas.

## ¿Por qué una aplicación web?

Una aplicación web es adecuada para resolver este problema por las siguientes razones:

1. **Una hoja de cálculo no permite una colaboración comercial completa.** Puede almacenar precios, pero no permite que cada distribuidor gestione sus ofertas, responda consultas y actualice el estado de sus pedidos desde una cuenta con permisos propios.
2. **WhatsApp no organiza la información alrededor de una compra.** Las conversaciones quedan mezcladas con otros mensajes y no relacionan de manera estructurada cada producto, oferta, pedido y entrega.
3. **La plataforma de ventas existente no compara distribuidores.** Aunque permite registrar ventas e inventario, la administradora todavía debe revisar manualmente los precios, las presentaciones, las cantidades mínimas y los tiempos de entrega ofrecidos por diferentes proveedores.
4. **Una aplicación exclusivamente móvil limitaría el trabajo administrativo.** Una aplicación web puede utilizarse desde computadores, tabletas y teléfonos, lo que facilita revisar catálogos y comparar pedidos grandes en una pantalla amplia sin perder el acceso desde el mostrador.
5. **Los dos tipos de usuario necesitan consultar la misma información actualizada.** La web puede centralizar las ofertas, las conversaciones y el historial de cada pedido para que el comerciante y el distribuidor compartan el contexto de la negociación.

## Propuesta de solución

Disneco integrará tres funciones principales dentro de un mismo recorrido:

1. **Comparación:** el comerciante podrá comparar las ofertas de varios distribuidores considerando el precio, la presentación, la disponibilidad, la compra mínima, la forma de pago y el tiempo de entrega.
2. **Comunicación:** el comerciante y el distribuidor podrán conversar mediante un chat asociado a un producto, una oferta o un pedido específico.
3. **Seguimiento:** ambas partes podrán consultar el avance de un pedido desde su solicitud hasta la confirmación de la entrega.

El inventario completo, la facturación electrónica, los pagos reales, la lectura automática de facturas y los reportes avanzados de ganancias se consideran posibles ampliaciones futuras y no hacen parte del alcance inicial.

## Historias de usuario

- As a small business administrator, I want to compare offers from different distributors so that I can choose the most convenient price, quantity, and delivery conditions.
- As a stationery store administrator, I want to distinguish between similar product references and presentations so that I can order the correct items for my customers.
- As a small business administrator, I want to start a conversation linked to a specific product or offer so that the negotiation with the distributor remains organized.
- As a small business administrator, I want to track the status of each order so that I know which products are pending, in transit, or delivered.
- As a distributor, I want to update my offers and the status of an order so that my business customers receive current information without repeatedly contacting me.

## Roles del equipo

La distribución actual de responsabilidades es:

- **José Alejandro Melo:** coordinación del proyecto y documentación.
- **Catalina Vega Romero:** diseño de experiencia e interfaz de usuario y elaboración de wireframes.

Los integrantes colaborarán en la definición del producto, la revisión del código y la preparación de las entregas.

## AI Log

Durante la elaboración del planteamiento del problema y las historias de usuario se utilizó inteligencia artificial. A continuación se presenta la información proporcionada a la IA.

### Entrada 1 — Apuntes e instrucciones para el README

El siguiente fue el mensaje exacto empleado para solicitar apoyo en la redacción del planteamiento y las historias de usuario:

Este mensaje conserva la composición inicial del equipo. La sección "Roles del equipo" muestra sus integrantes actuales.

```text
ok, entiendo que para esta tarea se necesitan algunos datos, empezemos por el readme. Mis compañeros son Catalina Vega Romero,
Daniel Felipe Ortiz Corchuelo,
Thomas Andres Rincon Canon y mi persona.

Para las historias también usa mis apuntes, es sobre la dueña de una papelería de Chía llamada Sol y Luna, la información se recopiló un la clase de Desarrollo de Aplicaciones Web del profesor MIGUEL ALFONSO VARELA FONSECA.

Adicionalmente para el momento de hacer el html solo usa la información disponible en estas páginas:
[https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)
[https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)

Aquí mis apuntes de la clase:
Charla - Proyecto DW

No existe una plataforma general para registro de ventas, comparación de proveedores.
Los pagos puedes ser por transferencia por nequi, efectivo o parciales y reporte de ganancias de cada tipo de transferencia.


- Dinámica del cliente: saludo, ¿qué necesita?
- Horas pico: Estudiantes hacen bulto, al medio día o post 5pm,
- Como se lleva el registro de las ventas: plataforma gratuita para el registro de las ventas diarias, esto permite registrar productos e inventarios ¿Es automático? Se pueden ingresar todos los medios de pago. Si uno se equivoca se puede reversa la compra, sin embargo esto anula la compra y toca volver a registrar todos los items comprados de nuevo.
  - La plataforma no permite gestionar los productos de los proveedores, se pueden tener pedidos de 1500 productos con bachas de 50 de 4 proveedores diarios todos los regiros es manual

- Como saber cual producto es mejor?
  - Toca comparar proveedores manualmente lo que quita mucho
- Varios tipos de facturas
  - Electronica: De la DIAN, toca crear independientemente los productos y se deben crear los clientes. Ej. llega inmobiliaria y pide productos pero toca ponerlo en la inmobiliaria. Tedioso registrar/crear la factura con los productos detenidamente si es factura normal y por la captación de datos de la inmobiliaria.
  - Es dificil ser explicito con el tipo de cuaderno, pero no se específica el tipo de cuaderno.

¿Mecanismos para evitar fraude?
- Billete falso sería ya pérdida, es algo para lo que hay que capacitar al personal.

Proceso selección de proveedores
Plataforma existente registra ventas (de forma independiente) e inventario de produtos.

Ojalá, tomar la información de la factura e identificara el proveedor y comparara precios y proveedores. Como se hace el control del inventario

¿Como funciona el proceso de selección de proveedores, como se gerencia la cantidad de pedidos y artículos cobrados de forma diferenciada, e


Página que permita la comunicación, postulación y cooperación para el contacto con proveedores y compartir conocimientos entre locales (en este caso una papelería). Capacidad de comparar productos, precios, tiempos de entrega. Forma de realizar el pago el contraentrega. Uso de chat tipo WhatsApp

Incluir plataforma para registro de

Adicionalmente existen descuadres por sobre ganancia o falta de ganancia

Falta
```

### Entrada 2 — Explicación inicial del proyecto

````text
Con estas nuevas indicaciones, debemos ajustar el enfoque: las tres funciones centrales y demostrables serán el chat, la comparación y el seguimiento. El inventario, la facturación, los pagos y la lectura automática de facturas quedarían como expansiones futuras para no desbordar el proyecto.

# Propuesta de proyecto: ConectaNegocio

## 1. Concepto general

ConectaNegocio es una plataforma web que conecta pequeños comerciantes con proveedores y distribuidores para facilitar tres actividades principales:

1. Comparar productos y ofertas de diferentes proveedores.
2. Comunicarse directamente mediante un chat interno.
3. Hacer seguimiento a productos, pedidos y entregas.

La propuesta nace de una necesidad real expresada por la propietaria de una papelería de barrio. Actualmente debe consultar proveedores por separado, comparar precios manualmente, interpretar diferentes descripciones para productos similares y comunicarse mediante conversaciones dispersas. Después de realizar un pedido, tampoco cuenta con un lugar centralizado donde pueda consultar claramente su estado y las condiciones acordadas.

La plataforma busca reunir estas actividades en un solo espacio y conservar la información asociada a cada negociación, producto y entrega.

## 2. Usuario real y problema identificado

El usuario principal es el administrador de un pequeño comercio, inicialmente representado por la propietaria de una papelería de barrio.

Una papelería puede trabajar con varios proveedores y manejar cientos o miles de productos. Cuando necesita abastecerse, su administradora debe:

- Contactar proveedores individualmente.
- Preguntar por precios y disponibilidad.
- Comparar referencias y presentaciones.
- Revisar cantidades mínimas.
- Negociar formas de pago.
- Confirmar tiempos de entrega.
- Recordar qué se acordó en cada conversación.
- Preguntar repetidamente por el estado del pedido.
- Verificar qué productos llegaron y cuáles siguen pendientes.

Esta información suele quedar distribuida entre WhatsApp, llamadas, facturas, notas y plataformas independientes. Como consecuencia, el proceso consume tiempo, se presta para confusiones y dificulta tomar decisiones informadas.

El problema central se puede expresar así:

> Los administradores de pequeños comercios no cuentan con una plataforma centralizada para comparar ofertas de proveedores, comunicarse con ellos y hacer seguimiento a sus pedidos y entregas.

## 3. ¿Por qué una aplicación web?

El problema no se resuelve adecuadamente con una hoja de cálculo porque una hoja puede almacenar precios, pero no permite que diferentes proveedores actualicen sus ofertas, respondan mensajes y cambien el estado de una entrega desde sus propias cuentas.

Tampoco basta con WhatsApp, porque las conversaciones no están estructuradas alrededor de productos, comparaciones y pedidos. Además, la información puede perderse entre mensajes y no ofrece un sistema compartido de seguimiento.

Una aplicación exclusivamente móvil limitaría el acceso desde los computadores utilizados para administrar inventarios, revisar catálogos y analizar pedidos grandes.

Una aplicación web es apropiada porque:

- Puede utilizarse desde computadores, tabletas y teléfonos.
- Mantiene la información sincronizada.
- Permite cuentas con diferentes roles y permisos.
- Centraliza productos, ofertas, conversaciones y pedidos.
- Facilita comparar información en pantallas amplias.
- Permite que comerciantes y proveedores consulten la misma operación.
- Puede evolucionar gradualmente durante los tres cortes del curso.

## 4. Diferenciador

El proyecto no busca ser solamente un catálogo ni una tienda virtual.

Su diferenciador es la integración de tres capacidades dentro del mismo flujo comercial:

### Comparación contextual

El comerciante no compara únicamente precios. Puede revisar simultáneamente:

- Proveedor.
- Marca y referencia.
- Precio unitario.
- Presentación.
- Tamaño o especificaciones.
- Cantidad disponible.
- Compra mínima.
- Distancia.
- Costo de envío.
- Tiempo estimado de entrega.
- Forma de pago.

### Chat asociado al proceso comercial

La conversación no queda aislada. El chat puede estar relacionado con un producto, una oferta o un pedido específico. Así, las dos partes saben exactamente qué se está negociando.

### Trazabilidad

Una vez elegido el proveedor, el comerciante puede seguir el pedido desde su creación hasta la entrega y consultar qué productos están confirmados, preparados, enviados o entregados.

La propuesta de valor puede resumirse así:

> Comparar, conversar y hacer seguimiento sin cambiar de plataforma.

## 5. Roles y permisos

La aplicación tendrá como mínimo dos roles.

### Administrador de negocio o comerciante

Podrá:

- Consultar productos.
- Buscar proveedores.
- Comparar ofertas.
- Iniciar conversaciones.
- Solicitar cotizaciones.
- Crear pedidos.
- Consultar el estado de sus pedidos.
- Confirmar una entrega.
- Consultar el historial de cambios.

No podrá modificar los productos, precios o estados internos de otros proveedores.

### Proveedor o distribuidor

Podrá:

- Crear y administrar sus productos.
- Registrar precios y disponibilidad.
- Responder conversaciones.
- Recibir solicitudes.
- Confirmar pedidos.
- Actualizar el estado de preparación y entrega.
- Consultar los pedidos relacionados con su negocio.

No podrá modificar información privada de otros proveedores ni confirmar la recepción en nombre del comerciante.

### Administrador de la plataforma

Este tercer rol es opcional. Podría moderar usuarios, revisar reportes y desactivar contenido, pero los dos roles obligatorios serán comerciante y proveedor.

## 6. Las tres funciones centrales

### Función 1: comparación de productos

El comerciante podrá buscar un producto, seleccionar distintas ofertas y compararlas.

Ejemplo: al buscar “cuaderno cuadriculado de 100 hojas”, el sistema podría mostrar:

| Proveedor | Marca | Precio | Compra mínima | Disponibilidad | Entrega | Pago |
|---|---|---:|---:|---:|---|---|
| Distribuidor A | Norma | $8.000 | 10 | 200 | 1 día | Contraentrega |
| Distribuidor B | Scribe | $7.500 | 50 | 500 | 3 días | Transferencia |
| Distribuidor C | Norma | $8.300 | 5 | 40 | Mismo día | Efectivo o Nequi |

El comerciante podrá filtrar y ordenar por:

- Precio.
- Distancia.
- Disponibilidad.
- Tiempo de entrega.
- Cantidad mínima.
- Proveedor.

Cada producto tendrá una página dinámica con su información y las ofertas disponibles.

#### Flujo demostrable

1. El comerciante inicia sesión.
2. Busca un producto.
3. abre su información.
4. Selecciona dos o más ofertas.
5. Consulta la comparación.
6. Elige un proveedor.
7. Inicia una conversación o una solicitud de pedido.

### Función 2: chat entre comerciante y proveedor

La plataforma tendrá un chat interno para que las partes puedan conversar sobre productos y pedidos.

Cada conversación podrá indicar:

- Participantes.
- Producto u oferta relacionada.
- Pedido relacionado, si existe.
- Fecha y hora de los mensajes.
- Estado de lectura.
- Historial de la conversación.

Desde la comparación, el comerciante podrá iniciar un chat con un mensaje contextual, por ejemplo:

> Hola, estoy interesado en 50 unidades del cuaderno Norma de 100 hojas. ¿Puede confirmar disponibilidad y entrega para el viernes?

El proveedor podrá responder y, después del acuerdo, el comerciante podrá crear el pedido sin perder el contexto de la conversación.

#### Flujo demostrable

1. El comerciante encuentra una oferta.
2. Inicia una conversación con el proveedor.
3. Envía una consulta.
4. El proveedor entra con su propia cuenta.
5. Responde el mensaje.
6. Las dos partes visualizan el historial.
7. La negociación termina con la creación de un pedido.

Para que sea un verdadero diferenciador, el producto final debería tener un chat interno y no depender exclusivamente de un enlace externo a WhatsApp.

### Función 3: seguimiento de productos, pedidos y entregas

El seguimiento permitirá consultar el avance completo de una compra.

Un pedido podría atravesar estos estados:

1. Solicitado.
2. Confirmado por el proveedor.
3. En preparación.
4. Enviado.
5. En camino.
6. Entregado.
7. Recibido por el comerciante.

También existirían estados excepcionales:

- Cancelado.
- Retrasado.
- Entrega parcial.

Cada actualización debe guardar:

- Estado anterior.
- Estado nuevo.
- Fecha y hora.
- Usuario responsable.
- Comentario opcional.

El seguimiento debe mostrar tanto el estado general del pedido como el de sus productos. Esto es importante porque una entrega puede ser parcial.

Ejemplo:

| Producto | Solicitado | Enviado | Recibido | Estado |
|---|---:|---:|---:|---|
| Cuadernos | 50 | 50 | 50 | Completo |
| Marcadores | 20 | 20 | 15 | Entrega parcial |
| Carpetas | 30 | 0 | 0 | Pendiente |

#### Flujo demostrable

1. El comerciante crea el pedido.
2. El proveedor lo confirma.
3. El proveedor cambia el estado a “en preparación”.
4. Posteriormente lo marca como “enviado”.
5. El comerciante consulta la línea de tiempo.
6. El proveedor registra la entrega.
7. El comerciante confirma los productos recibidos.
8. El sistema conserva el historial completo.

## 7. Relación entre las funciones

Las tres funciones forman un único recorrido:

```text
Buscar producto
      ↓
Comparar proveedores
      ↓
Conversar y negociar
      ↓
Crear pedido
      ↓
Seguir preparación y entrega
      ↓
Confirmar recepción
```

Esto es importante para el Demo Day, porque permitirá demostrar las tres características de principio a fin sin presentar módulos desconectados.

## 8. Pantallas necesarias

### Pantallas públicas

- Página de inicio.
- Descripción de la plataforma.
- Inicio de sesión.
- Registro con selección de rol.
- Información del equipo.

### Pantallas del comerciante

- Panel principal.
- Buscador y catálogo.
- Detalle dinámico de producto.
- Comparador de ofertas.
- Lista de proveedores.
- Perfil del proveedor.
- Bandeja de conversaciones.
- Chat.
- Creación de pedido.
- Lista de pedidos.
- Detalle y seguimiento del pedido.
- Perfil del comercio.

### Pantallas del proveedor

- Panel principal.
- Administración del catálogo.
- Formulario para crear o editar productos.
- Pedidos recibidos.
- Detalle del pedido.
- Actualización de estados.
- Bandeja de conversaciones.
- Chat.
- Perfil del proveedor.

### Pantallas opcionales

- Notificaciones.
- Calificaciones.
- Administración de usuarios.
- Reportes básicos.

Los wireframes de Figma de M1 deben incluir todas las pantallas previstas, aunque algunas funciones todavía no estén implementadas.

## 9. Información principal del sistema

### Usuario

- Nombre.
- Correo.
- Contraseña protegida.
- Rol.
- Estado de la cuenta.

### Negocio

- Nombre.
- Tipo de negocio.
- Dirección.
- Ciudad.
- Teléfono.
- Propietario.

### Proveedor

- Nombre comercial.
- Ubicación.
- Cobertura.
- Métodos de pago.
- Tiempo promedio de entrega.

### Producto

- Nombre.
- Categoría.
- Marca.
- Referencia.
- Descripción.
- Tamaño o presentación.
- Imagen.

### Oferta

- Producto.
- Proveedor.
- Precio.
- Cantidad disponible.
- Compra mínima.
- Tiempo de entrega.
- Forma de pago.

### Conversación y mensaje

- Comerciante.
- Proveedor.
- Producto o pedido relacionado.
- Contenido.
- Fecha.
- Estado de lectura.

### Pedido

- Comerciante.
- Proveedor.
- Productos.
- Cantidades.
- Precios acordados.
- Total.
- Estado.
- Dirección de entrega.
- Fechas de creación y entrega estimada.

### Historial de seguimiento

- Pedido.
- Estado anterior.
- Estado nuevo.
- Usuario responsable.
- Fecha.
- Observación.

## 10. Desarrollo por hitos

### M1 — Planteamiento y prototipo

Para la semana 5 se debe entregar:

- Descripción del problema real.
- Identificación de la propietaria de la papelería como usuario de referencia.
- Justificación de la aplicación web.
- Wireframes en Figma de todas las pantallas.
- Al menos una pantalla anotada.
- Prototipo estático navegable.
- HTML semántico.
- CSS y JavaScript básico.
- Publicación en GitHub Pages.
- Historial real de contribuciones de varios integrantes.

En este hito no es necesario que el chat y el seguimiento funcionen con datos reales. Se puede simular el recorrido con pantallas enlazadas y datos estáticos.

### M2 — Frontend en React

Para la semana 10 se construirá:

- Interfaz funcional con datos simulados.
- Tres o más rutas.
- Ruta dinámica, por ejemplo `/products/:productId`.
- Ruta protegida para el panel y los pedidos.
- Redirección si el usuario no está autenticado.
- Componentes pequeños, con responsabilidades claras.
- Ningún componente de más de 80 líneas.
- Hook personalizado.

Un posible hook sería `useOrderTracking`, encargado de consultar o simular cambios en el estado de un pedido. El equipo tendrá que explicar sus dependencias y cuándo se ejecuta la limpieza del efecto.

La aplicación se publicará en GitHub Pages.

### M3 — Aplicación full-stack

Para la semana 15 se incorporará:

- React en el frontend.
- Express en la API.
- MongoDB Atlas.
- Autenticación con JWT.
- Roles de comerciante y proveedor.
- Permisos verificados en el backend.
- CRUD real de productos, ofertas, mensajes y pedidos.
- Frontend y API desplegados.
- Protección contra XSS e inyección NoSQL.
- Helmet habilitado.
- Eliminación de los datos simulados.

El backend debe impedir, por ejemplo, que un comerciante modifique el catálogo de un proveedor o cambie unilateralmente un estado reservado para el proveedor.

## 11. Demo Day

La demostración de cinco minutos puede contar una sola historia:

1. Un proveedor inicia sesión y publica una oferta.
2. Un comerciante busca el producto.
3. Compara la oferta con otras alternativas.
4. Abre un chat con el proveedor.
5. Confirma las condiciones y crea el pedido.
6. El proveedor actualiza la preparación y el envío.
7. El comerciante consulta el seguimiento.
8. Finalmente, confirma la entrega.

De esta forma se demuestran las tres funciones principales sin recurrir a explicaciones del tipo “esta parte funcionaría en el futuro”.

Durante la explicación de arquitectura, el equipo mostrará:

- Árbol de componentes de React.
- Rutas públicas y protegidas.
- Diseño de la API.
- Colecciones y relaciones de MongoDB.
- Flujo de autenticación con JWT.
- Permisos de cada rol.

## 12. Funciones fuera del alcance inicial

Las siguientes ideas son valiosas, pero no deben competir con las tres funciones principales:

- Punto de venta completo.
- Facturación electrónica con la DIAN.
- Pagos reales.
- Control contable.
- Detección de billetes falsos.
- Reconocimiento automático de facturas.
- Predicción de inventario.
- Reportes avanzados de ganancias.
- Integración directa con Nequi.
- Comunidad o foro completo.
- Aplicación móvil nativa.

Pueden mencionarse como evolución futura, pero no deberían implementarse antes de que comparación, chat y seguimiento funcionen de extremo a extremo.

## 13. Criterio para tomar decisiones

Antes de agregar una función, el equipo debe preguntarse:

> ¿Esta función mejora directamente la comparación, la comunicación o el seguimiento?

Si la respuesta es no, debe quedar en la lista de futuras versiones.

## 14. Resumen ejecutivo

ConectaNegocio será una plataforma web para pequeños comercios y proveedores. Resolverá un problema real observado en una papelería: la dificultad de comparar ofertas, mantener conversaciones comerciales organizadas y conocer el estado de los pedidos.

La aplicación tendrá dos roles principales: comerciante y proveedor. El comerciante podrá comparar productos y ofertas, conversar con proveedores y hacer seguimiento a sus compras. El proveedor podrá administrar sus ofertas, responder mensajes y actualizar el estado de las entregas.

Su principal diferenciador será conectar las tres actividades dentro de un solo flujo: comparar, conversar y rastrear. El proyecto crecerá gradualmente desde un prototipo estático hasta una aplicación full-stack con React, Express, MongoDB y autenticación JWT.
````

### Entrada 3 — Nombre del proyecto

```text
ya te dejo mi proyecto, sin embargo quiero que se llame "Disneco" (que la idea es que sea como una combinación de las palabras de comunicación entre distribuidores y negocios)
```

### Resultado generado y cambios realizados

La inteligencia artificial ayudó a organizar los apuntes en un problema específico, identificar los dos tipos de usuario, formular la justificación de la aplicación web y redactar las historias de usuario en el formato solicitado. El equipo cambió el nombre preliminar del proyecto a **Disneco** y delimitó la primera versión a comparación, comunicación y seguimiento.

### Razón de los cambios

Los apuntes incluyen necesidades adicionales como inventario, facturación, pagos y control de ganancias. Estas funciones se dejaron fuera del alcance inicial para construir un proyecto viable durante el semestre y concentrarse en el problema que la plataforma de ventas actual no resuelve: la relación entre el comercio y sus distribuidores. El equipo revisó la redacción para comprobar que representa correctamente la información recopilada en clase.
