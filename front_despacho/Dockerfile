# ============================================================
# Etapa 1: Build - Compilar la app React con Vite
# ============================================================
FROM node:20-alpine AS build

WORKDIR /app

# Copiar dependencias primero (mejor cache de capas)
COPY package.json package-lock.json ./

# Instalar dependencias
RUN npm ci

# Copiar el resto del código
COPY . .

# Compilar la app para producción
RUN npm run build

# ============================================================
# Etapa 2: Producción - Servir con Nginx (imagen mínima)
# ============================================================
FROM nginx:1.25-alpine

# Copiar archivos compilados desde la etapa anterior
COPY --from=build /app/dist /usr/share/nginx/html

# Copiar configuración personalizada de nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
