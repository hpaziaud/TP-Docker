FROM node:alpine
WORKDIR /app
COPY . .
RUN npm install express redis@3
EXPOSE 80
CMD ["node", "webui.js"]
