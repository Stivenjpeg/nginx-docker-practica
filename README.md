# Servidor Web Nginx con Docker Compose

Práctica: levantar un servidor web Nginx de forma local usando Docker Compose,
sirviendo una página estática "Hola Mundo".

## Estructura del proyecto

```
nginx-docker-practica/
├── docker-compose.yml
├── README.md
└── src/
    └── index.html
```

## Cómo ejecutarlo

1. Levantar el contenedor en segundo plano:

   ```bash
   docker compose up -d
   ```

2. Abrir en el navegador:

   ```
   http://localhost:8080
   ```

3. Verificar que el contenedor está corriendo:

   ```bash
   docker compose ps
   ```

4. Detener y eliminar el contenedor:

   ```bash
   docker compose down
   ```

## Detalles técnicos

- Imagen: `nginx:latest`
- Puerto del host: `8080` -> puerto del contenedor `80`
- Volumen: la carpeta local `./src` se monta en `/usr/share/nginx/html`
  (directorio por defecto desde donde Nginx sirve los archivos).

---
Stiven - ITLA
