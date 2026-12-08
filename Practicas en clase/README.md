# Prácticas en Clase - Programación Orientada a Objetos en PHP

**Materia:** Desarrollo Web  
**Estudiante:** Andrea Sánchez  
**Cédula:** 8-1044-1308  
**Carrera:** Licenciatura en Ciberseguridad  
**Universidad:** Universidad Tecnológica de Panamá (UTP)  
**Facultad:** Facultad de Ingeniería en Sistemas Computacionales (FISC)  
**Grupo:** 1S3122  
**Facilitadora:** Ing. Irina Fong  

---

## 📝 Descripción del Proyecto
Esta carpeta reúne las prácticas desarrolladas en clase para reforzar los fundamentos de la **Programación Orientada a Objetos (POO) en PHP**: definición de clases, constructores, encapsulamiento con modificadores de acceso, herencia, sobrescritura de métodos, clases `final` y enlace estático tardío (*Late Static Binding*).

---

## 📂 Estructura de la Carpeta

```
Practicas en clase/
├── Practica Area y Perimetro.php
├── Practica Coche.php
├── Practica Estudiante y Docente.php
├── Practica Late Static.php
└── Practica Sin Herencia.php
```

---

## 🧪 Prácticas Realizadas

| N° | Archivo | Concepto principal | Descripción |
|----|---------|--------------------|-------------|
| 1 | `Practica Area y Perimetro.php` | Clases, constructor y propiedades privadas | La clase `Circulo` recibe un radio y calcula el **área** y el **perímetro** usando `M_PI`. El resultado se formatea con `number_format()` a 2 decimales. |
| 2 | `Practica Coche.php` | Herencia y sobrescritura | `CocheDeLujo` hereda de `Coche`, agrega el atributo `extras` y **sobrescribe** `printCaracteristicas()` para mostrar color y extras. |
| 3 | `Practica Estudiante y Docente.php` | Herencia con constructores y tipado | `Estudiante` extiende de `Persona` y reutiliza su constructor con `parent::__construct()`. Usa propiedades `protected`, tipos escalares y getters con tipo de retorno. |
| 4 | `Practica Late Static.php` | Late Static Binding | Muestra la diferencia entre `self` y `static`. Al llamar `B::otraFuncion()`, `static::miFuncion()` resuelve a la clase que hizo la llamada (`B`) y no a la que definió el método (`A`). |
| 5 | `Practica Sin Herencia.php` | Palabra clave `final` | `Coche` se declara como `final`, por lo que **no puede ser extendida**. Al intentar que `CocheDeLujo` herede de ella, PHP lanza un *Fatal error*, demostrando cómo se bloquea la herencia. |

---

## 🔑 Conceptos Clave

* **Encapsulamiento:** uso de `private` y `protected` para proteger los atributos y exponerlos mediante *getters* y *setters*.
* **Herencia (`extends`):** reutilización de atributos y métodos de una clase padre.
* **Sobrescritura de métodos:** redefinición de `printCaracteristicas()` en la clase hija.
* **`parent::__construct()`:** invocación del constructor de la clase padre desde la hija.
* **Tipado de propiedades y retornos:** `string`, `float`, `int` en atributos y métodos.
* **`final`:** impide que una clase sea heredada.
* **`static::` vs `self::`:** resolución de métodos estáticos en tiempo de ejecución.

---

## 🛠️ Tecnologías y Herramientas

* **Lenguaje:** PHP
* **Servidor local:** XAMPP
* **Editor:** Visual Studio Code

---

## ▶️ Cómo Ejecutar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Andy01010011/Desarrollo-Web---Andrea-Sanchez---1S3122.git
   ```
2. Copiar la carpeta `Practicas en clase` dentro de `htdocs` de XAMPP.
3. Iniciar **Apache** desde el panel de control de XAMPP.
4. Abrir en el navegador, por ejemplo:
   `http://localhost/Practicas%20en%20clase/Practica%20Coche.php`

También se puede ejecutar desde la terminal:
```bash
php "Practica Coche.php"
```

---

## 📤 Salidas Esperadas

| Práctica | Salida |
|----------|--------|
| Área y Perímetro (radio 4) | `Área del círculo: 50.27` / `Perímetro del círculo: 25.13` |
| Coche | `Color: negro` + línea horizontal + `Extras: TV` |
| Estudiante y Docente | Nombre, apellido, fecha de nacimiento, índice, cohorte, estado y modalidad del estudiante |
| Late Static | `B` |
| Sin Herencia | `Fatal error: Class CocheDeLujo cannot extend final class Coche` |

