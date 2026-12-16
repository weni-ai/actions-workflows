# Quickstart

1. Confirm `secret-output/Dockerfile` starts with `public.ecr.aws/docker/library/alpine`.
2. Confirm `test-secret-output.yaml` uses `uses: ./secret-output`.
3. Confirm fixture Dockerfile uses ECR Public Alpine.
4. Push branch; `test-secret-output` and hermetic-contract should pass.
