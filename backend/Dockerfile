# syntax=docker/dockerfile:1

FROM node:18-alpine AS deps
WORKDIR /usr/src/app

# Copy dependency manifests first for better cache reuse.
COPY package*.json ./

# Install all dependencies, including devDependencies for the build.
RUN npm install

FROM node:18-alpine AS build
WORKDIR /usr/src/app

COPY --from=deps /usr/src/app/node_modules ./node_modules
COPY . .

# Build the NestJS application into dist/.
RUN npm run build

FROM node:18-alpine AS production
WORKDIR /usr/src/app

# Set production mode and reduce image size.
ENV NODE_ENV=production

COPY package*.json ./
RUN npm install --production

COPY --from=build /usr/src/app/dist ./dist

# Use a non-root user for runtime.
USER node

EXPOSE 3000
CMD ["node", "dist/main.js"]

