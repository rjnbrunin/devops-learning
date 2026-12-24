# Comandos Úteis de Linux (Dia a Dia NOC/DevOps)

- `ls -la` — lista arquivos, permissões, donos e arquivos ocultos
- `find / -name "*.log" 2>/dev/null` — busca arquivos ignorando erros de permissão
- `grep -i "error" arquivo.log` — filtra texto ignorando maiúsculas/minúsculas
- `sort arquivo.txt | uniq -u` — mostra apenas linhas que não se repetem
- `strings arquivo.bin | grep "=="` — extrai texto legível de binários
- `chmod +x script.sh` — dá permissão de execução para um script