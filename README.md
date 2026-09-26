# Nombre del proyecto: Creación de kits en la aplicación Urban Grocers 
**Descripción**
Como parte del aprendizaje del Bootcamp de Tripleten se tiene como reto que los QA en formación pongan en practica la  automatización de las pruebas mediante una lista de comprobación para el campo "Name" y cargar el código en GitHub 

**Requisitos:**

* Instalación de python

* Activar Git y GitHub

**Etapas previas**
1. Conectar el GitHub: Enlazar la cuenta de GitHub a TripleTen
2. Clonar el repositorio en el computador de trabajo: se debe crear el repositorio qa-project-Urban-Grocers-app-es siguiendo la indicaciones
cd ~
mkdir projects
cd projects
Luego clonar el repositorio con SSH,asi: git clone git@github.com:username/qa-project-Urban-Grocers-app-es.git
3. Trabaja con el proyecto de forma local: se debe emplear Pycharm
4. Garantizar que el proyecto contenga los archivos configuration.py, data.py, sender_stand_request.py, create_kit_name_kit_test.py, README.md, y .gitignore, con la estructura e información correspondiente.

**Importante**
*En configuration.py almacenar todas las rutas
*En sender_stand_request.py establecer todas las solicitude necesarias para soportar la automatización de las pruebas
*Emplear diccionario data.py para definir los body de la solicitud POST necesarios para las pruebas y aplicar la función copy()
*En create_kit_name_kit_test.py especificar los archivos y directorios para iniciar Pytest, crear la función get_kit_body y agrega el parámetro name. La lista de comprobación considera dos resultados positivas y negativas (código 400). Su lógica se puede expresar en funciones separadas: positive_assert(kit_body) y negative_assert_code_400(kit_body)
Cada prueba debe estar en una función separada con el prefijo test, de lo contrario, Pytest las ignorará.

**Proceso**

1. Iniciar el servidor
2. Revisar y comprender la documentación de la API de la aplicación de Urban Grocers: <the url of the launched server>/docs/, especificamente "Main.Kits" →" Crear un kit.”
3. Cración de un usuario con token de autenticacion, empleando la solicitud POST y denominando la función post_new_client_kit
4. Creación de un kit personal para el usuario especifico empleando el encabezado "Autorization" y empleando los parametros kit_body y auth_token
5. Generar 9 pruebas establecidas en la lista de comprobación, teniendo en cuenta los códigos de respuesta predeterminados
6. Adicionar los archivos .gitignore y README.md al proyecto 