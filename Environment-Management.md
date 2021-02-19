This can help launch a clean working environment that can be used remotely:

https://quantum-mobile.readthedocs.io/en/latest/users/launch.html#docker-container

```bash
# To cleanse the container
docker-compose down -v --rmi all --remove-orphans
```

Source: https://vsupalov.com/cleaning-up-after-docker/