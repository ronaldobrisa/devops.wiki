## **🏷️ Criando e Gerenciando Tags no Git**  

As **tags** no Git são usadas para marcar pontos específicos no histórico do repositório, como versões de releases ou marcos importantes. Existem dois tipos de tags:  

✅ **Tags Anotadas (`annotated`)** → Incluem mensagem, autor e data.  
✅ **Tags Simples (`lightweight`)** → Apenas um ponteiro para o commit.  

---

## **🛠️ Criando Tags no Git**  

### **1️⃣ Criando uma Tag Simples (Lightweight)**
```sh
git tag v1.0.0
```
🔹 Isso cria uma tag `v1.0.0` apontando para o **commit atual**.  

---

### **2️⃣ Criando uma Tag Anotada**
```sh
git tag -a v1.0.0 -m "Versão estável 1.0.0"
```
🔹 Usa `-a` para anotada e `-m` para adicionar uma mensagem.  

---

### **3️⃣ Criando uma Tag em um Commit Específico**
```sh
git log --oneline  # Encontra o hash do commit
git tag -a v1.0.0 123abc -m "Versão estável 1.0.0"
```
🔹 Isso marca um commit específico (`123abc`).  

---

### **4️⃣ Verificando Tags Existentes**
```sh
git tag
```
🔹 Lista todas as tags criadas no repositório.  

Para ver detalhes de uma tag anotada:
```sh
git show v1.0.0
```

---

### **5️⃣ Empurrando Tags para o Repositório Remoto**
```sh
git push origin v1.0.0
```
🔹 Envia apenas **uma tag específica**.  

Para enviar **todas as tags de uma vez**:
```sh
git push --tags
```

---

### **6️⃣ Excluindo Tags**
Para remover uma tag **localmente**:
```sh
git tag -d v1.0.0
```
Para remover **no repositório remoto**:
```sh
git push origin --delete v1.0.0
```

---

### **7️⃣ Criando e Compartilhando um Release no GitHub**
Após criar a tag, você pode criar um **release** no GitHub via terminal:
```sh
gh release create v1.0.0 --title "Versão 1.0.0" --notes "Descrição da versão"
```
🔹 **Requer GitHub CLI (`gh`) instalado e autenticado.**

---

## **🚀 Resumo Rápido**
```sh
git tag v1.0.0                     # Criar tag simples
git tag -a v1.0.0 -m "Mensagem"    # Criar tag anotada
git tag -d v1.0.0                  # Deletar tag local
git push origin --delete v1.0.0    # Deletar tag remota
git push origin v1.0.0             # Enviar tag específica
git push --tags                    # Enviar todas as tags
```

Agora você pode versionar seus commits e releases com eficiência! 🚀🔥