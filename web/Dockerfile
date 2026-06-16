# Custom nginx image with our HTML page
FROM nginx:alpine

# Copy our HTML to nginx's default serving directory
COPY index.html /usr/share/nginx/html/index.html

# nginx serves on port 80 by default
EXPOSE 80

# nginx:alpine already has CMD ["nginx", "-g", "daemon off;"]
