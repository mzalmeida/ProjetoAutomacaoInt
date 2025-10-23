# Automação de Integração de Dados entre Sistemas

Este projeto automatiza uma tarefa manual e repetitiva realizada diariamente: a **integração de dados** entre sistemas financeiros.  
Com esta automação, o processo é executado de forma **automática, rápida e confiável**.

---

## 🧩 Descrição do Projeto

A automação realiza a integração dos seguintes dados:
- **Clientes**
- **Fornecedores**
- **Títulos a pagar**
- **Títulos a receber**

O script consulta uma **API do ERP** para identificar quais dados estão pendentes de integração dentro de um intervalo de datas.  
Em seguida, armazena a **primeira sequência de integração** de cada tipo de dado e executa as integrações em **ordem lógica**:

1. Cliente  
2. Fornecedor  
3. Título a receber              
4. Título a pagar

Após a conclusão do primeiro tipo de dado(Cliente), o script utiliza uma **biblioteca de automação de interface** para detectar janelas de confirmação, como “Processo Concluído”, e prosseguir automaticamente com o próximo tipo de dado.

---

## ⚙️ Fluxo de Funcionamento

1. **Consulta de Dados Pendentes (API)**  
   O script faz a requisição à API e identifica o número de sequência (`intgr_nro_seq`) que será utilizado na integração.

   ![Consulta API](prints/1.png)

2. **Integração de Dados no ERP**  
   O sistema abre a tela de integração, seleciona o tipo de dado e preenche o número de sequência inicial automaticamente.

   ![Tela ERP](prints/2.png)

3. **Execução da Automação**  
   O script controla toda a execução da integração até a mensagem final de sucesso.

   ![Script de Automação](prints/3.png)

---

## 🎥 Demonstração em Vídeo

Para uma visualização prática do funcionamento, assista ao vídeo demonstrativo:

📁 Caminho: `video/atint`

> O vídeo mostra todo o processo de automação em execução, desde a consulta de dados na API até a finalização da integração no ERP.

---

## 🚀 Benefícios

- Reduz o tempo gasto com tarefas repetitivas.  
- Evita desperdicio de foco humano durante o processo de integração.  
- Aumenta a produtividade da equipe e do colaborador encarregado de executar a tarefa, pois poderá focar no tratamento de erros caso exista. 

---

## 📂 Estrutura do Projeto

```
ProjetoAutomacaoInt/
│
├── prints/
│   ├── 1.png
│   ├── 2.png
│   └── 3.png
│
├── video/
│   └── atint
│
└── README.md
```

---

## 💡 Conclusão

Este projeto, embora simples, gera **grande impacto na rotina diária**, economizando tempo e garantindo maior eficiência no processo de integração de dados entre sistemas.

---
