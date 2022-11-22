```
name: kloudlite-docker-builds

on:
  push:
    branches:
      - '**'

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v2
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          registry: ${{ secrets.DOCKER_REGISTRY }}
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Build and push
        uses: docker/build-push-action@v3
        with:
          push: true
          tags: 
           - ${{ secrets.DOCKER_REGISTRY }}/${{ github.head_ref || github.ref_name }}/mono:latest`
           - ${{ secrets.DOCKER_REGISTRY }}/${{ github.head_ref || github.ref_name }}/mono:${{ github.sha }}
```