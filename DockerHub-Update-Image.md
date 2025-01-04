## Frontend image

You need to set all build-time arguments in this command.

`docker buildx build --platform linux/amd64 --build-arg NEXT_PUBLIC_GA_MEASUREMENT_ID=<NEXT_PUBLIC_GA_MEASUREMENT_ID> -t sparshmodi/planner:frontend ./frontend `


## Backend image

`docker buildx build --platform linux/amd64 -t sparshmodi/planner:backend ./backend `

