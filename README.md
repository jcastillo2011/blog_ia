# Blog de Noticias - Django

Un sistema completo de blog de noticias desarrollado en Django con sistema de autenticación y permisos.

## Características

- **CRUD completo** para noticias (Crear, Leer, Actualizar, Eliminar)
- **Sistema de autenticación** (registro, login, logout)
- **Control de permisos**: Solo el autor puede editar/eliminar sus noticias
- **Interfaz responsive** con Bootstrap 5
- **Paginación** de noticias
- **Panel de administración** de Django

## Estructura del Proyecto

```
blog_ia/
├── blog_noticias/          # Configuración del proyecto
│   ├── settings.py         # Configuraciones
│   ├── urls.py            # URLs principales
│   └── wsgi.py
├── noticias/              # Aplicación principal
│   ├── models.py          # Modelo Post
│   ├── views.py           # Vistas CRUD
│   ├── forms.py           # Formularios
│   ├── urls.py            # URLs de la app
│   └── admin.py           # Configuración admin
├── templates/             # Templates HTML
│   ├── base.html          # Template base
│   ├── noticias/          # Templates de noticias
│   └── registration/      # Templates de autenticación
├── requirements.txt       # Dependencias
└── manage.py             # Comando Django
```

## Instalación y Configuración

### 1. Activar el entorno virtual
```bash
blog_env\Scripts\activate
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Crear superusuario (opcional)
```bash
python manage.py createsuperuser
```

### 4. Ejecutar el servidor
```bash
python manage.py runserver
```

## Uso del Sistema

### Acceso Público
- **Página principal**: `http://127.0.0.1:8000/` - Ver todas las noticias
- **Detalle de noticia**: Clic en cualquier título para ver el contenido completo

### Usuarios Registrados
- **Registro**: `http://127.0.0.1:8000/register/`
- **Login**: `http://127.0.0.1:8000/login/`
- **Crear noticia**: Botón "Nueva Noticia" (solo usuarios autenticados)
- **Editar/Eliminar**: Solo disponible para el autor de cada noticia

### Panel de Administración
- **Admin**: `http://127.0.0.1:8000/admin/`
- Gestión completa de usuarios y noticias

## Modelo de Datos

### Post (Noticia)
- `titulo`: CharField(200) - Título de la noticia
- `cuerpo`: TextField - Contenido completo
- `autor`: ForeignKey(User) - Autor de la noticia
- `fecha_creacion`: DateTimeField - Fecha de creación automática
- `fecha_actualizacion`: DateTimeField - Fecha de última actualización

## Funcionalidades Implementadas

### Sistema de Permisos
- **Lectura**: Todos los usuarios (autenticados y anónimos)
- **Creación**: Solo usuarios autenticados
- **Edición/Eliminación**: Solo el autor de la noticia

### Vistas Implementadas
- `PostListView`: Lista paginada de noticias
- `PostDetailView`: Detalle completo de una noticia
- `PostCreateView`: Crear nueva noticia (requiere login)
- `PostUpdateView`: Editar noticia (solo autor)
- `PostDeleteView`: Eliminar noticia (solo autor)

### Sistema de Autenticación
- Registro de nuevos usuarios
- Login/Logout
- Redirecciones automáticas
- Mensajes de confirmación

## Tecnologías Utilizadas

- **Backend**: Django 5.2.7
- **Frontend**: Bootstrap 5.1.3
- **Base de datos**: SQLite (desarrollo)
- **Autenticación**: Sistema integrado de Django

## Buenas Prácticas Implementadas

- **Separación de responsabilidades**: Modelos, vistas, formularios y templates separados
- **Vistas basadas en clases**: Uso de CBV para mayor reutilización
- **Mixins de permisos**: LoginRequiredMixin, UserPassesTestMixin
- **Templates reutilizables**: Template base con bloques
- **Formularios con validación**: Django Forms con estilos Bootstrap
- **Mensajes de usuario**: Sistema de mensajes para feedback
- **URLs organizadas**: Separación de URLs por aplicación
- **Configuración segura**: Configuraciones apropiadas para desarrollo

## Comandos Útiles

```bash
# Activar entorno virtual
blog_env\Scripts\activate

# Ejecutar servidor de desarrollo
python manage.py runserver

# Crear migraciones
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Acceder al shell de Django
python manage.py shell
```