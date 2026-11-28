# Footer assets only. The root Dockerfile remains the normal full build.
FROM isp64ffxlckoakugptpl3bm6:8fc72ac66d9246792c90d30ae78b39c816db4bd6
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public dash 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER node
