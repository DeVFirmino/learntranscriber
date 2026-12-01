# Serves the presentation site as static files. Railway builds this with `site` as the root directory.
# The stable nginx line, pinned to one image by digest so every build serves the same bytes; Dependabot proposes the
# next one.
FROM nginx:1.30.8-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY . /usr/share/nginx/html
RUN rm /usr/share/nginx/html/nginx.conf /usr/share/nginx/html/security-headers.conf
EXPOSE 8080
