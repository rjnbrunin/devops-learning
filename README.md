# DevOps Learning Journey 🚀

Repositório criado para documentar minha evolução prática em **Linux, Redes, Automação, Docker, AWS, Terraform, Kubernetes e SRE**.

## Roadmap Atual
- [x] **Mês 1 — Linux:** Cisco Linux Unhatched + OverTheWire Bandit (0 → 10)
- [ ] **Mês 1 — Git & GitHub:** Fundamentos, branches, merge e documentação
- [ ] **Mês 1 — Redes:** Cisco Networking Basics
- [ ] **Mês 2 — Python & Bash:** Automação de infraestrutura
- [ ] **Mês 3 — Docker:** Containerização e Compose
- [ ] **Mês 4 — AWS Cloud:** Fundamentos e primeiros laboratórios seguros
- [ ] **Mês 5 — Arquitetura AWS:** Preparação SAA-C03
- [ ] **Mês 6 — Terraform & Ansible:** Infraestrutura como Código
- [ ] **Mês 7 — CI/CD:** GitHub Actions
- [ ] **Mês 8 — Kubernetes & Helm:** Preparação CKA
- [ ] **Mês 9 — Observabilidade & SRE:** Prometheus, Grafana, Loki e SLOs

## Comandos Linux Praticados (OverTheWire Bandit 0 → 10)

| Comando | Para que serve | Exemplo |
| --- | --- | --- |
| `ls -la` | Listar arquivos (incluindo ocultos e permissões) | `ls -la` |
| `cat ./-` | Ler arquivo com nome iniciado por `-` | `cat ./-` |
| `file` | Identificar o tipo real de um arquivo | `file ./*` |
| `find` | Buscar arquivos por tipo, tamanho, dono ou grupo | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` |
| `2>/dev/null` | Descartar mensagens de erro (`stderr`) | `find / ... 2>/dev/null` |
| `grep` | Filtrar linhas que contenham um texto | `grep millionth data.txt` |
| `sort` + `uniq` | Ordenar linhas e exibir apenas as únicas | `sort data.txt | uniq -u` |
| `strings` | Extrair texto legível de arquivos binários | `strings data.txt | grep "=="` |

## Próximos Passos
- Praticar `git clone`, `branch`, `commit`, `push`, `pull` e `Pull Request` neste repositório.
- Criar uma pasta `/linux` com anotações e scripts Bash de automação.