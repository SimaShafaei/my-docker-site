# 1. Base image
FROM nginx:1.29.2

# 2. Metadata
LABEL maintainer="simaShafaeio@example.com"

# 3. Remove existing files
RUN rm -rf /usr/share/nginx/html

# 4. Copy new content
COPY static /usr/share/nginx/html

# 7. Expose port
EXPOSE 5000

