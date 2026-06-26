```
Caso 16.1: Venta de Entradas – Fila Virtual para Conciertos Masivos
1. CAPA DE INTERFAZ DE USUARIO (UI)
Acción concreta: El usuario presiona el botón "Ingresar a la fila virtual".
Datos enviados:
id_usuario = 125
id_evento = 10
fecha_hora_ingreso = 23/06/2026 16:00
2. CAPA DE LÓGICA Y VALIDACIÓN (BACKEND)
Datos recibidos:
id_usuario
id_evento
fecha_hora_ingreso
Validaciones requeridas:
Validación 1: Verificar que el usuario no esté ya registrado en la fila.
Validación 2: Verificar que el evento siga disponible.
Procesamiento matemático/lógico:
Obtener el último número de fila.
Asignar siguiente número de fila.
Generar token único de acceso.
Calcular vencimiento = fecha actual + 10 minutos.
3. CAPA DE PERSISTENCIA (BASE DE DATOS)
Consulta previa (lectura):
Buscar último número de fila asignado para el evento.
Operación de escritura:
Tabla: fila_virtual
Campos modificados:
id_usuario = 125
id_evento = 10
numero_fila = 358
token = "ABCD1234"
fecha_vencimiento = "23/06/2026 16:10"
4. RETORNO Y VISUALIZACIÓN (FEEDBACK)
Respuesta técnica:
{
  "estado":"ok",
  "numero_fila":358,
  "token":"ABCD1234"
}
Actualización visual en pantalla:
Se muestra el número de fila asignado.
Aparece contador regresivo de 10 minutos.
Se habilita el acceso a la compra cuando llegue su turno.
```

