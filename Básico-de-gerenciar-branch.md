CRIAR BRANCH

➜  repo git:(main) git branch feature/novo_arquivo

MUDAR PARA A BRANCH CRIADA

➜  repo git:(main) git checkout feature/novo_arquivo
Switched to branch 'feature/novo_arquivo'

ADICIONAR UM CONTEÚDO DENTRO DO ARQUIVO.TXT

➜  repo git:(feature/novo_arquivo) echo "teste" >> arquivo.txt

LISTAR ARQUIVOS DA BRANCH

➜  repo git:(feature/novo_arquivo) ✗ ls
arquivo.txt

VOLTAR PARA A BRANCH MAIN

➜  repo git:(feature/novo_arquivo) ✗ git checkout main
M       arquivo.txt
Switched to branch 'main'

VERIFICAR STATUS DOS COMMITS

➜  repo git:(feature/novo_arquivo) ✗ git status
On branch feature/novo_arquivo
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   arquivo.txt

no changes added to commit (use "git add" and/or "git commit -a")

ADICIONAR ARQUIVO.TXT NA NOVA BRANCH

➜  repo git:(feature/novo_arquivo) ✗ git add arquivo.txt

COMMITAR ARQUIVO.TXT

➜  repo git:(feature/novo_arquivo) ✗ git commit -m "commit na nova branch"
[feature/novo_arquivo ded81d0] commit na nova branch
 1 file changed, 1 insertion(+)

DELETAR A BRANCH A PARTIR DA MAIN

➜  repo git:(main) git branch -D feature/novo_arquivo_texto
Deleted branch feature/novo_arquivo_texto (was ded81d0).
                            