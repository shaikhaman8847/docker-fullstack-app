# Base image - Node.js lightweight version
FROM node:20-alpine

# Set working directory inside container
WORKDIR /app

# Copy package files first (for faster builds)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy rest of the backend code
COPY . .

# Expose port 5000
EXPOSE 5000

# Start the server
CMD ["node", "index.js"]