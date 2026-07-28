# N8N Auto-alojado

Este repositorio es un paquete de inicio para obtener una instancia de [N8N](https://n8n.io) auto-alojada con:
- Una configuración contenedorizada (docker)
- Certificado TLS automático de [Let's Encrypt](https://letsencrypt.org)
- Autenticación básica
- Un flujo de trabajo de exportación/importación para exportar/importar los flujos de trabajo y credenciales actuales a carpetas locales
- Una clave de cifrado persistente para mantener sus credenciales aunque pierda su contenedor

## Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/7PH/n8n-self-hosted.git
cd n8n-self-hosted

# 2. Copiar `.env.template` a `.env` y ajustar las variables de entorno
#    En particular, asegúrese de que `N8N_ENCRYPTION_KEY` esté configurada
cp .env.template .env

# 3. Ejecutar `docker compose up`
docker compose up
```
