
# KD‑Electronics – CRUD de Productos (NetBeans + Maven + H2)

Sistema de gestión de inventario para **KD‑Electronics** con un módulo **CRUD** de productos.
Incluye **soft delete** (no se elimina físicamente), validaciones de negocio y una **UI de consola** para pruebas.

## 🧱 Arquitectura del proyecto

Paquetes principales (modelo–DAO–servicio–util–app):

```
com.kdelectronics.inventory
├─ app
│  └─ Main.java              # Menú de consola para probar el CRUD
├─ dao
│  ├─ ProductDAO.java        # Interfaz del DAO
│  └─ ProductDAOImpl.java    # Implementación JDBC (H2)
├─ model
│  └─ Product.java           # Entidad de dominio
├─ service
│  └─ ProductService.java    # Reglas de negocio y validaciones
└─ util
   ├─ DatabaseUtil.java      # Conexión a la BD
   └─ SchemaInitializer.java # Creación del esquema/tabla
```

## 🛠️ Requisitos

- **NetBeans** (o Eclipse) con soporte Maven.
- **Java 17** (o versión compatible declarada en `pom.xml`).
- Dependencia **H2** ya definida en `pom.xml`.

> La base de datos H2 se crea en **`./data/kd-electronics.mv.db`** dentro del proyecto.

## 🚀 Cómo ejecutar en NetBeans

1. **Abrir el proyecto**: `File → Open Project` y selecciona la carpeta del proyecto Maven.
2. **Compilar**: `Run → Build Project` (o botón martillo).
3. **Ejecutar**: `Run → Run Project` (botón verde). Selecciona `com.kdelectronics.inventory.app.Main` si NetBeans lo solicita.
4. En la consola integrada verás el menú:

```
1) Crear producto (CREATE)
2) Leer por código (READ)
3) Actualizar (UPDATE)
4) Eliminar lógico (DELETE)
5) Listar activos
0) Salir
```

### Alternativa por CLI (opcional)
Si prefieres línea de comandos desde la raíz del proyecto:

```bash
mvn -q exec:java -Dexec.mainClass=com.kdelectronics.inventory.app.Main
```

## 📦 Esquema y reglas de negocio

**Tabla `productos`** (H2):
- `codigo_producto` (PK, `VARCHAR(64)`) – **no se actualiza**.
- `nombre`, `descripcion`, `categoria`.
- `precio_base` (`DECIMAL`) **> 0**.
- `precio_venta` (`DECIMAL`) **≥ precio_base**.
- `cantidad_disp` (`INT`) **≥ 0**.
- `activo` (`BOOLEAN`) – para **soft delete**.

**Validaciones en `ProductService`:**
- Código, nombre y categoría **obligatorios**.
- Reglas de precios y cantidad.
- Unicidad de `codigo_producto` en **create**.

## 🧪 Casos de prueba rápidos

1. **Create**: `codigo=TV-001`, `precio_base=1000`, `precio_venta=1200`, `cantidad=10`, `categoria=Televisores` → _Producto creado_.
2. **Read**: `TV-001` → muestra el detalle.
3. **Update**: cambia nombre y `precio_venta=1300` (el **código no cambia**) → _Producto actualizado_.
4. **Delete (soft)**: `TV-001` → _Producto marcado como inactivo_.
5. **Listar activos**: si `TV-001` es el único y está inactivo, la lista debe salir vacía.
6. **Errores esperados**: `precio_venta < precio_base` o `cantidad < 0` → mensaje de validación.

## 🧩 Estructura esperada del repositorio

```
.
├─ src/main/java/com/kdelectronics/inventory/...
├─ data/                      # Creada automáticamente por H2 al ejecutar
├─ pom.xml
├─ README.md                  # Este archivo
└─ KD-Electronics_CRUD_Portada_Enlace.docx   # Documento para el taller
```

## 🔧 Solución de problemas

- **No se crea el archivo H2**: ejecuta el proyecto desde la carpeta del proyecto (permisos de escritura). NetBeans normalmente ubica el working dir en la raíz.
- **Formato numérico inválido**: usa números con punto decimal (ej.: `1200.00`).
- **"El código ya existe"**: usa otro `codigo_producto` o actualiza/elimina lógico el existente.
- **Error de versión Java**: ajusta `<maven.compiler.source/target>` en `pom.xml` a tu JDK o usa NetBeans con JDK 17.

## 🖼️ Capturas para el informe (Word)

Incluye en el documento:
- Explorador del proyecto (paquetes y clases).
- Código completo de: `Product.java`, `ProductDAO.java`, `ProductDAOImpl.java`, `ProductService.java`, `DatabaseUtil.java`, `SchemaInitializer.java`, `Main.java`.
- Ejecución en consola mostrando: crear, leer por código, actualizar (sin cambiar el código), eliminar lógico y listar activos.
- `pom.xml` (dependencias y plugins).

## 📄 Licencia
Proyecto académico para fines de aprendizaje.

## 👤 Autor
- **JOSE DARIO GARCIA PEREZ**

