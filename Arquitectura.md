# Arquitectura

El sistema Tienda_Lupita se basa en una arquitectura de 3 capas siguiendo el patrón MVC (Model-View-Controller):

1. **Capa de Modelo:** 
   - Gestiona la lógica de datos.
   - Utiliza clases Java para representar clientes y productos.

2. **Capa de Controlador:** 
   - Implementada con Servlets de Jakarta EE.
   - Gestiona la interacción entre el usuario y la lógica del sistema.

3. **Capa de Vista:** 
   - Páginas JSP que presentan los datos al usuario.
   - Utiliza HTML y CSS para una interfaz amigable.

**Herramientas utilizadas:**
- Servidor: GlassFish.
- Lenguaje: Java 17.
- Framework: Jakarta EE 10.
