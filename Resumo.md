# Resumo do Aprendizado - Microsoft Copilot Studio

## Criação de Agentes no Copilot Studio

Neste tópico, aprendi sobre como criar um agente no Microsoft Copilot Studio, explorando os seguintes conceitos fundamentais:

### Tópicos de Conversa

- Como criar tópicos de conversa estruturados
- Implementação de variáveis para capturar e armazenar informações do usuário
- Uso de entidades para reconhecimento de dados específicos (datas, números, localizações, etc.)
- Aplicação de fórmulas para processamento e manipulação de dados

### Variáveis e Escopo

- **Variáveis Locais**: Limitadas ao escopo do tópico atual, utilizadas para dados temporários
- **Variáveis Globais**: Acessíveis em toda a conversa, ideais para informações persistentes como nome do usuário, preferências, etc.
- Diferenciação entre os tipos de variáveis e suas aplicações práticas

## Conversational Boost (Fallback Inteligente)

### Estrutura e Funcionalidade

O Conversational Boost atua como um sistema de fallback avançado que:

- Intervém quando perguntas são muito complexas para os tópicos criados
- Utiliza IAs generativas para gerar respostas contextualmente relevantes
- Integra modelos de linguagem como GPT para processamento de linguagem natural

### Capacidades de Integração

- **Fontes de Dados Externas**: Conexão com múltiplas fontes de informação
  - Sites públicos via APIs
  - Microsoft Dataverse para dados corporativos
  - SharePoint para documentos e listas
  - Outras fontes de dados através de conectores personalizados

### Benefícios

- Melhora a cobertura de cenários não previstos
- Proporciona respostas mais naturais e contextuais
- Reduz a necessidade de criar tópicos para todas as possíveis perguntas
- Mantém a conversa fluida mesmo em situações imprevistas
