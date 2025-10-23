
# Clase 1 - Introducción a Containers y Docker

## Objetivo

Desplegar un servidor web con usando Docker.

## Desarrollo

### 1. Ejecutar el container

\`\`\`bash
docker run -d -p 8081:80 --name mi-apache httpd:latest
\`\`\`

**Explicación:** Este comando crea y ejecuta un container con Apache HTTP Server en segundo plano (-d), mapeando el puerto 8081 de mi máquina al puerto 80 del container.

**Salida:**
\`\`\`
fcb38bafb7f40d46979a0acbf5e076992f4e7699df1974f55f6eb142846445c9
\`\`\`

### 2. Verificar que está corriendo

\`\`\`bash
docker ps
\`\`\`

**Screenshot:**

![Container corriendo](screenshots/docker-ps-apache.png)

### 3. Acceder desde el navegador

Accedí a `http://localhost:8080` y obtuve:

![Nginx funcionando](screenshots/apache-browser.png)

### 4. Verificar logs del container

\`\`\`bash
docker logs mi-apache
\`\`\`

**Explicación:** Muestra los logs generados por la aplicación dentro del container,
En Apache, muestra mensajes de inicialización y posibles errores

**Screenshot:**

![Container corriendo](screenshots/apache-logs.png)

### 5. Probar con curl

\`\`\`bash
curl http://localhost:8081
\`\`\`

**Explicación:** Verifica que el servidor responde correctamente a nivel de red

**Screenshot:**

![Container corriendo](screenshots/apache-curl.png)

### 6. Detener y eliminar el container

\`\`\`bash
docker stop mi-apache
docker rm mi-apache
\`\`\`

**Explicación:** docker stop: Detiene el container gracefully, permitiendo que los procesos terminen correctamente

docker rm: Elimina el container del sistema (requiere que esté detenido primero)

**Screenshot:**

![Container corriendo](screenshots/container-removed.png)


## Conclusiones

¿Qué aprendí?

La facilidad de desplegar servicios complejos con un solo comando
Cómo Docker abstrae la configuración del sistema mediante containers
La importancia del mapeo de puertos para acceder a servicios en containers
El ciclo de vida completo de un container: crear, verificar, usar y eliminar