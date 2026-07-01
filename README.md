# Trilha de Docker — UniSenai 2026

Atividades e exercícios da Trilha de Docker (curso técnico, UniSenai).

Cada módulo tem a apostila (`.pdf`), as respostas das questões de fixação (`atividades*.docx`) e, quando o módulo pede, a parte prática com o código Docker.

## Módulos

| Módulo | Conteúdo | Prática |
| --- | --- | --- |
| 01 | Introdução ao Docker | — |
| 02 | Compreendendo Contêineres e Imagens | — |
| 03 | Gerenciamento de Contêineres | — |
| 04 | Criando sua Primeira Imagem Docker | `imagem/` |
| 05 | Dockerfile, docker-compose.yml e nginx.conf | `ambiente/` |
| 06 e 07 | Volume, Persistência e Redes | `exemplo-volume/` |
| 08 e 09 | Gerenciamento e Publicação de Imagens | — |
| 10 | Otimizando e Debugando Contêineres | `desafio1/`, `desafio2/` |

## Rodando as práticas

Cada pasta prática tem seu próprio `README.md`. Em geral:

```bash
docker compose up -d --build
```
