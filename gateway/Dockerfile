
FROM nginx:1.31.10-alpine AS nginx

# Remove default Nginx static files and configuration
RUN rm -rf /usr/share/nginx/html/* \
    /etc/nginx/conf.d/default.conf

# Copy custom Nginx gateway  configuration into the image
COPY gateway/default.conf /etc/nginx/conf.d/default.conf

# Grant file owvership to the unpriviledged Nginx user
# Nginx needs write access to its temporary files and PID file
RUN touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown nginx:nginx /var/run/nginx.pid

    # Run Nginx without root priviledge
    USER nginx 

    # HTTP port used by the gateway
    EXPOSE 8080

    # Built-in healthcheck for container orchestation and load balancers
    # healthcheck for Nginx gateway, whether it responds successfully
    HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1:8080/health || exit 1

    # Keep Nginx running in the foreground as the container's main process
    CMD ["nginx", "-g", "daemon off;"]

