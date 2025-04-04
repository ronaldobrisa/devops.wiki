O **Git Rebase** é uma técnica poderosa para manter um histórico de commits limpo e organizado. Ele é usado para reaplicar commits em uma nova base, evitando merges desnecessários e mantendo um histórico linear.  

---

## **📌 Exemplo Prático de Git Rebase**

### **🛠️ Cenário:**  
Você está trabalhando na branch `feature-x`, mas a `main` recebeu novos commits. Agora, você quer atualizar sua branch sem usar `git merge`.  

---

### **1️⃣ Criando o Cenário**
```sh
git checkout -b main  # Criando a branch main
echo "Arquivo principal" > main.txt
git add main.txt
git commit -m "Commit inicial na main"

git checkout -b feature-x  # Criando a branch feature-x
echo "Nova funcionalidade" > feature.txt
git add feature.txt
git commit -m "Adicionando feature.txt na feature-x"

git checkout main  # Voltando para a main
echo "Outra alteração na main" >> main.txt
git commit -am "Mais uma alteração na main"
```

---

### **2️⃣ Fazendo o Rebase**
Agora, vamos trazer as mudanças da `main` para a `feature-x` de forma limpa.  

```sh
git checkout feature-x
git rebase main
```

🚀 **O que acontece?**  
1. O Git move temporariamente os commits da `feature-x` para um lugar seguro.  
2. Ele atualiza a `feature-x` com os commits mais recentes da `main`.  
3. Depois, reaplica os commits da `feature-x` na nova base.  

---

### **3️⃣ Resolvendo Conflitos (se houver)**
Se houver conflitos, o Git pausará o rebase e você verá algo como:  
```
CONFLICT (content): Merge conflict in main.txt
```
Para resolver:  
1. **Edite os arquivos conflitantes manualmente** e remova os marcadores de conflito (`<<<<<<`, `======`, `>>>>>>`).  
2. Depois de resolver, execute:  
   ```sh
   git add .
   git rebase --continue
   ```
3. Caso queira cancelar o rebase:  
   ```sh
   git rebase --abort
   ```

---

### **4️⃣ Finalizando o Rebase**
Agora que a `feature-x` está atualizada, você pode enviá-la para o repositório remoto. Como o histórico foi reescrito, use `--force` para sobrescrever a versão antiga:  
```sh
git push origin feature-x --force
```

---

## **🎯 Quando Usar Rebase?**
✅ Para manter o histórico limpo e linear.  
✅ Antes de abrir um Pull Request, para evitar merges desnecessários.  
✅ Quando você precisa aplicar mudanças da `main` para sua branch sem criar um commit de merge.  

❌ **Evite rebase em branches compartilhadas!** Isso pode reescrever o histórico e causar problemas para outros desenvolvedores.  

---

## **🔥 Resumo**
```sh
git checkout feature-x  # Vá para sua branch
git rebase main         # Faça o rebase com a main
git add .               # Resolva conflitos (se houver)
git rebase --continue   # Continue após resolver conflitos
git push origin feature-x --force  # Atualize o remoto (se necessário)
```

Agora você sabe como fazer **Git Rebase** corretamente! 🚀😎