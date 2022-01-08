Building docker image with builder args:
```
docker build --builder-arg $(cat .env) -t maxrchung/maxrchung-rails .
```