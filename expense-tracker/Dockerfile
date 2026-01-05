FROM node:18-alpine

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
COPY package*.json ./
RUN npm install --production

# Copy source
COPY . .

ENV NODE_ENV=production
EXPOSE 5002

CMD ["node", "server.js"]
# Use Node LTS
FROM node:20-alpine

# Create app directory
WORKDIR /app

# Install dependencies first (better caching)
COPY package*.json ./
RUN npm install --omit=dev

# Copy the rest of the app
COPY . .

# Environment
ENV NODE_ENV=production

# The app listens on 5002 (from server.js)
EXPOSE 5002

# Start the app
CMD ["npm", "start"]
