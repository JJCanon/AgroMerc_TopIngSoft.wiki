# 1. Logo del Equipo

![AgroMerc](https://github.com/user-attachments/assets/ea292c4b-449f-4999-a972-26bf2c74c08f)

# 2. Modelo Verbal Definitivo

## 2.1. Descripción del proyecto
El proyecto consiste en el desarrollo de una plataforma en línea llamada **AgroMerc**, diseñada para conectar directamente a los agricultores del Valle de Aburrá con los consumidores finales. la plataforma busca eliminar intermediarios en la cadena de suministro de productos agrícolas, garantizando precios justos para los agricultores y ofreciendo a los consumidores productos frescos a precios accesibles. Además, el sistema pretende reducir el desperdicio de alimentos mediante una distribución más eficiente y un mejor manejo de la oferta y la demanda.

## 2.2. Alcance del proyecto
El alcance del proyecto incluye las siguientes actividades y entregables:
* **Desarrollo de la Plataforma Web:** Creación de un sitio web funcional y fácil de usar que permita a los agricultores listar sus productos y a los consumidores comprarlos.
* **Registro de usuarios:** Implementación de un sistema de registro y autenticación para agricultores y consumidores.
* **Catálogo de productos:** Diseño de un catálogo digital donde los agricultores puedan subir información detallada sobre sus productos (precio, cantidad, disponibilidad, etc.)
* **Sistema de pedidos:** Desarrollo de un sistema que permita a los consumidores realizar pedidos en línea y a los agricultores gestionar dichos pedidos.
* **Métodos de pago:** Integración de métodos de pago seguros y confiables para facilitar las transacciones.

## 2.3. Actores involucrados
* **Agricultores:**: Productores locales del Valle de Aburrá que utilizarán la plataforma para vender sus productos directamente a los consumidores.
* **Consumidores:** Personas que buscan comprar productos agrícolas frescos y a precios justos.
* **Equipo de desarrollo:** Ingenieros de Software, diseñadores UX/UI y especialistas en base de datos que desarrollarán y mantendrán la plataforma.

## 2.4. Beneficios de la propuesta

* **Agricultores:**
  - Eliminación de intermediarios, lo que permite obtener precios más justos por sus productos.
  - Acceso directo a un mercado más amplio de consumidores.
  - Reducción del desperdicio de productos gracias a una mejor gestión de la oferta y la demanda.

* **Consumidores:**
  - Acceso a productos agrícolas frescos y de alta calidad a precios accesibles.
  - Transparencia en la procedencia de los productos.
  - Contribución al fortalecimiento de la economía local.

* **Comunidad:**
  - Fomento de la economía local al apoyar a los agricultores de la región.
  - Reducción del impacto ambiental asociado con el desperdicio de alimentos y la logística ineficiente.
  - Promoción de prácticas comerciales justas y sostenibles.

# 3. Diagrama de Clases
![AgroMerc Diagram drawio](https://github.com/user-attachments/assets/af274cc8-9537-4ef9-950f-88a5eaa922d9)

# 4. Diagrama de Arquitectura
![Arquitectura MVT drawio (2)](https://github.com/user-attachments/assets/9ebcd594-ae0a-4856-8e86-e8faa015a3e2)

# 5. Guía de Estilo de Programación

## 5.1. Estructura del proyecto
```
mi_proyecto/
├── config/
│ ├── settings/
│ │ ├── base.py
│ │ ├── local.py
│ │ ├── production.py
│ ├── urls.py
│ ├── wsgi.py
├── apps/
│ ├── core/
│ ├── usuarios/
│ ├── blog/
├── static/
├── templates/
├── manage.py
├── requirements/
│ ├── base.txt
│ ├── local.txt
│ ├── production.txt
```
- **`config/`**: Contiene la configuración del proyecto, separada por entorno (base, local, producción).
- **`apps/`**: Cada funcionalidad del proyecto debe estar en una app separada (ejemplo: usuarios, blog).
- **`requirements/`**: Dependencias separadas por entorno.

## 5.2. Convenciones de nombres
- **Clases:** Usa `PascalCase`.
  ```python
  class UserProfile(models.Model):
      pass

- **Funciones y métodos:** usa `snake_case`.
    ```python
    def get_user_profile(user_id):
    pass
    ```
- **Variables:** Usa `snake_case`.
    ```python
    user_profile = UserProfile.objects.get(id=1)
     ```
- **Constantes:** Usa `UPPER_CASE`.
    ```python
    MAX_USERS = 100
     ```

## 5.3. Documentación y comentarios
- **Docstrings:** Usa docstrings para documentar módulos, clases y funciones.
 
     ```python
    def calculate_tax(amount):
    """
    Calculate tax for a given amount.

    :param amount: The base amount for calculation.
    :return: The calculated tax.
    """
    return amount * 0.16
     ```
- **Comentarios:**  Explica el "por qué", no el "qué". Evita comentarios obvios.
   ```python
  # Check if the user has permissions (prevent unauthorized access)
  if user.has_perm('blog.edit_post'):
    ...
     ```

## 5.4. Formato del código
- **Indentación:** Usa 4 espacios (sin tabs).

- **Longitud de línea:** Máximo de 79 caracteres (PEP 8).

- **Importaciones:** Organiza en secciones y usa importaciones absolutas.

   ```python
   # Standard library
  import os
  from datetime import datetime

  # Third-party
  from django.db import models
  fr om rest_framework import serializers

  # Local
  from apps.usuarios.models import UserProfile
   ```

## 5.5. Mejores prácticas en Django
### Modelos
- Usa `upper_case` para nombres de campos.
- Define `__str__` para una representación legible.

   ```python
  class User(models.Model):
    fullName = models.CharField(max_length=255)
    fullLastName = models.CharField(max_length=255)
    phoneNumber = models.CharField(max_length=12)

    def __str__(self):
        return f"{self.fullName} + {self.fullLastName}"
   ```
   ### Views
- Usa Class-Based Views (CBVs) cuando sea posible.
- Mantén la lógica de negocio fuera de las vistas.

   ```python
  from django.views.generic import ListView
  from .models import Post

  class PostListView(ListView):
    model = Post
    template_name = 'blog/post_list.html'
   ```

### Templates
- Usa nombres descriptivos para los archivos de plantilla.
- Evita lógica compleja en las plantillas; usa tags o filtros personalizados si es necesario.

## 5.6. Testing
- Escribe pruebas unitarias e integrales para cada funcionalidad.
- Usa `pytest` o el módulo `unittest` de Python.
- Nombra los archivos de prueba con el prefijo `test_`.

     ```python
      # tests/test_models.py
  from django.test import TestCase
  from apps.blog.models import Post

  class PostModelTest(TestCase):
    def test_create_post(self):
        post = Post.objects.create(title="Test Post", content="Test Content")
        self.assertEqual(post.title, "Test Post")
   ```
## 5.7. Seguridad
- Nunca almacenes contraseñas en texto plano; usa `make_password` and `check_password`.
- Protege vistas sensibles con  `@login_required` o `@permission_required`.
- Usa `django-environ` para manejar variables de entorno sensibles.

## 5.8. Mantenibilidad
- Principio DRY ("Don't Repeat Yourself"): Reutiliza código con mixins, funciones auxiliares o tags de plantilla personalizados.
- Principio KISS ("Keep It Simple, Stupid"): Evita sobreingeniería.
- Principio YAGNI ("You Aren't Gonna Need It"): No implementes características innecesarias.

## 5.9. Commit Style
- Usa mensajes de commit claros y descriptivos.
- Sigue el estándar Conventional Commits:
```bash
feat: Agregar funcionalidad de registro de usuario
fix: Corregir error en cálculo de impuestos
docs: Actualizar documentación del proyecto
  ```

# 6. Reglas de Programación

## 6.1. Rutas
* Toda ruta debe estar asociada a una vista en `views.py`.
* Las rutas deben definirse en ´urls.py´ dentro de cada aplicación y ser incluidas en `urls.py` del proyecto principal.
* Se deben usar `path()`.
* Todas las URLs deben ser nombradas `name="index"` para facilitar la redirección.

## 6.2. Views
* Cada vista debe manejar errores y excepciones correctamente con `try-except`.
* Se debe usar Class-Based Views (CBV).
* Todas las vistas deben retornar una respuesta válida.

## 6.3 Modelos
* Todas las tablas deben tener una clave primaria.
* Relaciones `ForeignKey` y `ManyToManyField` deben especificar `on_delete` y `related_name`.

## 6.4. Templates
* Todas las vistas deben extender de `base.html`.
* Los templates deben estar organizados en carpetas con el nombre de la aplicación `templates/nombre_app/`.
* No se deben incluir consultas a la base de datos en los templates, solo variables pasadas desde las vistas.
* Los archivos estáticos (CSS, JS, IMG) deben estar en la carpeta `static/` y ser referenciados con `{% load static %}`.

## 6.5. Forms
* Se deben usar ´forms.ModelForm´ cuando se trabaje con modelos.
* Se debe manejar la protección CSRF en todos los formularios `{% csrf_token %}`.

## 6.6. Admin Panel

* Definir permisos de usuario adecuados `is_staff`, `is_superuser` o los definidos en el modelo para proteger datos sensibles.

# 7. Funciones intersantes

## 7.1. Registro de usuarios
Archivo `views.py` de la carpeta `AgroMercApp` entre las líneas 17 y 25.
```python
class SignUpView(CreateView):
    model = UserModel
    form_class = UserSignUpForm
    template_name = 'pages/session/signUp.html'
    success_url = reverse_lazy('signIn')
    
    def form_valid(self, form):
        messages.success(self.request, 'Usuario registrado correctamente')
        return super().form_valid(form)
```
## 7.2. Inicio de sesión
Archivo `views.py` de la carpeta `AgroMercApp` entre las líneas 28 y 31.
```python
class SignInView(LoginView):
    template_name = 'pages/session/signIn.html'
    form_class = UserSignInForm
    success_url = reverse_lazy('home')
```

## 7.3. Buscar producto por nombre
Archivo `views.py` de la carpeta `AgroMercApp` entre las líneas 101 y 115.
```python
class SearchProductView(LoginRequiredMixin, ListView):
    model = ProductModel
    template_name = 'pages/store/home.html'  
    context_object_name = 'products'

    def get_queryset(self):
        query = self.request.GET.get('q', '')
        if query:
            return ProductModel.objects.filter(productName__icontains=query)
        return ProductModel.objects.all()

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search_query'] = self.request.GET.get('q', '') 
        return context
```

Archivo `home.html` de la carpeta `templates/pages` ente las líneas 25 y 34.
```html
<div class="row mt-3">
    <div class="col-md-6 offset-md-3">
        <form method="GET" action="{% url 'searchProduct' %}">
            <div class="input-group">
                <input type="text" name="q" class="form-control" placeholder="Buscar producto..." value="{{ request.GET.q }}">
                <button class="btn btn-primary" type="submit">Buscar</button>
            </div>
        </form>
    </div>
</div>
```
## 7.4. Clave cifrada
Archivo `models.py` de la carpeta `AgroMercApp` entre las líneas 3 y 10 gracias a `UserCreationForm`.
```python
from django.contrib.auth.forms import AuthenticationForm, UserCreationForm

class UserSignUpForm(UserCreationForm):
    class Meta:
        model = UserModel
        fields = ['username', 'email', 'password1', 'password2', 'fullname', 'fullLastName', 'idNumber', 'phoneNumber', 'userType']
```
# 8. Pantallazos
![image](https://github.com/user-attachments/assets/f8c51228-eb48-490e-bd09-d63593ed71b6)
![image](https://github.com/user-attachments/assets/41b8ab73-7a58-49c7-b05b-5077d313ca42)
![image](https://github.com/user-attachments/assets/a2296bd6-6326-48db-b54f-c94264f083bc)
![image](https://github.com/user-attachments/assets/637fb299-d841-4e6d-a0a6-32dc011c2b77)
