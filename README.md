# 📚 Biblioteca Django - Sistema de Gestión Bibliotecaria

Sistema completo de gestión bibliotecaria con Django, Bootstrap 5, MySQL, API REST y sistema de autenticación.

---

## 🚀 Inicio Rápido

```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/biblioteca-django.git
cd biblioteca-django

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Configurar base de datos
mysql -u root -p
CREATE DATABASE biblioteca_db;
exit

# Crear archivo .env
SECRET_KEY=tu-clave-secreta
DEBUG=True
DB_NAME=biblioteca_db
DB_USER=root
DB_PASSWORD=tu_password
DB_HOST=localhost
DB_PORT=3306

# Migrar base de datos
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Iniciar servidor
python manage.py runserver
```

Acceder a: **http://localhost:8000**

---

## ✨ Características

- ✅ Gestión completa de Libros, Autores, Categorías y Editoriales
- ✅ Sistema de Préstamos
- ✅ Búsqueda Avanzada con múltiples filtros
- ✅ Dashboard con Estadísticas
- ✅ **API REST** con Django REST Framework
- ✅ **Sistema de Autenticación** (Registro, Login, Perfil)
- ✅ Diseño Responsivo con Bootstrap 5

---

## 🌐 API REST

Base URL: `http://localhost:8000/api/`

### Endpoints Principales

```
GET    /api/libros/                    # Lista de libros
GET    /api/libros/disponibles/        # Libros disponibles
GET    /api/libros/destacados/         # Libros mejor calificados
GET    /api/autores/                   # Lista de autores
GET    /api/autores/top_autores/       # Top 10 autores
GET    /api/categorias/                # Lista de categorías
GET    /api/editoriales/               # Lista de editoriales
GET    /api/prestamos/                 # Lista de préstamos
```

### Filtros Disponibles

```bash
# Buscar libros
/api/libros/?search=python

# Filtrar por estado
/api/libros/?estado=disponible

# Filtrar por categoría
/api/libros/?categoria=1

# Filtrar por precio
/api/libros/?precio_min=100&precio_max=500
```

---

## 🔐 Autenticación

- `/registro/` - Crear cuenta nueva
- `/login/` - Iniciar sesión
- `/perfil/` - Ver perfil de usuario (requiere login)
- `/logout/` - Cerrar sesión
- `/estadisticas/` - Dashboard (requiere login)

---

## 🛠️ Tecnologías

- Django 4.2
- Django REST Framework 3.14
- MySQL 8.0
- Bootstrap 5.3
- Python 3.10+
- JavaScript ES6

---

## 📁 Estructura

```
biblioteca_django/
├── biblioteca_project/     # Configuración
├── libros/                 # App principal
│   ├── models.py          # Modelos
│   ├── views.py           # Vistas web
│   ├── api_views.py       # Vistas API
│   ├── serializers.py     # Serializers
│   ├── forms.py           # Formularios
│   └── auth_views.py      # Autenticación
├── templates/             # Templates HTML
├── static/                # CSS, JS, imágenes
├── media/                 # Archivos subidos
└── requirements.txt       # Dependencias
```

---

## 📦 Dependencias

```txt
Django==4.2
djangorestframework==3.14.0
django-environ==0.12.0
mysqlclient==2.2.7
pillow==12.1.0
```

---

## 🚢 Despliegue (PythonAnywhere)

1. Subir código a PythonAnywhere
2. Crear base de datos MySQL
3. Configurar `.env` con credenciales de producción
4. Ejecutar: `python manage.py migrate`
5. Ejecutar: `python manage.py collectstatic`
6. Configurar WSGI
7. Reload web app

URL: `https://ruizvegaluis.pythonanywhere.com`

---

## 📝 Licencia

MIT License - Ver `LICENSE` para más detalles.

---

## 👤 Autor

**Luis Antonio Ruiz Vega**
- GitHub: [@RuizVegaUTH](https://github.com/RuizVegaUTH)
- Email: a24311087@uthermosillo.edu.mx

---

**Desarrollado con ❤️ usando Django**
