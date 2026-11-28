# Footer assets only. The root Dockerfile remains the normal full build.
FROM isp64ffxlckoakugptpl3bm6:6594f2a37d53a139089ccc6c645794b36c95eba2
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public dash 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER node
