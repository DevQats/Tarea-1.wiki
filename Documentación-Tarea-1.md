# Requerimientos

# HU1: CRUD de productos  
**Como emprendedor**  
Quiero poder gestionar mis productos  
Para actualizar la información de mi negocio.  

### Validación  
- Realización de CRUD de productos con validaciones.  
- Creación de nuevo producto involucra campos ‘Nombre’, ‘Descripción', ‘Cantidad’, ‘Precio’ y ‘Categoría’.  

### Verificación  
- Se crearán identificadores autogenerados llamados SKU.  
- CRUD realizado a instancia SQLite.  
- Verificación de campos de producto:  

| **Campo**      | **Validaciones**                             |  
|----------------|----------------------------------------------|  
| Nombre         | No puede contener caracteres especiales      |  
| Descripción    | No puede contener caracteres especiales      |  
| Cantidad       | Solo números enteros no negativos.           |  
| Precio         | Solo números enteros no negativos.           |  
| Categoría      | Solo caracteres alfabéticos.                 |  

---

# HU2: Actualizar stock  
**Como emprendedor**  
Quiero actualizar el stock  
Para mantener un control de la cantidad de inventario.  

### Validación  
- Se podrá actualizar tanto vendiendo como también ingresando productos.  

### Verificación  
- **Al vender**:  
  - Debe existir al menos una unidad del producto.  
  - No se puede vender más cantidad de la existente en stock.  
- **Al recibir**:  
  - La cantidad a recibir debe ser mayor a uno.  

---

# HU3: Filtrado de productos  
**Como emprendedor**  
Quiero buscar/filtrar productos  
Para encontrar rápidamente mis productos.  

### Validación  
- Se podrá buscar productos entre las opciones Nombre, Descripción o Categoría.  

### Verificación  
- Al filtrar, se deberá elegir una de las opciones.  
- Se ingresará un texto, y el programa buscará coincidencias parciales en el campo seleccionado.  

---

# HU4: Generación de reporte  
**Como emprendedor**  
Quiero generar reportes  
Para tomar decisiones de inventario y finanzas.  

### Validación  
- Reporte con tres secciones:  
  1. Cantidad total de productos en inventario.  
  2. Valor total del inventario (suma de precios * cantidades).  
  3. Lista de productos sin stock (cantidad = 0).  

### Verificación  
- Mostrar suma total de cantidades de productos.  
- Mostrar suma del valor total (precio * cantidad por producto).  
- Listar productos con cantidad 0.  

---

# HU5: Creación de usuario 
**Como emprendedor**  
Quiero registrar a mis empleados 
Para que colaboren en la gestión de inventario 

### Validación  
- Al crear un usuario, solicitará y validará el nombre y contraseña para enforzar el sentido de estas.

### Verificación  
- Si el nombre o la contraseña no son válidos, volverá a solcitarlos.

---

# HU6: Ingreso a sistema  
**Como emprendedor**  
Quiero que solo accedan otros usuarios autorizados  
Para proteger la integridad de los datos.  

### Validación  
- Al iniciar el sistema, lo primero que solicita es usuario y contraseña.  

### Verificación  
- Al ingresar usuario o contraseña inválido, el sistema debe cerrarse.  
