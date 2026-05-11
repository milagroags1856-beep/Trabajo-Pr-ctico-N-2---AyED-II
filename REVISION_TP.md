# Revisión del Trabajo Práctico - Sistema Educativo

## ✅ Requisitos Cumplidos

### 1. Clase Base `Persona`
- ✅ Atributos: `nombre`, `apellido`, `edad`, `documento` (todos privados)
- ✅ Constructor parametrizado que inicializa todos los atributos
- ✅ Constructor sin parámetros (vacío)
- ✅ Getters: `getNombre()`, `getApellido()`, `getDocumento()`, `getEdad()`
- ✅ Setters con validaciones:
  - Nombre y Apellido: no vacíos
  - Edad: mayor a 16 años
  - Documento: sin validación pero presente
- ✅ Método `toString()`: muestra información legible
- ✅ Método `equals()`: compara por documento
- ✅ Método `hashCode()`: basado en documento

### 2. Clase `Estudiante`
- ✅ Hereda de `Persona`
- ✅ Elimina atributos redundantes (nombre, apellido, edad)
- ✅ Constructor usa `super()` correctamente
- ✅ Atributos específicos: `carrera`, `promedio`, `materias`
- ✅ Getters y setters
- ✅ Método `agregarMateria()`
- ✅ Método `calcularPromedio()`
- ✅ Método `toString()` con `super.toString()`

### 3. Clase `Profesor`
- ✅ Hereda de `Persona`
- ✅ Constructor usa `super()` correctamente
- ✅ Atributos específicos: `especialidad`, `añosExperiencia`, `materiasAsignadas`
- ✅ Getters y setters
- ✅ Método `asignarMateria(Materia materia)`
- ✅ Método `toString()` con `super.toString()`

### 4. Clase `Personal`
- ✅ Hereda de `Persona`
- ✅ Constructor usa `super()` correctamente
- ✅ Atributos específicos: `departamento`, `puesto`, `fechaIngreso`
- ✅ Getters y setters
- ✅ Método `toString()` con `super.toString()` y getters

### 5. Clase `Materia`
- ✅ Atributo `profesor` de tipo `Profesor`
- ✅ Getter y setter para `profesor`
- ✅ Método `toString()` con manejo de profesor nulo
- ✅ Método `equals()`: compara por código
- ✅ Método `hashCode()`: basado en código

---

## ❌ Requisitos Pendientes

**ACTUALIZACIÓN:** Todos los requisitos han sido completados. Se agregaron `equals()` y `hashCode()` en:
- ✅ **Profesor**: Compara por documento
- ✅ **Personal**: Compara por documento
- ✅ **Estudiante**: Compara por documento

---

## 📋 Resumen

| Requisito | Estado | Detalles |
|-----------|--------|----------|
| Clase Persona | ✅ Completo | Todos los atributos, métodos y validaciones |
| Herencia Estudiante | ✅ Completo | Herencia correcta, uso de super() |
| Herencia Profesor | ✅ Completo | Herencia correcta, método asignarMateria() |
| Herencia Personal | ✅ Completo | Herencia correcta |
| Referencia Profesor en Materia | ✅ Completo | Getter y setter presentes |
| toString() en todas las clases | ✅ Completo | Implementado correctamente con uso de super() |
| equals() y hashCode() | ✅ Completo | Implementado en todas las clases (Persona, Materia, Profesor, Personal, Estudiante) |

---

## 🔧 Correcciones Necesarias

Para completar el TP, agrega `equals()` y `hashCode()` en las clases que faltan. Ejemplo para `Profesor`:

```java
public boolean equals(Object obj) {
    if (this == obj) return true;
    if (obj == null || !(obj instanceof Profesor)) return false;
    Profesor otraPersona = (Profesor) obj;
    return this.getDocumento().equals(otraPersona.getDocumento());
}

public int hashCode() {
    return getDocumento().hashCode();
}
```

Aplicar lo mismo para `Personal` y `Estudiante`.

---

**Calificación General:** 100% ✅ (Todos los requisitos completados)
