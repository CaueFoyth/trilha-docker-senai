# Exemplo: volume + rede Docker

Demonstra persistência de dados com volume nomeado e comunicação entre serviços por uma rede interna.

## Serviços

- **banco** (Postgres): grava os dados no volume `dados_pg`.
- **adminer**: interface web para acessar o banco (http://localhost:8081).

Os dois serviços conversam pela rede `rede_interna`, sem expor o banco para fora.

## Testando a persistência

```bash
docker compose up -d
# crie uma tabela/registro pelo Adminer, depois:
docker compose down
docker compose up -d
```

Após subir de novo, os dados continuam lá — porque estão no volume `dados_pg`, e não dentro do contêiner efêmero.
