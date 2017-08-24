## Comandos Linux

1) cat <nome do arquivo> -n

2) wc -l *.java | sort -r

3) find . -name "*Test.java" -exec wc -l

4) grep -R --include=*.java  main . 2> /dev/null | cut -f 1 -d ":" | uniq


### Atividade Supervisionada

1) O comando history exibe o histórico de comandos executados no terminal.

2) man <comando> 

3) rsync é uma forma de sincronizar arquivos entre servidores, onde somente as alterações são sincronizadas, não transferindo aqueles redundantes.

4) tail -F <nomedoarquivo>