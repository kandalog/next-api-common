FROM node:22.20.0-bullseye

WORKDIR /usr/src/app

ENV HOSTNAME=0.0.0.0

COPY ./frontend/package*.json ./

RUN npm install -g npm &&  npm install
# 本番環境用の場合
# RUN npm install --only=production

COPY ./frontend ./

CMD ["npm", "run", "dev"]

