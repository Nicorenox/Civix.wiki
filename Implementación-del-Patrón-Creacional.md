# Implementación del Patrón Creacional

## Proyecto

**Civix** es una plataforma orientada a la gestión de proyectos de construcción. Para este taller se seleccionó la funcionalidad **Crear Proyecto**, debido a que concentra varias reglas de negocio y representa un proceso crítico dentro de la aplicación.

El objetivo de la refactorización fue separar las responsabilidades del flujo de creación del proyecto utilizando una arquitectura por capas y aplicando patrones creacionales, logrando una solución más mantenible, desacoplada y alineada con los principios SOLID.

---

# Funcionalidad seleccionada

La funcionalidad implementada corresponde al proceso de **creación de un proyecto para una empresa**.

Durante este proceso el sistema realiza las siguientes operaciones:

1. Recibe la solicitud enviada desde la interfaz web.
2. Obtiene la empresa correspondiente.
3. Consulta la suscripción activa de la empresa.
4. Convierte y valida las fechas recibidas.
5. Verifica que la empresa no haya alcanzado el límite de proyectos permitido por su plan.
6. Construye un objeto `Proyecto` utilizando el patrón Builder.
7. Guarda el proyecto en la base de datos.
8. Obtiene un notificador mediante una Factory.
9. Envía una notificación de confirmación.

Este flujo fue seleccionado porque reúne validaciones, construcción de objetos, acceso a datos y comunicación con infraestructura, siendo un buen candidato para aplicar patrones de diseño.

---

# Problema identificado

En una implementación monolítica, toda la lógica del proceso de creación del proyecto podría encontrarse dentro de la vista encargada de atender la petición HTTP.

Esto implicaría que una sola clase tendría responsabilidades como:

- interpretar la petición;
- consultar modelos;
- validar reglas del negocio;
- construir objetos;
- guardar información;
- enviar notificaciones;
- devolver la respuesta al cliente.

Esta concentración de responsabilidades genera un alto acoplamiento y dificulta el mantenimiento del sistema.

Para evitar este problema se decidió distribuir cada responsabilidad en componentes especializados.

---

# Arquitectura implementada

La solución desarrollada divide el flujo en varias capas, donde cada una tiene una responsabilidad claramente definida.

```mermaid
flowchart LR

A[Usuario]

A --> B[CrearProyectoPageView]

B --> C[Formulario HTML]

C --> D[CrearProyectoView]

D --> E[Handler]

E --> F[ProyectoService]

F --> G[ProyectoBuilder]

F --> H[NotificadorFactory]

G --> I[(Proyecto)]

H --> J[ConsoleNotificador]

H --> K[EmailNotificador]
```

Cada componente participa únicamente en la parte del proceso que le corresponde.

Esta separación reduce el acoplamiento y facilita futuras modificaciones.

---

# Flujo general del caso de uso

El flujo implementado en el proyecto es el siguiente:

```mermaid
sequenceDiagram

actor Usuario

Usuario->>CrearProyectoPageView: Solicita formulario

CrearProyectoPageView-->>Usuario: crear_proyecto.html

Usuario->>CrearProyectoView: POST

CrearProyectoView->>Handler: crear_proyecto_response()

Handler->>ProyectoService: crear_proyecto()

ProyectoService->>ProyectoBuilder: build()

ProyectoBuilder-->>ProyectoService: Proyecto

ProyectoService->>Proyecto: save()

ProyectoService->>NotificadorFactory: crear()

NotificadorFactory-->>ProyectoService: Notificador

ProyectoService-->>Handler: Proyecto creado

Handler-->>Usuario: JSON (201)
```

---

# Capa de Presentación

La capa de presentación está compuesta por dos vistas diferentes.

## CrearProyectoPageView

Su responsabilidad consiste únicamente en mostrar el formulario HTML utilizado para registrar un nuevo proyecto.

Esta vista:

- obtiene la empresa;
- renderiza la plantilla;
- envía la URL del endpoint que recibirá la solicitud.

No contiene ninguna regla del negocio.

---

## CrearProyectoView

Esta vista únicamente recibe la petición HTTP POST enviada desde el formulario.

Su única responsabilidad consiste en delegar el procesamiento al Handler correspondiente.

La vista no realiza validaciones, consultas ni construye objetos del dominio.

Esto permite mantener una interfaz muy sencilla y cumplir el principio de responsabilidad única.

---

# Handler

Entre la vista y el Service Layer se implementó un **Handler** (`handlers.py`).

Su responsabilidad consiste en coordinar la comunicación entre la capa web y la lógica del negocio.

El Handler realiza las siguientes tareas:

- interpreta el cuerpo de la petición JSON;
- invoca el método `crear_proyecto()` del `ProyectoService`;
- captura las excepciones del dominio;
- construye la respuesta HTTP correspondiente.

Gracias a este componente la vista permanece completamente desacoplada del tratamiento de errores y del formato de las respuestas JSON.

El Handler captura, entre otras, las siguientes excepciones:

- `ProyectoInvalidoError`
- `LimiteSuscripcionExcedido`
- `Empresa.DoesNotExist`
- `Suscripcion.DoesNotExist`
- `JSONDecodeError`

Cada excepción produce una respuesta HTTP apropiada, manteniendo centralizado el manejo de errores del caso de uso.

---

# Service Layer

La lógica principal del negocio fue implementada en la clase **ProyectoService**.

Este servicio coordina todo el proceso de creación del proyecto.

Las responsabilidades implementadas son:

- obtener la empresa utilizando `select_for_update()`;
- consultar la suscripción activa;
- convertir las fechas mediante `_parse_date()`;
- validar el límite de proyectos mediante `_verificar_limite()`;
- construir el objeto utilizando `ProyectoBuilder`;
- guardar el proyecto;
- solicitar un notificador mediante `NotificadorFactory`;
- enviar la notificación de confirmación.

Además, el método principal se encuentra protegido mediante:

```python
@transaction.atomic
```

Esto garantiza que todas las operaciones del proceso se ejecuten dentro de una única transacción.

Si ocurre cualquier excepción durante la creación del proyecto, Django revierte automáticamente todos los cambios realizados en la base de datos, evitando inconsistencias.

---

# Patrón Creacional: Builder

Para construir correctamente el objeto principal del dominio se implementó el patrón **Builder**.

La implementación se encuentra en:

```text
proyectos/domain/builders.py
```

El objetivo del Builder es encapsular el proceso de construcción del objeto `Proyecto`, evitando que la lógica de creación quede distribuida en diferentes partes del sistema.

En lugar de instanciar directamente el modelo, el Service Layer delega esta responsabilidad al Builder.

El proceso de construcción se realiza mediante una **Fluent Interface**, permitiendo encadenar las operaciones de manera clara.

Ejemplo simplificado:

```python
proyecto = (
    ProyectoBuilder()
        .para_empresa(empresa)
        .con_nombre(nombre)
        .con_descripcion(descripcion)
        .con_fechas(fecha_inicio, fecha_fin)
        .con_imagen_principal(imagen)
        .build()
)
```

Cada método retorna la propia instancia del Builder (`return self`), haciendo que el código sea más legible y fácil de mantener.

Antes de devolver el objeto, el Builder ejecuta sus validaciones internas para garantizar que el proyecto cumpla con las reglas del dominio.

Cuando alguna validación falla, el Builder lanza una excepción propia del dominio (`ProyectoInvalidoError`), evitando que se construyan objetos inconsistentes.

El Builder únicamente construye el objeto.

La persistencia en la base de datos es responsabilidad exclusiva del Service Layer.

Esta separación permite cumplir el principio **Single Responsibility Principle (SRP)**.

---

# Validaciones del Builder

El Builder verifica que la información suministrada sea consistente antes de devolver el objeto.

Entre las validaciones realizadas se encuentran:

- Empresa obligatoria.
- Nombre obligatorio.
- Descripción obligatoria.
- Fecha inicial válida.
- Fecha final válida.
- La fecha final no puede ser anterior a la fecha inicial.

Cuando alguna de estas reglas no se cumple, el Builder detiene la construcción y genera una excepción del dominio.

De esta manera el resto del sistema nunca trabaja con objetos parcialmente construidos.

---

# Reglas del negocio implementadas

Además de la construcción del objeto, el proceso de creación del proyecto incluye varias reglas de negocio implementadas dentro del Service Layer.

## Conversión de fechas

Las fechas recibidas desde la vista llegan inicialmente como texto.

El método privado `_parse_date()` transforma estos valores al tipo de dato utilizado por el dominio antes de construir el proyecto.

Esto garantiza que el Builder siempre reciba información consistente.

---

## Validación del límite de proyectos

Cada empresa posee una suscripción que determina la cantidad máxima de proyectos permitidos.

Antes de construir el nuevo proyecto, el método `_verificar_limite()` consulta el número de proyectos existentes y lo compara con el límite definido por la suscripción.

Si la empresa ya alcanzó el máximo permitido, el servicio lanza la excepción:

```text
LimiteSuscripcionExcedido
```

y el proceso termina sin guardar información en la base de datos.

---

# Manejo de transacciones

El método principal del `ProyectoService` se ejecuta utilizando:

```python
@transaction.atomic
```

Gracias a esta anotación, todas las operaciones del caso de uso forman parte de una única transacción.

Si ocurre cualquier excepción durante el proceso:

- el proyecto no se guarda;
- la base de datos permanece consistente;
- todas las operaciones realizadas hasta ese momento son revertidas automáticamente.

Este mecanismo evita registros incompletos o inconsistentes.

---

# Patrón Factory

Para desacoplar el mecanismo de notificaciones se implementó el patrón **Factory**.

La implementación se encuentra en:

```text
proyectos/infra/factories.py
```

El Service Layer nunca crea directamente un notificador.

En su lugar solicita uno mediante:

```python
NotificadorFactory.get_notificador()
```

La Factory consulta la variable de entorno:

```text
ENV_TYPE
```

Dependiendo del valor configurado devuelve una implementación diferente.

Cuando el sistema se encuentra en ambiente de desarrollo:

```text
DEV
```

la Factory retorna:

```text
ConsoleNotificador
```

Cuando el sistema se encuentra en un ambiente real:

```text
REAL
```

retorna:

```text
EmailNotificador
```

Gracias a esta decisión el algoritmo principal nunca necesita modificarse cuando cambia el mecanismo de notificación.

---

# Infraestructura de notificaciones

El proyecto incluye dos implementaciones concretas del notificador.

## ConsoleNotificador

Se utiliza durante el desarrollo.

Su comportamiento consiste en escribir el mensaje de confirmación en la consola.

Esto permite probar la aplicación sin depender de servicios externos de correo electrónico.

---

## EmailNotificador

Corresponde a la implementación utilizada en ambientes reales.

Su responsabilidad consiste en enviar la confirmación al usuario mediante correo electrónico.

El Service Layer utiliza ambas implementaciones exactamente de la misma manera, ya que ambas cumplen el mismo contrato definido por la infraestructura.

---

# Flujo interno del Service Layer

```mermaid
flowchart TD

A[ProyectoService]

A --> B[Buscar Empresa]

B --> C[Buscar Suscripción]

C --> D[_parse_date]

D --> E[_verificar_limite]

E --> F[ProyectoBuilder]

F --> G[Proyecto]

G --> H[save]

H --> I[NotificadorFactory]

I --> J[ConsoleNotificador]

I --> K[EmailNotificador]

J --> L[Proyecto creado]

K --> L
```

Este flujo representa exactamente el orden en que se ejecutan las operaciones durante la creación de un proyecto.

---

# Diagrama de clases

La siguiente figura representa la relación entre los principales componentes implementados durante la refactorización.

```mermaid
classDiagram

class CrearProyectoPageView

class CrearProyectoView

class ProyectoHandler

class ProyectoService

class ProyectoBuilder

class Proyecto

class Empresa

class Suscripcion

class NotificadorFactory

class ConsoleNotificador

class EmailNotificador

CrearProyectoPageView --> CrearProyectoView

CrearProyectoView --> ProyectoHandler

ProyectoHandler --> ProyectoService

ProyectoService --> Empresa

ProyectoService --> Suscripcion

ProyectoService --> ProyectoBuilder

ProyectoBuilder --> Proyecto

ProyectoService --> NotificadorFactory

NotificadorFactory --> ConsoleNotificador

NotificadorFactory --> EmailNotificador
```

Este diseño refleja una arquitectura desacoplada donde cada componente tiene una responsabilidad específica y depende únicamente de los elementos necesarios para cumplir su función.

---

# Aplicación de los principios SOLID

Durante la refactorización se aplicaron los cinco principios SOLID para mejorar la organización del código y facilitar su mantenimiento.

## Single Responsibility Principle (SRP)

Cada clase tiene una única responsabilidad.

| Clase | Responsabilidad |
|--------|-----------------|
| CrearProyectoPageView | Mostrar el formulario de creación de proyectos. |
| CrearProyectoView | Recibir la petición HTTP y delegarla al Handler. |
| ProyectoHandler | Interpretar la petición y construir la respuesta HTTP. |
| ProyectoService | Ejecutar el caso de uso Crear Proyecto. |
| ProyectoBuilder | Construir un objeto Proyecto válido. |
| NotificadorFactory | Seleccionar la implementación del notificador. |
| ConsoleNotificador | Mostrar la notificación en consola. |
| EmailNotificador | Enviar la notificación por correo electrónico. |

Gracias a esta separación, cada componente puede modificarse sin afectar a los demás.

---

## Open Closed Principle (OCP)

El sistema permite extender funcionalidades sin modificar el código existente.

Por ejemplo, actualmente la Factory puede devolver:

- ConsoleNotificador
- EmailNotificador

Si en el futuro se desea agregar un nuevo mecanismo de notificación, como:

- WhatsAppNotificador
- SlackNotificador
- SMSNotificador

únicamente será necesario implementar la nueva clase y actualizar la Factory, sin modificar el Service Layer.

---

## Liskov Substitution Principle (LSP)

El Service Layer trabaja con la abstracción del notificador.

Por esta razón cualquier implementación concreta puede sustituirse por otra sin modificar el comportamiento del algoritmo.

Esto permite cambiar entre ConsoleNotificador y EmailNotificador dependiendo del entorno de ejecución.

---

## Interface Segregation Principle (ISP)

Cada componente expone únicamente las operaciones necesarias para cumplir su responsabilidad.

El Service Layer no conoce detalles internos del Builder ni de los notificadores.

Cada clase ofrece únicamente la funcionalidad que realmente necesita el resto del sistema.

---

## Dependency Inversion Principle (DIP)

La lógica del negocio no depende directamente de implementaciones concretas.

El Service Layer obtiene el mecanismo de notificación mediante NotificadorFactory, desacoplando completamente la lógica del negocio de la infraestructura.

Este diseño facilita el mantenimiento y las pruebas unitarias.

---

# Estructura del proyecto

La funcionalidad quedó organizada utilizando una arquitectura por capas.

```text
proyectos
│
├── handlers.py
├── services.py
├── views.py
├── models.py
├── tests.py
│
├── domain
│   ├── builders.py
│   ├── exceptions.py
│   └── __init__.py
│
├── infra
│   ├── factories.py
│   ├── notifiers.py
│   └── __init__.py
│
├── templates
│   └── proyectos
│       └── crear_proyecto.html
│
└── migrations
```

Esta organización permite separar claramente la lógica de negocio, el dominio, la infraestructura y la interfaz de usuario.

---

# Pruebas realizadas

Durante el desarrollo se verificó el funcionamiento de la arquitectura mediante diferentes pruebas.

**Video con prueba y pagina corriendo la funcionalidad critica solicitada**
[▶️ Ver demostración del proyecto](https://drive.google.com/file/d/1X4F_Qde_Fz_eI3LohqHD47jqEh0ZQjoD/view?usp=sharing)

## Verificación del proyecto

```bash
python manage.py check
```

Resultado esperado:

```text
System check identified no issues (0 silenced).
```

---

## Migraciones

```bash
python manage.py makemigrations

python manage.py migrate
```

Estas operaciones permitieron comprobar la correcta creación de las entidades del dominio.

---

## Pruebas unitarias

Se implementaron pruebas para verificar el comportamiento del Builder.

Entre los escenarios evaluados se encuentran:

- construcción correcta de un proyecto válido;
- validación de nombre obligatorio;
- validación de fechas;
- construcción de objetos únicamente cuando cumplen todas las reglas del dominio.

---

## Cambio de comportamiento de la Factory

También se verificó el funcionamiento de la Factory modificando la variable de entorno:

```text
ENV_TYPE
```

Con el valor:

```text
DEV
```

el sistema utiliza ConsoleNotificador.

Con el valor:

```text
REAL
```

el sistema utiliza EmailNotificador.

De esta forma se comprobó que el comportamiento cambia sin modificar el Service Layer.

---

# Beneficios obtenidos

La refactorización permitió obtener las siguientes mejoras:

- reducción del acoplamiento entre componentes;
- separación clara de responsabilidades;
- mejor organización del código;
- facilidad para realizar pruebas unitarias;
- posibilidad de extender la aplicación sin modificar el algoritmo principal;
- reutilización de la lógica de creación de proyectos;
- arquitectura preparada para futuras funcionalidades.

---

# Conclusiones

La funcionalidad **Crear Proyecto** fue refactorizada utilizando una arquitectura basada en capas y patrones creacionales.

La solución implementada permitió trasladar la lógica del negocio fuera de las vistas, concentrándola en un Service Layer especializado.

El patrón Builder garantiza la construcción de objetos válidos antes de ser persistidos, mientras que el patrón Factory desacopla completamente el mecanismo de notificación mediante el uso de variables de entorno.

Adicionalmente, la utilización de transacciones, manejo centralizado de excepciones y separación entre interfaz, dominio e infraestructura permitió obtener un sistema más mantenible, extensible y fácil de probar.

La arquitectura desarrollada cumple con los objetivos del taller y representa una mejora significativa frente a una implementación monolítica.

---

# Referencias

- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.

- Martin, R. C. (2018). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.

- Django Software Foundation. *Django Documentation*. https://docs.djangoproject.com/