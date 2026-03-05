<div align="center">

# ✈️ Sistema de Gestión de Aeropuertos

### Aplicación de escritorio para administración de aeropuertos y aviones

*Proyecto académico desarrollado en Java con interfaz gráfica Swing*

[![Java](https://img.shields.io/badge/Java-12-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![Maven](https://img.shields.io/badge/Maven-3.x-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org)
[![Swing](https://img.shields.io/badge/Swing-GUI-007396?style=for-the-badge&logo=java&logoColor=white)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![OOP](https://img.shields.io/badge/OOP-Herencia%20%7C%20Polimorfismo-6DB33F?style=for-the-badge)](https://en.wikipedia.org/wiki/Object-oriented_programming)

</div>

---

## 🚀 ¿Qué hace este proyecto?

Sistema de escritorio para gestionar aeropuertos y su flota de aviones. Permite registrar aeropuertos públicos y privados, administrar sus aviones y persistir la información en archivos locales.

**Funcionalidades principales:**

- 🏢 Crear, editar y eliminar aeropuertos públicos y privados
- ✈️ Gestionar la flota de aviones de cada aeropuerto
- 🔒 Sistema de login para acceso a la aplicación
- 💾 Persistencia de datos mediante serialización Java (`.ddr`)
- 📊 Cálculo de ganancias diferenciado por tipo de aeropuerto

---

## 🏗️ Arquitectura y Diseño OOP

El proyecto aplica los pilares de la **Programación Orientada a Objetos**:

```
                    ┌─────────────────┐
                    │   <<abstract>>  │
                    │   Aeropuerto    │
                    └────────┬────────┘
                             │  hereda
              ┌──────────────┴──────────────┐
              │                             │
   ┌──────────▼──────────┐     ┌────────────▼────────────┐
   │  AeropuertoPublico  │     │   AeropuertoPrivado     │
   │  + financiacion     │     │   + numSocios           │
   │  + trabajadores     │     │   + gananciasTotales()  │
   └─────────────────────┘     └─────────────────────────┘

   ┌──────────────────┐        ┌──────────────────────┐
   │  <<interface>>   │        │       Avion          │
   │    Activable     │◄───────│  + modelo            │
   │  + isActivado()  │        │  + nAsientos         │
   │  + setActivado() │        │  + velocidadMaxima   │
   └──────────────────┘        └──────────────────────┘
```

**Conceptos aplicados:**

| Concepto | Implementación |
|---------|---------------|
| **Herencia** | `AeropuertoPublico` y `AeropuertoPrivado` extienden `Aeropuerto` |
| **Polimorfismo** | Método abstracto `gananciasTotales()` implementado diferente en cada subclase |
| **Abstracción** | Clase abstracta `Aeropuerto` con método abstracto |
| **Encapsulamiento** | Atributos privados con getters/setters en todas las clases |
| **Interfaz** | `Activable` define contrato para activar/desactivar aviones |
| **Serialización** | Persistencia con `ObjectOutputStream` / `ObjectInputStream` |

---

## 📦 Stack Tecnológico

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| **Java** | 12 | Lenguaje principal |
| **Maven** | 3.x | Gestión de dependencias y build |
| **Swing** | JDK built-in | Interfaz gráfica de escritorio |
| **AbsoluteLayout** | NetBeans | Layout manager para formularios |
| **Serialización Java** | JDK built-in | Persistencia de objetos en archivo `.ddr` |

---

## 📁 Estructura del proyecto

```
AEROPUERTO-ECCI/
├── src/
│   └── main/
│       └── java/
│           ├── clases/
│           │   ├── Aeropuerto.java          # Clase abstracta base
│           │   ├── AeropuertoPublico.java   # Hereda de Aeropuerto
│           │   ├── AeropuertoPrivado.java   # Hereda de Aeropuerto
│           │   ├── Avion.java               # Implementa Activable
│           │   ├── Activable.java           # Interfaz
│           │   └── Direccion.java           # Value object
│           ├── formularios/
│           │   ├── Login.java               # Pantalla de acceso
│           │   ├── Principal.java           # Ventana principal
│           │   ├── AniadirEditarAeropuerto.java
│           │   ├── AniadirAvion.java
│           │   └── GestionarAviones.java
│           └── utilidades/
│               ├── VariablesGlobales.java   # Estado global de la app
│               ├── MetodosSueltos.java      # Lectura/escritura de datos
│               └── MiObjectOutputStream.java # Stream personalizado
├── datos/
│   └── aeropuertos.ddr                      # Archivo de persistencia
├── pom.xml
└── README.md
```

---

## ⚙️ Instalación y ejecución

### Prerrequisitos
- Java 12+
- Maven 3.x
- NetBeans IDE (recomendado) o IntelliJ IDEA

### 1. Clonar el repositorio

```bash
git clone https://github.com/Knunez2711/aeropuerto-ecci.git
cd aeropuerto-ecci
```

### 2. Compilar con Maven

```bash
mvn clean install
```

### 3. Ejecutar

```bash
mvn exec:java -Dexec.mainClass="formularios.Login"
```

O desde NetBeans: click derecho en el proyecto → **Run**

---

## 🎯 Funcionalidades del sistema

### Gestión de Aeropuertos
- ✅ Crear aeropuerto público (con financiación estatal y trabajadores discapacitados)
- ✅ Crear aeropuerto privado (con número de socios)
- ✅ Editar datos de cualquier aeropuerto
- ✅ Eliminar aeropuertos del sistema
- ✅ Calcular ganancias totales según tipo

### Gestión de Aviones
- ✅ Añadir aviones a un aeropuerto
- ✅ Activar / desactivar aviones
- ✅ Eliminar aviones de la flota
- ✅ Listar aviones activos por aeropuerto

### Persistencia
- ✅ Guardar aeropuertos en archivo binario `.ddr`
- ✅ Cargar datos automáticamente al iniciar la app
- ✅ Actualizar archivo al modificar registros

---

## 📈 Posibles mejoras

- [ ] Migrar persistencia a base de datos (PostgreSQL / SQLite)
- [ ] Agregar tests unitarios con JUnit 5
- [ ] Implementar patrón DAO para separar lógica de datos
- [ ] Modernizar UI con JavaFX
- [ ] Agregar validaciones más robustas en formularios

---

## 👤 Autor

<div align="center">

**Kevin Núñez**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kevin%20Núñez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/knunez97/)
[![GitHub](https://img.shields.io/badge/GitHub-Knunez2711-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Knunez2711)

</div>

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**.

---

<div align="center">

*Proyecto académico — ECCI | Hecho con ☕ por Kevin Núñez*

</div>