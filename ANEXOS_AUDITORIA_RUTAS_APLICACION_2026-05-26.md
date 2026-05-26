# Anexos de auditoría de la aplicación

Documento elaborado como complemento del archivo `AUDITORIA_RUTAS_APLICACION_2026-05-25 (1).pdf`, con base en las evidencias ubicadas en la carpeta `Anexos`.

## Índice de anexos

| Anexo | Evidencia | Hallazgo |
| --- | --- | --- |
| 1 | [Anexos/1.png](Anexos/1.png) | El inicio de sesión no es responsive. |
| 2 | [Anexos/2.png](Anexos/2.png) | Existen referencias repetidas al apartado de tablero. |
| 3 | [Anexos/3.png](Anexos/3.png) | Las rutas o instancias están nombradas en español y deberían estar en inglés. |
| 4 | [Anexos/4.png](Anexos/4.png) | El botón Swagger redirige a una pantalla de error. |
| 5 | [Anexos/5.png](Anexos/5.png) | Al seleccionar consulta se marca también procesos como si ambos apartados estuvieran abiertos. |
| 6 | [Anexos/6.png](Anexos/6.png) | La fecha se sale del recuadro. |
| 7 | [Anexos/7.png](Anexos/7.png) | El texto se desborda de los recuadros y botones. |
| 8 | [Anexos/8.png](Anexos/8.png) | Se permite modificar el rol de un usuario inactivo. |
| 9 | [Anexos/9.png](Anexos/9.png) | El texto se sale del recuadro. |
| 10 | [Anexos/10.png](Anexos/10.png) | No permite crear un nuevo cliente y el cursor queda cargando indefinidamente. |
| 11 | [Anexos/11.png](Anexos/11.png) | Al crear un usuario exige asignar rol, pero al asignarlo aparece un error. |
| 12 | [Anexos/12.png](Anexos/12.png) | Aparece la opción tarjeta de identidad en una plataforma orientada a abogados. |
| 13 | [Anexos/13.png](Anexos/13.png) | Permite agregar y consultar, pero no eliminar registros. |
| 14 | [Anexos/14.png](Anexos/14.png) | No carga el botón para crear proceso y el cursor queda cargando indefinidamente. |

## Detalle de anexos

### Anexo 1. Inicio de sesión no responsive

![Anexo 1 - Inicio de sesión no responsive](Anexos/1.png)

**Hallazgo:** La interfaz de inicio de sesión no se adapta correctamente al tamaño de pantalla.

**Impacto:** Afecta la usabilidad en dispositivos con resoluciones pequeñas o diferentes proporciones de pantalla, dificultando el acceso inicial a la aplicación.

**Recomendación:** Ajustar el diseño del login con reglas responsive, validando su comportamiento en escritorio, tablet y móvil.

### Anexo 2. Referencias repetidas al apartado de tablero

![Anexo 2 - Referencias repetidas al tablero](Anexos/2.png)

**Hallazgo:** Se evidencian tres referencias al apartado de tablero.

**Impacto:** La repetición puede generar confusión en la navegación y afectar la claridad de la arquitectura de información.

**Recomendación:** Revisar el menú, las rutas y los accesos relacionados con tablero para conservar una única referencia funcional y consistente.

### Anexo 3. Rutas nombradas en español

![Anexo 3 - Rutas nombradas en español](Anexos/3.png)

**Hallazgo:** Algunas rutas o instancias están nombradas en español. Por ejemplo, `/inicio` debería manejarse como `/home`.

**Impacto:** Se pierde consistencia técnica si el estándar de rutas de la aplicación está definido en inglés.

**Recomendación:** Homologar la nomenclatura de rutas e instancias en inglés, manteniendo consistencia en frontend, backend y documentación técnica.

### Anexo 4. Error al acceder a Swagger

![Anexo 4 - Error en botón Swagger](Anexos/4.png)

**Hallazgo:** Existe un botón llamado Swagger, pero al seleccionarlo se muestra una pantalla de error.

**Impacto:** Impide acceder a la documentación o pruebas de la API desde la interfaz.

**Recomendación:** Validar la ruta configurada para Swagger, el estado del servicio y los permisos requeridos para su acceso.

### Anexo 5. Selección simultánea de apartados

![Anexo 5 - Consulta y procesos seleccionados simultáneamente](Anexos/5.png)

**Hallazgo:** Al seleccionar consulta se resalta también procesos, como si ambos apartados estuvieran abiertos al mismo tiempo.

**Impacto:** La interfaz no comunica con claridad en qué módulo se encuentra el usuario.

**Recomendación:** Corregir el estado activo del menú para que solo se marque el apartado correspondiente a la ruta actual.

### Anexo 6. Fecha fuera del recuadro

![Anexo 6 - Fecha fuera del recuadro](Anexos/6.png)

**Hallazgo:** La fecha se desborda del contenedor asignado.

**Impacto:** Afecta la presentación visual y puede dificultar la lectura del dato.

**Recomendación:** Ajustar el ancho del contenedor, el formato de fecha o el comportamiento responsive del campo.

### Anexo 7. Texto desbordado en recuadros y botones

![Anexo 7 - Texto desbordado en recuadros y botones](Anexos/7.png)

**Hallazgo:** El texto se sale de los recuadros y de algunos botones.

**Impacto:** Reduce la legibilidad de la interfaz y genera una percepción de baja calidad visual.

**Recomendación:** Revisar tamaños de fuente, espaciados, ancho mínimo de botones y reglas de ajuste de texto.

### Anexo 8. Modificación de rol en usuario inactivo

![Anexo 8 - Modificación de rol en usuario inactivo](Anexos/8.png)

**Hallazgo:** Se permite modificar el rol de un usuario inactivo.

**Impacto:** Puede representar una inconsistencia funcional o de seguridad, ya que un usuario inactivo no debería recibir cambios operativos sin una validación previa.

**Recomendación:** Definir y aplicar una regla de negocio para bloquear la modificación de roles en usuarios inactivos, o exigir primero la reactivación del usuario.

### Anexo 9. Texto fuera del recuadro

![Anexo 9 - Texto fuera del recuadro](Anexos/9.png)

**Hallazgo:** La letra se sale del recuadro correspondiente.

**Impacto:** La información queda mal presentada y puede perderse parcialmente en ciertas resoluciones.

**Recomendación:** Ajustar los estilos del componente para permitir salto de línea, truncamiento controlado o mayor espacio disponible.

### Anexo 10. Error al crear nuevo cliente

![Anexo 10 - Error al crear nuevo cliente](Anexos/10.png)

**Hallazgo:** La aplicación no permite crear un nuevo cliente y el cursor queda cargando indefinidamente.

**Impacto:** Bloquea una funcionalidad principal del sistema y no informa al usuario sobre la causa del fallo.

**Recomendación:** Revisar la petición de creación de cliente, la respuesta del servidor, el manejo de errores y el cierre del estado de carga.

### Anexo 11. Error al asignar rol en creación de usuario

![Anexo 11 - Error al asignar rol en creación de usuario](Anexos/11.png)

**Hallazgo:** Al crear un usuario, el sistema exige asignar un rol; sin embargo, al seleccionar o asignar el rol aparece un error y posteriormente no permite completar la creación.

**Impacto:** Impide registrar nuevos usuarios y deja el flujo en un estado inconsistente.

**Recomendación:** Validar el catálogo de roles, la integración con el formulario de creación de usuario y el manejo de errores después del intento fallido.

### Anexo 12. Tipo de documento no coherente con la plataforma

![Anexo 12 - Tarjeta de identidad en plataforma para abogados](Anexos/12.png)

**Hallazgo:** Aparece la opción tarjeta de identidad dentro de una plataforma orientada a abogados.

**Impacto:** Puede generar dudas sobre la pertinencia de los datos solicitados y la segmentación de usuarios esperada.

**Recomendación:** Validar si la opción tarjeta de identidad es necesaria para el alcance funcional del sistema. Si no corresponde, retirarla o limitarla según el tipo de usuario.

### Anexo 13. No permite eliminar registros

![Anexo 13 - No permite eliminar registros](Anexos/13.png)

**Hallazgo:** La aplicación permite agregar y consultar registros, pero no permite eliminarlos.

**Impacto:** Limita la administración de información y puede obligar a conservar datos erróneos o innecesarios.

**Recomendación:** Revisar permisos, endpoint de eliminación, validaciones de dependencia y mensajes de error asociados a la acción de eliminar.

### Anexo 14. Error al crear proceso

![Anexo 14 - Error al crear proceso](Anexos/14.png)

**Hallazgo:** No carga el botón o flujo de creación de proceso, y el cursor queda cargando indefinidamente.

**Impacto:** Bloquea la creación de nuevos procesos, una funcionalidad central para la operación de la plataforma.

**Recomendación:** Validar la carga del componente, la petición asociada, los permisos del usuario y el manejo del estado de carga cuando ocurre un error.
