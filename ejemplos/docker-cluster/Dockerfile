# Ejemplo ilustrativo basado en el componente formativo SENA:
# "Tecnologías de virtualización: desde servidores hasta contenedores" (2024)
# Construcción automatizada de imagen Ubuntu con servidor Apache en el puerto 80.

FROM ubuntu:24.04

LABEL maintainer="Ronald Fabian Mendoza Rodriguez y Juan Sebastian Avila"
LABEL description="Servicio web Apache contenedorizado de ejemplo para despliegue en cluster"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]
