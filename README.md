## 🛡️ Políticas de Segurança e Acesso

### 1. Proteção da Branch Principal
A branch principal (`main`) é estritamente protegida no GitHub para garantir a integridade do código de produção.
* É **obrigatório** o uso de *Pull Requests (PRs)* para todas as alterações.
* Cada PR exige **1 aprovação** de um colaborador (`Write`) antes de ser mesclado (*merge*).

### 2. Controle de Acesso e Colaboração
* **Fluxo de Trabalho:** Todas as novas funcionalidades ou correções devem ser desenvolvidas em uma *branch* separada (`feature/nome-da-feature` ou `fix/nome-do-bug`).
* **Permissões:** Apenas colaboradores com permissão de `Write` podem submeter código via PRs. O acesso de `Read` é livre (público).

* git add SECURITY.md
git commit -m "docs(security): Documentação das políticas de segurança e acesso."
git push origin main # O push para a main pode falhar se você não usar um PR.
