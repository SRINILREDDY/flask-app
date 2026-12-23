FROM nginx:alpine

COPY nginx/default.conf /etc/nginx/conf.d/default.conf

COPY --chmod=644 html/index.html /usr/share/nginx/html/index.html

EXPOSE 80
