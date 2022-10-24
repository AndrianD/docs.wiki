# Front

The frontend project is under Nuxt-v2 

## Common issues
Often, developers get hurry when it comes to update the dependencies in project. The `node_modules`folder not sync between host and docker!!
To remedy this, when you need to update dependencies, you must do it in the **Docker Container** not on your host machine. 

### Why?
Because all of your dependencies are inside the container **NOT** on your host machine. You're not supposed to have Node or Yarn ...etc installed on your host.

For that reason, you must update your package <u>inside</u> the container.

`node_modules` will be in sync in your host because it's treated as a volume if you look at your `docker-compose.yml`

```
volumes:
  - app/node_modules
```

***

> ☢️ After installing some dependencies, you must **RESTART** the container to make changes take effect.