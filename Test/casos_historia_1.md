# Casos de Prueba - Historia de Usuario 1
## Registrar Pokémon

---

## TC-001

### Título
Registro exitoso de Pokémon

### Objetivo
Validar que el sistema permita registrar un Pokémon con datos válidos.

### Precondiciones
- La aplicación está en ejecución.
- El usuario se encuentra en el formulario de registro.

### Datos de prueba
- Nombre: Pikachu
- Tipo: Eléctrico
- Nivel: 25
- Imagen: https://ejemplo.com/pikachu.png

### Pasos
1. Abrir el formulario de registro.
2. Ingresar todos los datos válidos.
3. Presionar el botón **Guardar**.

### Resultado esperado
El sistema registra correctamente el Pokémon y muestra un mensaje de confirmación.

### Resultado obtenido
Pendiente.

### Estado
Pendiente.

### Notas / Evidencias
Pendiente.

---

## TC-002

### Título
Registro con campos obligatorios vacíos

### Objetivo
Validar que el sistema no permita registrar un Pokémon cuando faltan datos obligatorios.

### Precondiciones
El usuario se encuentra en el formulario de registro.

### Datos de prueba
- Nombre: vacío
- Tipo: Eléctrico
- Nivel: 25

### Pasos
1. Abrir el formulario.
2. Dejar vacío el campo Nombre.
3. Presionar **Guardar**.

### Resultado esperado
El sistema muestra un mensaje indicando que el nombre es obligatorio y no guarda el registro.

### Resultado obtenido
Pendiente.

### Estado
Pendiente.

### Notas / Evidencias
Pendiente.
