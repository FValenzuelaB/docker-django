# Trabajar con docker-compose y Django

1. crear archivo llamado docker-compose.yml y dentro agregar: 
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: ["sh", "/entrypoint.sh"]          # montaremos este script
    environment:
      DJANGO_DEBUG: "1"
      ALLOWED_HOSTS: "*"
    # Evita problemas de permisos en Linux/Codespaces
    user: "${UID:-1000}:${GID:-1000}"
    volumes:
      - ./backend/app:/code                    # código del proyecto
      - ./backend/entrypoint.sh:/entrypoint.sh:ro  # script de arranque
    ports:
      - "8000:8000"

2. installar extensión container tools

3. Crear archivo Dockerfile con el siguiente codigo dentro:
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1\
    PYTHONUNBUFFERED=1

WORKDIR /code
COPY requirements.txt /code/
RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000


4. Crear archivo entrypoint.sh y el codigo:
#!/usr/bin/env sh
set -e
cd /code

if [ -f "manage.py" ]; then
    echo "✓ Proyecto detectado. Aplicando migraciones..."
    python manage.py migrate --noinput
else
    echo "✗ No se encontró manage.py en /code."
    echo "  Crea el proyecto con:"
    echo "  docker-compose run --rm backend django-admin startproject app /code"
    exit 1
fi

# Servidor de desarrollo
python manage.py runserver 0.0.0.0:8000

5. Mover archivos Dockerfile, requirements y entryppoint a carpeta backend

6. En terminal usar:
mkdir -p backend/app
docker-compose build
docker-compose run --rm backend django-admin startproject app /code
docker-compose run --rm backend python manage.py startapp productos

7. En backend/app/app/settings.py
agregar la app productos
agregar la app rest_framework

8. crear un modelo y realizar la migración mediante:
docker-compose run --rm backend python manage.py makemigrations
docker-compose run --rm backend python manage.py migrate

9. En la carpeta de producto crear archivo serializers.py y se crea codigo para el modelo de productos.
from rest_framework import serializers
from .models import Producto

class ProductoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Producto
        fields = "__all__"

    def validate_precio(self, value):
        """
        Valida que el precio sea mayor a 0.
        """
        if value <= 0:
            raise serializers.ValidationError("El precio debe ser mayor a 0")
        return value

10. En views.py se debe agregar el codigo:
from rest_framework.viewsets import ModelViewSet
from .models import Producto
from .serializers import ProductoSerializer


class ProductoViewSet(ModelViewSet):
    """
    CRUD para Producto.

    Rutas (Router):
    - GET/POST    /api/productos/
    - GET/PUT/PATCH/DELETE    /api/productos/{id}/
    """
    queryset = Producto.objects.all().order_by('-creado')
    serializer_class = ProductoSerializer

    # Filtro simple por nombre: ?q=<valor>
    def get_queryset(self):
        qs = super().get_queryset()
        q = self.request.query_params.get('q')
        if q:
            qs = qs.filter(nombre__icontains=q)
        return qs