FROM node:24-alpine
COPY . /opt/
WORKDIR /opt
RUN npm install && npm run build
RUN apk update && apk add apache2
RUN rm -rf /var/www/localhost/htdocs/*
RUN cp -rf dist/* /var/www/localhost/htdocs
RUN echo "ServerName localhost" >> /usr/local/apache2/conf/httpd.conf
EXPOSE 80
ENTRYPOINT ["httpd","-D","FOREGROUND"]
