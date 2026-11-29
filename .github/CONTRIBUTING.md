# Contribuindo
  
    Antes de realizar qualquer alteração, leia estas instruções para manter o projeto organizado e facilitar a colaboração entre os membros.
  
    ---
  
    ### 1. Branches
  
    Para cada tarefa, crie uma branch a partir da `main`:
  
    ```bash
    git switch main
    git pull
    git switch -c tipo/nome-da-tarefa
  
  Exemplos:
  
    docs/1-pr-template
    feat/2-create-wallet
    fix/3-validation-error
    refactor/4-transfer-structure
  
  Use o tipo que melhor representa a alteração realizada.
  ──────
  2. Commits
  
  Utilizamos o padrão Conventional Commits para manter o histórico do projeto organizado.
  
  Formato:
  
    tipo: descrição
  
  Exemplos:
  
    feat: add wallet creation
    fix: prevent duplicated transactions
    docs: add pull request template
    refactor: simplify transfer validation
    test: add wallet service tests 
    chore: update dependencies
  
  Principais tipos:
  
   Tipo                                                                               │ Uso
  ────────────────────────────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────
   feat                                                                               │ Nova funcionalidade
   fix                                                                                │ Correção de um problema
   docs                                                                               │ Documentação
   test                                                                               │ Testes
   refactor                                                                           │ Alteração estrutural sem mudar comportamento
   chore                                                                              │ Tarefas de manutenção
  
  Procure fazer commits pequenos e relacionados a uma única mudança.
  
  Evite mensagens genéricas como: 
  
    update
    fix
    changes
    teste 
    coisas
       
  Prefira mensagens que expliquem claramente o que foi alterado.
  ──────
  3. Pull Requests
  
  Toda alteração deve passar por um Pull Request antes de chegar à main.
  
  Ao abrir um PR:
  
  • Utilize o template disponibilizado pelo projeto.
  • Explique o que foi feito. 
  • Explique por que a alteração foi necessária.
  • Explique como a alteração pode ser testada.
  • Relacione o PR à Issue correspondente quando aplicável.
  • Revise suas próprias alterações antes de solicitar revisão. 
  
  Quando o PR concluir uma Issue, utilize:
  
    Closes #número
  
  Exemplo:
  
    Closes #12
  
  O GitHub fechará a Issue automaticamente quando o PR for integrado à main.
  
  Caso o PR esteja relacionado à Issue, mas não conclua a tarefa, utilize:
  
    Refs #número
       
  Exemplo:
  
    Refs #12
                                                                                                                                                                          
  Dessa forma, o PR fica vinculado à Issue sem indicar que a tarefa foi concluída.                                                                                        
  ──────                                                                                                                                                                  
  4. Revisão de código                                                                                                                                                    
                                                                                                                                                                          
  Antes de aprovar um PR, o revisor deve procurar entender a alteração e verificar principalmente:                                                                        
                                                                                                                                                                          
  • O código resolve o problema proposto?                                                                                                                                 
  • A implementação está coerente com o restante do projeto?                                                                                                              
  • Existem erros ou casos não tratados?                                                                                                                                  
  • Existem testes quando necessários?                                                                                                                                    
  • A alteração introduz algum comportamento inesperado?                                                                                                                  
  • A implementação poderia ser simplificada?                                                                                                                             
                                                                                                                                                                          
  A revisão deve ser utilizada também como momento de aprendizado. Questionamentos e sugestões são bem-vindos.                                                            
  ──────                                                                                                                                                                  
  5. Antes de abrir um PR                                                                                                                                                 
                                                                                                                                                                          
  Antes de enviar sua branch para revisão, confirme:                                                                                                                      
                                                                                                                                                                          
    ./mvnw clean test                                                                                                                                                     
    git status                                                                                                                                                            
    git diff                                                                                                                                                              
    git log --oneline origin/main..HEAD                                                                                                                                   
                                                                                                                                                                          
  Verifique também se:                                                                                                                                                    
                                                                                                                                                                          
  • O código está compilando e funcionando.                                                                                                                               
  • Os testes estão passando, quando existirem.                                                                                                                           
  • Não existem arquivos desnecessários.                                                                                                                                  
  • Nenhum segredo ou credencial foi commitado.                                                                                                                           
  • Os commits possuem mensagens claras.                                                                                                                                  
  • A branch está atualizada com a main, quando necessário.                                                                                                               
  ──────                                                                                                                                                                  
  6. Segurança                                                                                                                                                            
                                                                                                                                                                          
  Nunca faça commit de:                                                                                                                                                   
                                                                                                                                                                          
  • Senhas                                                                                                                                                                
  • Tokens                                                                                                                                                                
  • Chaves privadas                                                                                                                                                       
  • API keys                                                                                                                                                              
  • Arquivos .env com informações reais                                                                                                                                   
  • Credenciais de serviços                                                                                                                                               
                                                                                                                                                                          
  Utilize arquivos de exemplo quando necessário:                                                                                                                          
                                                                                                                                                                          
    .env.example                                                                                                                                                          
                                                                                                                                                                          
  Exemplo:                                                                                                                                                                
                                                                                                                                                                          
    DATABASE_URL=                                                                                                                                                         
    API_KEY=                                                                                                                                                              
                                                                                                                                                                          
  Os valores reais devem permanecer fora do repositório.                                                                                                                  
  ──────                                                                                                                                                                  
  Fluxo de trabalho                                                                                                                                                       
                                                                                                                                                                          
  De forma geral, utilizamos o seguinte fluxo:                                                                                                                            
                                                                                                                                                                          
    Issue                                                                                                                                                                 
      ↓                                                                                                                                                                   
    Nova branch                                                                                                                                                           
      ↓                                                                                                                                                                   
    Implementação                                                                                                                                                         
      ↓                                                                                                                                                                   
    Commits                                                                                                                                                               
      ↓                                                                                                                                                                   
    Push                                                                                                                                                                  
      ↓
    Pull Request
      ↓
    Code Review
      ↓
    Merge
      ↓
    Atualização da main
  
  Exemplo:
  
    git switch main
    git pull
  
    git switch -c feat/2-create-wallet
  
    # desenvolvimento
  
    git add .
    git commit -m "feat: create wallet"
  
    git push -u origin feat/2-create-wallet
  
  Depois disso, abra o Pull Request no GitHub.