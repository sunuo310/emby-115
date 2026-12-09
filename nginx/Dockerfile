# syntax=docker/dockerfile:1

FROM nginx:1.27-alpine

RUN rm -f /etc/nginx/conf.d/default.conf

COPY conf/nginx.conf /etc/nginx/nginx.conf
COPY conf/conf.d/emby115.conf /etc/nginx/conf.d/emby115.conf

# 构建时校验配置语法，语法错误直接让构建失败
RUN nginx -t

EXPOSE 80

STOPSIGNAL SIGQUIT

CMD ["nginx", "-g", "daemon off;"]
