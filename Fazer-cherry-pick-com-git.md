## **🍒 Git Cherry-Pick: Aplicando Commits Específicos**  

O `git cherry-pick` permite que você aplique commits específicos de outra branch na branch atual. Isso é útil quando você quer trazer mudanças pontuais sem fazer um merge ou rebase.  

---

## **🛠️ Exemplo Prático: Usando Git Cherry-Pick**  

### **1️⃣ Criando o Cenário**
```sh
git checkout -b main  # Criando a branch main
echo "Linha 1" > arquivo.txt
git add arquivo.txt
git commit -m "Commit inicial na main"

git checkout -b feature-x  # Criando a branch feature-x
echo "Nova funcionalidade" >> arquivo.txt
git commit -am "Adicionando funcionalidade na feature-x"

echo "Correção importante" >> arquivo.txt
git commit -am "Bugfix crítico na feature-x"

git checkout main  # Voltando para a main
```

Agora temos:  
✅ **`feature-x`** → contém a **nova funcionalidade + bugfix**  
✅ **`main`** → ainda **não tem** essas mudanças  

---

### **2️⃣ Aplicando um Commit Específico**
Para trazer **apenas o commit do bugfix** para a `main`, primeiro encontramos o ID do commit:  
```sh
git log --oneline
```
Exemplo de saída:
```
c3f3a12 (HEAD -> feature-x) Bugfix crítico na feature-x
a1b2c3d Adicionando funcionalidade na feature-x
e5f6g7h Commit inicial na main
```
Agora aplicamos o **commit do bugfix (`c3f3a12`)** na `main`:  
```sh
git checkout main
git cherry-pick c3f3a12
```
🔥 O commit foi copiado para a `main` sem trazer a funcionalidade indesejada!

---

### **3️⃣ Resolvendo Conflitos (se houver)**
Se houver conflitos, o Git pausará o processo e exibirá:  
```
error: could not apply c3f3a12... Bugfix crítico na feature-x
```
Para resolver:  
1. **Edite os arquivos conflitantes manualmente**  
2. Adicione os arquivos corrigidos:
   ```sh
   git add .
   ```
3. Continue o cherry-pick:
   ```sh
   git cherry-pick --continue
   ```
4. Caso queira cancelar:
   ```sh
   git cherry-pick --abort
   ```

---

### **4️⃣ Cherry-Pick de Múltiplos Commits**
Se quiser aplicar **vários commits**, basta listar seus IDs:  
```sh
git cherry-pick c3f3a12 a1b2c3d
```
Ou para aplicar um intervalo de commits:  
```sh
git cherry-pick a1b2c3d..c3f3a12  # Todos os commits entre os dois (sem incluir o primeiro)
```

---

## **📌 Quando Usar Cherry-Pick?**
✅ Quando você quer trazer **apenas um commit específico** de outra branch.  
✅ Para aplicar um **hotfix rápido** sem precisar fazer merge.  
✅ Para selecionar commits de **pull requests fechados** sem mesclar a branch inteira.  

❌ **Evite cherry-pick em branches compartilhadas** sem alinhamento, pois isso pode reescrever o histórico.  

---

## **🔥 Resumo**
```sh
git checkout main                 # Vá para a branch destino
git cherry-pick <commit-hash>      # Aplique o commit específico
git add .                          # Resolva conflitos (se houver)
git cherry-pick --continue         # Continue após resolver conflitos
git cherry-pick --abort            # Cancela o cherry-pick (se necessário)
```

Agora você sabe como usar `git cherry-pick` para aplicar commits de forma seletiva! 🚀🍒