
# Use Node.js 20 lightweight image
FROM node:20-alpine

# Set production environment
ENV NODE_ENV=production

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm install --omit=dev

# Copy backend source code
COPY src ./src
COPY db ./db

# Backend port
EXPOSE 3000

# Run as non-root user
USER 1000

# Start backend
CMD ["npm", "start"]
