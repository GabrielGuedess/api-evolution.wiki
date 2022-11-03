### Generate dump
```
docker exec -i prisma_evolution /bin/bash -c "PGPASSWORD=admin pg_dump --username admin prisma_evolution" > ./backup/dump-$(date +%d-%m-%y).sql
```