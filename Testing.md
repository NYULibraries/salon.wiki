## Testing

We recommend running tests in docker-compose `test` instance since it installs necessary dependencies:

```
docker-compose run test
```

Run just rspec tests:

```
docker-compose run test rake spec
```

Run just [dredd](https://github.com/apiaryio/dredd) tests, which check API JSON functionality against the [Swagger YAML](#swagger):

```
docker-compose run test rake dredd
```

### Preparing tests

Use client credentials of an existing application in Login Dev called "Salon Test Admin" to run your rake task so RSpec and Dredd can each setup a valid OAuth2 session before each test:

```
TEST_CLIENT_ID={SALON_TEST_CLIENT_ID} TEST_CLIENT_SECRET={SALON_TEST_CLIENT_SECRET} docker-compose run test      
```

#### With `secrets.env`

Create a `secrets.env` file with the following values pulled from Login Dev:

```
# secrets.env
TEST_CLIENT_ID={SALON_TEST_CLIENT_ID}
TEST_CLIENT_SECRET={SALON_TEST_CLIENT_SECRET}
```

And comment out the `environment` overrides in the `docker-compose.yml`:

```
# docker-compose.yml
...
  test:
    <<: *build_test
    environment:
      REDIS_HOST: http://test_redis:6379
      # TEST_CLIENT_ID:
      # TEST_CLIENT_SECRET:
      COVERALLS_REPO_TOKEN:
      CI:
    env_file:
      - secrets.env
    command: ["bundle", "exec", "rake"]
    depends_on:
      - test_redis
...
```

#### Or, without docker-compose:

```
TEST_CLIENT_ID={SALON_TEST_CLIENT_ID} TEST_CLIENT_SECRET={SALON_TEST_CLIENT_SECRET} rake      
```

#### With dev Redis

If you're running these tests in circle or with docker compose there shouldn't be any connectivity issues with redis, but if you're running them locally you may need to set the `REDIS_HOST` variable

### [Swagger](Swagger)
