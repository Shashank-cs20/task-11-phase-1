1. Publish build outputs to a registry with clear versions
publish:
    runs-on: ubuntu-latest
    needs: test              # only publish if tests pass
    if: github.ref == 'refs/heads/main'   # only publish from main
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: yourusername/my-app:${{ github.sha }}

2. Use immutable, traceable tags (not just 'latest')
- name: Generate tags
        id: tags
        run: |
          echo "sha=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT
          echo "date=$(date +'%Y%m%d')" >> $GITHUB_OUTPUT

      - name: Build and push with multiple tags
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            yourusername/my-app:${{ github.sha }}
            yourusername/my-app:${{ steps.tags.outputs.date }}-${{ steps.tags.outputs.sha }}

This gives you tags like:
yourusername/my-app:a1b2c3d          ← full commit SHA (most precise)
yourusername/my-app:20240702-a1b2c3d ← date + SHA (human-readable + precise)

3. Promote the same artifact across environments
dev/CI  →  build + test image:a1b2c3d
              ↓  (passed)
staging →  pull + run image:a1b2c3d  (same binary, new config)
              ↓  (approved)
prod    →  pull + run image:a1b2c3d  (same binary, new config)

dev/CI  →  build + test image:a1b2c3d
              ↓  (passed)
staging →  pull + run image:a1b2c3d  (same binary, new config)
              ↓  (approved)
prod    →  pull + run image:a1b2c3d  (same binary, new config)

4. Set retention to keep rollback targets

- Keep last 10 images by commit SHA
- Keep any image tagged as a release (v1.0.0, v1.1.0, etc.) indefinitely
- Delete untagged/dangling images automatically after 7 days


On Docker Hub, set this under repository settings. On AWS ECR:
{
"rules": [{
    "rulePriority": 1,
    "description": "Keep last 10 images",
    "selection": {
      "tagStatus": "tagged",
      "countType": "imageCountMoreThan",
      "countNumber": 10
    },
    "action": { "type": "expire" }
  }]
}

On GCP Artifact Registry:
gcloud artifacts repositories set-cleanup-policies my-repo \
  --policy='{"keepCount": {"keepCount": 10}}'

5. Verify you can pull and run a prior version

git log --oneline -5

docker pull yourusername/my-app:f4e5d6c
docker run -p 3000:3000 yourusername/my-app:f4e5d6c

curl http://localhost:3000/version
<img width="1536" height="1024" alt="ss3011" src="https://github.com/user-attachments/assets/42990128-5246-47e0-9c8d-9af89d64777a" />

