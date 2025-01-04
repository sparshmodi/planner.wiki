## Frontend image

Set up `NEXT_PUBLIC_` build time environment variables before running this command.

`docker buildx build --platform linux/amd64 --build-arg NEXT_PUBLIC_GA_MEASUREMENT_ID=<NEXT_PUBLIC_GA_MEASUREMENT_ID> -t sparshmodi/planner:frontend ./frontend `


## Backend image

`docker buildx build --platform linux/amd64 -t sparshmodi/planner:backend ./backend `

