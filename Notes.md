Building docker image with builder args:
```
docker build --build-arg $(cat .env | grep SECRET_KEY_BASE) -t maxrchung/maxrchung-rails .
```