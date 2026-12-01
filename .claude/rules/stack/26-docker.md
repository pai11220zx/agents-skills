---
paths:
  - "**/Dockerfile*"
  - "**/*.dockerfile"
  - "**/{compose,docker-compose}*.{yml,yaml}"
  - "**/.dockerignore"
---
# Docker — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Docker ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Build context and .dockerignore](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#01-build-context-and-dockerignore)** — The build context is part of the input to your image, so review what files are allowed into it.
- [ ] **[Base images and tag pinning](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#02-base-images-and-tag-pinning)** — A base image is a dependency; review it with the same care as package versions.
- [ ] **[Layer cache and dependency order](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#03-layer-cache-and-dependency-order)** — Docker cache follows instruction order, so dependency files should usually be copied before application source.
- [ ] **[Multi-stage builds](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#04-multi-stage-builds)** — Multi-stage builds reduce final image size and separate build concerns from runtime concerns.
- [ ] **[COPY, ADD, and WORKDIR](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#05-copy-add-and-workdir)** — Prefer explicit paths and explicit download or extraction steps over surprising Dockerfile side effects.
- [ ] **[Non-root users and permissions](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#06-non-root-users-and-permissions)** — Containers should not need root at runtime unless the application has a specific reason.
- [ ] **[ARG, ENV, and secrets](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#07-arg-env-and-secrets)** — Secrets should be supplied at runtime or through secret mounts, not stored in image layers.
- [ ] **[ENTRYPOINT, CMD, and signals](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#08-entrypoint-cmd-and-signals)** — The process started by Docker should receive signals directly and shut down predictably.
- [ ] **[Healthchecks and runtime config](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#09-healthchecks-and-runtime-config)** — A running container is not always a healthy application; expose a meaningful health signal.
- [ ] **[Compose services, volumes, and networks](../../../MainDocs/good-code-bad-code-handbook/26-docker.md#10-compose-services-volumes-and-networks)** — A Compose file should make service relationships explicit while keeping persistence and exposure deliberate.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
