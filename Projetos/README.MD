# Projetos

Projetos de redes de computadores simulados no **Cisco Packet Tracer**. Cada projeto reúne a topologia, a configuração dos equipamentos e os testes realizados.

## Organização

Cada projeto fica em sua própria pasta, numerada na ordem em que foi feito:

```
projetos/
├── 01-nome-do-projeto/
│   ├── README.md          # descrição do projeto
│   ├── topologia.pkt      # arquivo do Packet Tracer
│   ├── topologia.png      # imagem da topologia
│   └── configs/           # configurações de roteadores e switches
└── 02-nome-do-projeto/
```

## Índice

| Nº | Projeto | Conceitos praticados | Status |
|----|---------|----------------------|--------|
| 01 | *a preencher* | *ex.: VLANs, trunk* | Em andamento |

## Como abrir um projeto

1. Instale o Cisco Packet Tracer (disponível pela Cisco Networking Academy).
2. Clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/redes-packet-tracer.git
   ```
3. Entre na pasta do projeto e abra o arquivo `.pkt`.

## Modelo de README para cada projeto

```markdown
# Nome do projeto

## Objetivo
O que a rede precisa fazer.

## Topologia
![Topologia](topologia.png)

## Endereçamento
| Dispositivo | Interface | IP | Máscara | Gateway |
|-------------|-----------|----|---------|---------|

## Conceitos aplicados
- 

## Testes
Comandos usados (ping, tracert, show) e resultados obtidos.

## Aprendizados
Problemas encontrados e como foram resolvidos.
```
