# Serves the presentation site as static files. Railway builds this with `site` as the root directory.
# The stable nginx line, pinned to one image by digest so every build serves the same bytes; Dependabot proposes the
# next one.
FROM nginx:1.30.9-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY . /usr/share/nginx/html
RUN rm /usr/share/nginx/html/nginx.conf /usr/share/nginx/html/security-headers.conf
EXPOSE 8080
