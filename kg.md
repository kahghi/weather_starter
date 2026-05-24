# Download NodeJs

## run with volume mount

docker run -it --mount type=bind,source="${PWD}",target=/app -p 1355:1355 -it --rm --entrypoint sh node:24-slim

cd app
npm install
npm run dev

# Docker has specific installation instructions for each operating system.

# Please refer to the official documentation at https://docker.com/get-started/

# Pull the Node.js Docker image:

docker pull node:24-slim

# Create a Node.js container and start a Shell session:

docker run -it --rm --entrypoint sh node:24-slim

# Verify the Node.js version:

node -v # Should print "v24.16.0".

# Verify npm version:

npm -v # Should print "11.13.0".
