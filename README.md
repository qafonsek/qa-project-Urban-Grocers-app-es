# Proyecto Urban Grocers 
Con la información que compartiste, **ya tengo todos los datos necesarios para redactar el README**.

Mi recomendación es que el README incluya estas secciones:

1. Descripción del proyecto.
2. Objetivo.
3. Tecnologías utilizadas.
4. Estructura del proyecto.
5. Instalación.
6. Ejecución de las pruebas.
7. Casos de prueba implementados.
8. Autor.

Puedes copiar el siguiente contenido directamente en tu archivo `README.md`.

# Proyecto para el Sprint 8: Automatización de pruebas para la creación de kits en Urban Grocers

## Descripción del proyecto

Este proyecto tiene como objetivo automatizar las pruebas del endpoint **Crear un kit** de la aplicación **Urban Grocers**.

Las pruebas se centran en la validación del campo `name` dentro del cuerpo de la solicitud (`request body`), utilizando la lista de comprobación proporcionada para verificar el comportamiento de la API ante diferentes escenarios.

Las pruebas fueron desarrolladas utilizando **Python**, **Pytest** y la biblioteca **Requests**.

---

## Objetivo

Comprobar que el endpoint de creación de kits valide correctamente el campo `name` en diferentes escenarios, verificando:

* La longitud mínima permitida.
* La longitud máxima permitida.
* El uso de caracteres especiales.
* El uso de espacios.
* El uso de valores numéricos.
* La ausencia del parámetro.
* El envío de tipos de datos incorrectos.

---

## Tecnologías utilizadas

* Python
* PyCharm
* Pytest
* Requests
* Git
* GitHub
* API REST

---

## Estructura del proyecto

```text
qa-project-Urban-Grocers-app-es/

├── configuration.py
├── data.py
├── sender_stand_request.py
├── create_kit_name_kit_test.py
├── README.md
└── .gitignore
```

### Descripción de los archivos

| Archivo                       | Descripción                                                       |
| ----------------------------- | ----------------------------------------------------------------- |
| `configuration.py`            | Contiene la URL base y las rutas utilizadas por la API.           |
| `data.py`                     | Almacena los datos utilizados en las solicitudes.                 |
| `sender_stand_request.py`     | Contiene las funciones encargadas de enviar las solicitudes HTTP. |
| `create_kit_name_kit_test.py` | Contiene todos los casos de prueba automatizados.                 |
| `README.md`                   | Documentación del proyecto.                                       |
| `.gitignore`                  | Archivos y directorios excluidos del repositorio.                 |

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone git@github.com:tu_usuario/qa-project-Urban-Grocers-app-es.git
```

### 2. Acceder al directorio del proyecto

```bash
cd qa-project-Urban-Grocers-app-es
```

### 3. Instalar las dependencias

```bash
pip install pytest
pip install requests
```

---

## Ejecución de las pruebas

Para ejecutar todas las pruebas, utiliza el siguiente comando:

```bash
pytest
```

Para ejecutar un archivo específico:

```bash
pytest create_kit_name_kit_test.py
```

---

## Casos de prueba implementados

Se automatizaron los siguientes escenarios:

* Creación de un kit con un carácter.
* Creación de un kit con 511 caracteres.
* Creación de un kit con un nombre vacío.
* Creación de un kit con 512 caracteres.
* Creación de un kit utilizando caracteres especiales.
* Creación de un kit utilizando espacios.
* Creación de un kit utilizando números.
* Creación de un kit sin enviar el parámetro `name`.
* Creación de un kit enviando un valor numérico en lugar de una cadena de texto.

---

## Autor

**Giovanni Fonseca**

Proyecto desarrollado como parte del Sprint 8 del programa de QA Engineer de TripleTen.
