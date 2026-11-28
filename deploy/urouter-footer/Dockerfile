# Footer assets only. The root Dockerfile remains the normal full build.
FROM isp64ffxlckoakugptpl3bm6:1eac4fa7cf9d1641ec1ebdd694d9b7ee51957524
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public dash d8c9b510f63b27b7 && rm /tmp/patch-urouter-footer.cjs
USER node
