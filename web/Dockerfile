# The portal: the web app, served by nginx, which passes /api and /health on
# to the DSP server at DSP_API_URL. Build from this folder:
#
#   docker build -t carp-dsp-portal-web web

FROM node:22-alpine AS build
RUN corepack enable

WORKDIR /web
COPY package.json pnpm-lock.yaml* ./
RUN pnpm install --frozen-lockfile

COPY . ./
RUN pnpm build

FROM nginx:1.27-alpine

# The nginx image fills these in from the environment at start.
ENV DSP_API_URL=http://dsp-server:8080 \
    DSP_RESOLVER=127.0.0.11
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /web/build/ /usr/share/nginx/html/

EXPOSE 80

# Checks this image only; the server has its own check.
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
