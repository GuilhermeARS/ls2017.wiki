# Tarefas

## Comandos Linux

1) cat <nome do arquivo> -n

2) find . -name "*.java" -exec wc -l {} + | sort -rn

3) find . -name "*Test.java" -exec wc -l

4) grep -R --include=*.java  main . 2> /dev/null | cut -f 1 -d ":" | uniq