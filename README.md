# 🤝 Sistema RAG de Apoio Emocional e Prevenção ao Suicídio

## 📋 Sobre o Projeto

Este projeto implementa um sistema de **Retrieval-Augmented Generation (RAG)** com interface conversacional para oferecer apoio emocional e informações sobre prevenção ao suicídio. Utilizando técnicas avançadas de IA e processamento de linguagem natural, o sistema combina documentos especializados com a capacidade generativa do GPT-4 para fornecer respostas empáticas, sensíveis e fundamentadas.

## 🌟 Importância Social

### Contexto Global
- Segundo a OMS, **mais de 700 mil pessoas morrem por suicídio a cada ano** no mundo
- O suicídio é uma das **principais causas de morte entre jovens de 15 a 29 anos**
- Para cada suicídio consumado, existem **cerca de 20 tentativas**
- A **prevenção é possível** com intervenções baseadas em evidências e apoio adequado

### Impacto do Projeto
Este sistema busca contribuir para a prevenção ao suicídio através de:

1. **Acesso Imediato**: Disponibiliza informações e apoio 24/7, reduzindo barreiras de acesso
2. **Conversas Empáticas**: Utiliza abordagem amorosa e sensível para estabelecer conexão
3. **Informação Confiável**: Baseia respostas em documentos especializados e metodologias comprovadas
4. **Suporte Complementar**: Pode servir como primeiro ponto de contato antes de ajuda profissional
5. **Redução do Estigma**: Oferece ambiente privado para buscar ajuda sem julgamentos

> ⚠️ **Importante**: Este sistema é uma ferramenta de **apoio complementar** e não substitui atendimento profissional de saúde mental. Em casos de emergência, procure ajuda especializada imediatamente.

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**: Linguagem principal
- **Streamlit**: Interface web interativa
- **OpenAI GPT-4**: Geração de respostas empáticas
- **LangChain**: Framework para aplicações com LLMs
- **ChromaDB**: Banco de dados vetorial para busca semântica
- **OpenAI Embeddings**: Geração de embeddings para busca contextual

## 📁 Estrutura do Projeto

```
RAG/
├── run_RAG.py                    # Aplicação principal Streamlit
├── chroma_db.py                  # Script para gerar base vetorial
├── requirements.txt              # Dependências do projeto
├── .env                          # Variáveis de ambiente (API keys)
├── chroma/                       # Base de dados vetorial
└── suicide_prevention_docs/      # Documentos especializados
    ├── suicide_abortion_metodology.docx
    ├── suicide_celebrity_examples_victory.docx
    ├── suicide_extreme_cases.docx
    ├── suicide_general_suggestions.docx
    ├── suicide_history_example.docx
    ├── suicide_outputs_examples.docx
    └── suicide_victims_revival.docx
```

## 🚀 Como Funciona

### 1. Processamento de Documentos (chroma_db.py)
- Carrega documentos especializados em prevenção ao suicídio
- Divide textos em chunks para melhor contextualização
- Gera embeddings e armazena no ChromaDB
- Permite busca semântica eficiente

### 2. Sistema RAG (run_RAG.py)
- Recebe pergunta do usuário
- Busca documentos relevantes no ChromaDB (top 4 resultados)
- Combina contexto relevante com a pergunta
- Envia para GPT-4 com instruções específicas de empatia
- Retorna resposta personalizada e sensível

### 3. Interface Conversacional
- Chat interativo via Streamlit
- Histórico de conversação
- Design acessível e intuitivo

## 📦 Instalação e Configuração

### 1. Clone o repositório
```bash
git clone <url-do-repositorio>
cd RAG
```

### 2. Crie um ambiente virtual
```bash
python -m venv venv
venv\Scripts\activate  # Windows
# ou
source venv/bin/activate  # Linux/Mac
```

### 3. Instale as dependências
```bash
pip install -r requirements.txt
```

### 4. Configure as variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto:
```
OPENAI_API_KEY=sua_chave_api_aqui
```

### 5. Gere a base de dados vetorial
```bash
python chroma_db.py
```

### 6. Execute a aplicação
```bash
streamlit run run_RAG.py
```

## 💡 Uso

1. Acesse a aplicação no navegador (geralmente `http://localhost:8501`)
2. Digite sua mensagem na caixa de texto
3. Receba uma resposta empática baseada nos documentos especializados
4. Continue a conversa naturalmente
5. Use o botão "Limpar histórico" para iniciar nova conversa

## 🔒 Características de Segurança

- **Privacidade**: Conversas não são armazenadas permanentemente
- **Limiar de Relevância**: Sistema só responde quando encontra informações relevantes (score > 0.7)
- **Contexto Controlado**: Usa apenas documentos especializados como fonte
- **Instruções Éticas**: GPT-4 configurado com papel específico de apoio empático

## 📚 Base de Conhecimento

O sistema utiliza documentos especializados que cobrem:
- Metodologias de abordagem e prevenção
- Exemplos de superação e casos de sucesso
- Sugestões práticas de intervenção
- Casos extremos e como lidar
- Históricos e padrões comportamentais
- Exemplos de outputs adequados

## 🤝 Contribuindo

Este é um projeto de impacto social e contribuições são bem-vindas:
1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

## ⚠️ Recursos de Emergência

**Se você ou alguém que conhece está em crise:**

- **CVV (Centro de Valorização da Vida)**: 188 (24h, gratuito)
- **SAMU**: 192
- **Bombeiros**: 193
- **Polícia Militar**: 190
- **Chat CVV**: https://www.cvv.org.br/

## 📄 Licença

Este projeto é desenvolvido com propósitos educacionais e de impacto social.

## 👥 Autor

Desenvolvido como parte do programa de Pós-Tech

## 🙏 Agradecimentos

- Profissionais de saúde mental que fornecem conhecimento especializado
- CVV e outras organizações de prevenção ao suicídio
- Comunidade open-source por ferramentas que tornam este projeto possível

---

**Lembre-se**: Você não está sozinho. Existe ajuda disponível e pessoas que se importam com você. 💙

*"A vida vale a pena ser vivida, e juntos podemos encontrar caminhos para superar os momentos mais difíceis."*
