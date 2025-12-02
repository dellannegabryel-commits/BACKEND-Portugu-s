FROM nginx:alpine

# apaga o index padrão do nginx (opcional, mas ajuda)
RUN rm -rf /usr/share/nginx/html/*

# copia TODOS os teus HTML para a pasta padrão do nginx
COPY html/ /usr/share/nginx/html/

# usa sua config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80