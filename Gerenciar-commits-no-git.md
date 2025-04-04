REALIZAR ALTERAÇÃO NO ARQUIVO.TXT E COMMITAR SEM PRECISAR ABRIR O EDITOR DE TEXTO

echo "oi teste" >> arquivo.txt

git add .

git commit -m "nova alteração no arquivo.txt"

VALIDAR QUE O COMMIT FOI CRIADO
git log --oneline

COMMITAR DIRETAMENTE SEM PRECISAR PASSAR PELO STAGE AREA (CAUTION)

git commit -a -m "commit rápido para o arquivo.txt"

VERIFICAR OS LOGS DOS COMMITS

git log

VERIFICAR LOGS(ALTERAÇÕES) DE UM DETERMINADO ARQUIVO

git log -p arquivo.txt

VOLTAR PARA UM COMMIT ANTERIOR

git checkout (incluir o hash do commit)

REMOVER COMMIT ATUAL E MANTER ESTADO DOS ARQUIVOS

git reset --soft HEAD~1

DESCARTAR AS ALTERAÇÕES INDESEJADAS VOLTANDO AO ESTADO ANTERIOR

git reset  --hard














