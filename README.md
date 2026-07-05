# BentoPDF Docker Setup

Edita, Une y Manipula PDFs con Privacidad Total 📄🔒

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/bento-pdf-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/lswat/bentopdf)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/LSWatch/bentopdf/blob/main/LICENSE)

## 📋 Descripción general

BentoPDF es una suite de herramientas para editar, unir y manipular archivos PDF que se ejecuta totalmente en el lado del cliente (client-side). Esto significa que una vez que la aplicación se carga en tu navegador, todo el procesamiento ocurre en tu propio dispositivo, garantizando **privacidad total** ya que ningún documento abandona tu máquina ni se envía a servidores externos.

Desplegar BentoPDF con Docker nos permite tener esta poderosa herramienta siempre disponible en nuestra red local de forma rápida y sencilla, lista para usar en cuestión de segundos.

## ✨ Características principales

- **Unir PDFs (Merge)**: Combina varios documentos en un único archivo PDF.
- **Dividir PDFs (Split)**: Extrae páginas específicas o rangos de un documento.
- **Rotar PDFs (Rotate)**: Corrige la orientación de documentos escaneados o mal orientados.
- **Reordenar páginas (Reorder)**: Arrastra y suelta para cambiar el orden de las páginas fácilmente.
- **Interfaz moderna y limpia**: Diseño intuitivo que no requiere configuración previa.
- **Totalmente privado**: Procesamiento 100% local en el navegador, ningún dato se envía a servidores externos.
- **Ligero y rápido**: Consumo mínimo de recursos, ideal para NAS, Raspberry Pi o servidores caseros.
- **Sin registros ni usuarios**: Acceso directo sin necesidad de crear cuentas o iniciar sesión.
- **Fácil de actualizar**: Simplemente ejecuta `docker compose pull && docker compose up -d`.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Puerto 3000 disponible (o configurable según necesidades)
- Espacio en disco mínimo (la imagen es muy ligera)

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
services:
  bentopdf:
    container_name: bentopdf
    image: lswat/bentopdf:latest # O la imagen oficial disponible
    ports:
      - "3000:3000"
    restart: unless-stopped
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

## ⚙️ Configuración

BentoPDF está diseñado para ser una herramienta de "configuración cero". No requiere bases de datos, archivos de configuración complejos ni credenciales de usuario.

### Acceso inicial

Una vez que el contenedor esté ejecutándose, accede a la herramienta mediante:
```
http://IP-DE-TU-SERVIDOR:3000
```

La interfaz se cargará inmediatamente y estarás listo para comenzar a trabajar con tus PDFs.

### Personalización (opcional)

Aunque BentoPDF funciona perfectamente fuera de la caja, si deseas personalizar aspectos como el puerto o el nombre del contenedor, puedes modificar el archivo `docker-compose.yml`:
- Cambia `"3000:3000"` por `"TU_PUERTO:3000"` si necesitas usar otro puerto
- Modifica `container_name` si deseas un nombre diferente para tu contenedor

## 🚀 Primeros pasos

1. **Crear el directorio y el archivo docker-compose.yml**
   ```bash
   mkdir bento-pdf-docker && cd bento-pdf-docker
   nano docker-compose.yml   # pega el contenido de arriba
   ```

2. **Iniciar el contenedor**
   ```bash
   docker compose up -d
   ```

3. **Acceder a la interfaz**
   Abre tu navegador y ve a `http://<ip-de-tu-servidor>:3000`
   - Verás una interfaz limpia y moderna lista para usar
   - Arrastra tus PDFs directamente a la ventana o usa los botones para seleccionar archivos

4. **Comenzar a editar**
   - **Unir PDFs**: Selecciona múltiples archivos y haz clic en "Merge"
   - **Dividir PDFs**: Sube un documento, especifica qué páginas extraer y haz clic en "Split"
   - **Rotar PDFs**: Selecciona el ángulo de rotación (90°, 180°, 270°) y aplica
   - **Reordenar páginas**: Arrastra las miniaturas de página a la posición deseada

## 💡 Casos de uso

- **Gestión de documentos legales**: Une contratos, anexos y addendums sin enviar datos sensibles a terceros.
- **Procesamiento de facturas**: Divide lotes de facturas en documentos individuales para contabilidad.
- **Preparación de presentaciones**: Reorganiza páginas de PDFs escaneados para crear materiales de estudio.
- **Optimización de archivos**: Elimina páginas innecesarias de manuales o guías extensas.
- **Uso educativo**: Herramienta segura para estudiantes que necesitan manipular documentos sin riesgo de exposición de datos.
- **Entornos corporativos**: Solución interna para departamentos que manejan información confidencial.

## 🔒 Privacidad y seguridad

Como BentoPDF opera totalmente en el lado del cliente:
- **Nunca se envían tus documentos a servidores externos**
- **Todo el procesamiento ocurre en tu navegador o dispositivo local**
- **No se crean registros de actividad ni se almacenan metadatos de tus archivos**
- **Ideal para información sensible, confidencial o sujeta a regulaciones de protección de datos**

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar el servicio
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Copia de seguridad y restauración
Dado que BentoPDF no almacena datos persistentes (todo ocurre en memoria del navegador), **no es necesario realizar copias de seguridad de datos de la aplicación**. Solo necesitarías respaldar tus archivos PDF originales, que presumably ya tienes almacenados en otro lugar.

## 📝 Licencia

Este proyecto se basa en [BentoPDF](https://github.com/LSWatch/bentopdf) que está licenciado bajo la [MIT License](https://github.com/LSWatch/bentopdf/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [BentoPDF en Docker: Edita, Une y Manipula PDFs con Privacidad Total en Local usando tu navegador](https://genbyte.blogspot.com/2026/02/bentopdf-en-docker-edita-une-y-manipula.html)