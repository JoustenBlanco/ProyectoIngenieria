

```bash

          _____                    _____                    _____                    _____            _____                    _____          
         /\    \                  /\    \                  /\    \                  /\    \          /\    \                  /\    \         
        /::\    \                /::\    \                /::\    \                /::\____\        /::\    \                /::\    \        
       /::::\    \              /::::\    \              /::::\    \              /:::/    /       /::::\    \              /::::\    \       
      /::::::\    \            /::::::\    \            /::::::\    \            /:::/    /       /::::::\    \            /::::::\    \      
     /:::/\:::\    \          /:::/\:::\    \          /:::/\:::\    \          /:::/    /       /:::/\:::\    \          /:::/\:::\    \     
    /:::/__\:::\    \        /:::/__\:::\    \        /:::/__\:::\    \        /:::/    /       /:::/__\:::\    \        /:::/__\:::\    \    
   /::::\   \:::\    \      /::::\   \:::\    \      /::::\   \:::\    \      /:::/    /        \:::\   \:::\    \      /::::\   \:::\    \   
  /::::::\   \:::\    \    /::::::\   \:::\    \    /::::::\   \:::\    \    /:::/    /       ___\:::\   \:::\    \    /::::::\   \:::\    \  
 /:::/\:::\   \:::\____\  /:::/\:::\   \:::\    \  /:::/\:::\   \:::\    \  /:::/    /       /\   \:::\   \:::\    \  /:::/\:::\   \:::\____\ 
/:::/  \:::\   \:::|    |/:::/  \:::\   \:::\____\/:::/__\:::\   \:::\____\/:::/____/       /::\   \:::\   \:::\____\/:::/  \:::\   \:::|    |
\::/   |::::\  /:::|____|\::/    \:::\  /:::/    /\:::\   \:::\   \::/    /\:::\    \       \:::\   \:::\   \::/    /\::/    \:::\  /:::|____|
 \/____|:::::\/:::/    /  \/____/ \:::\/:::/    /  \:::\   \:::\   \/____/  \:::\    \       \:::\   \:::\   \/____/  \/_____/\:::\/:::/    / 
       |:::::::::/    /            \::::::/    /    \:::\   \:::\    \       \:::\    \       \:::\   \:::\    \               \::::::/    /  
       |::|\::::/    /              \::::/    /      \:::\   \:::\____\       \:::\    \       \:::\   \:::\____\               \::::/    /   
       |::| \::/____/               /:::/    /        \:::\   \::/    /        \:::\    \       \:::\  /:::/    /                \::/____/    
       |::|  ~|                    /:::/    /          \:::\   \/____/          \:::\    \       \:::\/:::/    /                  ~~          
       |::|   |                   /:::/    /            \:::\    \               \:::\    \       \::::::/    /                               
       \::|   |                  /:::/    /              \:::\____\               \:::\____\       \::::/    /                                
        \:|   |                  \::/    /                \::/    /                \::/    /        \::/    /                                 
         \|___|                   \/____/                  \/____/                  \/____/          \/____/                                  
                                                                                                                  

```

Plataforma web para registrar y consultar la asistencia de los estudiantes a clases en el **Liceo San Pedro (LSP)** de Pérez Zeledón.
 
Este repositorio contiene el proyecto de Ingeniería de Sistemas (I, II y III) de **Sebastián Granados Barrantes** y **Jousten Blanco Fonseca**, de la Universidad Nacional de Costa Rica (UNA). Ambos se graduaron de la carrera en 2025.
 
## Descripción
 
El sistema permite registrar en tiempo real la asistencia de cada estudiante a sus clases y, después, generar reportes de asistencia de un estudiante en una clase específica o de una sección en una clase específica.
 
## Características
 
- Control de asistencia a clases
- Reportes de asistencia por estudiante, clase y sección
- Actualización en tiempo real
- Manejo de alertas tempranas
- Notificaciones por correo electrónico
 
## Tecnologías
 
| Capa | Tecnologías |
| --- | --- |
| Cliente | React, TypeScript, TailwindCSS, Zustand |
| Servidor | Next.js, Node.js, Prisma |
| Base de datos | PostgreSQL |
| Despliegue | AWS (EC2, RDS) y Vercel |
 
## Requisitos previos
 
- Node.js (versión LTS)
- npm
- Una base de datos PostgreSQL accesible
 
## Ejecutar localmente
 
1. Clonar el repositorio:
 
   ```bash
   git clone https://github.com/JoustenBlanco/ProyectoIngenieria.git
   ```
 
2. Entrar a la carpeta del proyecto:
 
   ```bash
   cd ProyectoIngenieria
   ```
 
3. Instalar las dependencias:
 
   ```bash
   npm install
   ```
 
4. Crear el archivo `.env` en la raíz del proyecto con las variables de entorno necesarias. Como mínimo, la conexión a la base de datos:
 
   ```env
   DATABASE_URL="postgresql://USUARIO:CONTRASEÑA@HOST:5432/NOMBRE_BD"
   # TODO: agregar aquí las demás variables que use el proyecto (por ejemplo, las del envío de correos)
   ```
 
5. Aplicar el esquema de Prisma a la base de datos:
 
   ```bash
   npx prisma migrate dev
   ```
 
6. Iniciar el servidor de desarrollo:
 
   ```bash
   npm run dev
   ```
 
   La aplicación queda disponible en `http://localhost:3000`.
 
Para producción:
 
```bash
npm run build
npm run start
```
 
## Autores
 
- **Sebastián Granados Barrantes** — [@SebastianGranadosBarrantes](https://github.com/SebastianGranadosBarrantes)
- **Jousten Blanco Fonseca** — [@JoustenBlanco](https://github.com/JoustenBlanco)
 
Proyecto desarrollado en la Universidad Nacional de Costa Rica (UNA), carrera de Ingeniería en Sistemas de la Información.
 
