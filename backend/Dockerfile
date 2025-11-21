# Stage 1: Build and install dependencies
FROM node:18-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ONLY production dependencies
# 'npm ci' is faster and more reliable than 'npm install'
RUN npm install --only=production

# Stage 2: Production image using Distroless
# gcr.io/distroless/nodejs18-debian12 contains only nodejs and glibc
FROM gcr.io/distroless/nodejs18-debian12 AS production

# Set working directory
WORKDIR /app

# Set environment to production
ENV NODE_ENV=production

# Copy dependencies from builder stage
COPY --from=builder /app/node_modules ./node_modules

# Copy application source code
COPY . .

# Expose port 5000
EXPOSE 5000

# Use non-root user (Distroless images have a 'nonroot' user by default)
# UID 65532 is the default nonroot user in distroless
USER nonroot:nonroot

# Start the application directly with node
# Note: npm is NOT available in distroless
CMD ["server.js"]

