# 构建上下文需为仓库根目录（见 docker-compose.yml 的 context: .）

# 阶段1: 构建依赖
FROM node:20-alpine AS deps
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@latest --activate
COPY apps/server/package.json apps/server/pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile --prod

# 阶段2: 运行镜像
FROM node:20-alpine AS final
WORKDIR /app/server
COPY --from=deps /app/node_modules ./node_modules
COPY apps/server/package.json ./
COPY apps/server/src/ ./src/
# 显式放到 /app/version.json，与 config/version.js 的候选路径一致
COPY version.json /app/version.json
RUN mkdir -p data logs

EXPOSE 3000
CMD ["sh", "-c", "node src/database/init.js && node src/app.js"]
