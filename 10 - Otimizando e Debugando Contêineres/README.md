# Módulo 10 — Otimizando e Debugando Contêineres

## Debug de contêineres

Ver os logs de um contêiner (primeira fonte de diagnóstico quando um serviço não sobe):

```bash
docker logs <container_id_ou_nome>
```

Abrir um shell interativo dentro do contêiner para inspecionar arquivos e processos:

```bash
docker exec -it <container_id_ou_nome> sh
# imagens baseadas em Debian/Ubuntu podem usar bash:
docker exec -it <container_id_ou_nome> bash
```

## Desafios

- **desafio1/** — Ambiente PHP-FPM + Nginx + MySQL + Composer.
- **desafio2/** — Frontend (build estático) + Nginx + API Node.js + MySQL.

Cada desafio sobe com:

```bash
docker compose up -d --build
```
