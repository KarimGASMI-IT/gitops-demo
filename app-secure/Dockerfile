
# Étape 1 : installer les dépendances
FROM node:20-alpine3.22 AS build

WORKDIR /app

COPY package.json ./
RUN npm install --omit=dev

COPY app.js ./

# Étape 2 : préparer l'image finale
FROM node:20-alpine3.22

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm \
              /usr/local/lib/node_modules/corepack \
              /opt/yarn-v1.22.22 \
              /usr/local/bin/npm \
              /usr/local/bin/npx \
              /usr/local/bin/corepack \
              /usr/local/bin/yarn \
              /usr/local/bin/yarnpkg

WORKDIR /app

COPY --from=build --chown=node:node /app/ ./

USER node

EXPOSE 3000

CMD ["node", "app.js"]
