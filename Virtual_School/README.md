# 🏫 Virtual School - Plataforma de Estudos com IA

Bem-vindo ao **Virtual School**, uma plataforma de estudos inteligente desenvolvida para auxiliar estudantes com ferramentas poderosas baseadas em Inteligência Artificial. Este projeto utiliza a API do Google Gemini para oferecer correção de redações, geração de resumos e criação de exercícios personalizados.

## ✨ Funcionalidades Principais

O projeto é dividido em três módulos principais, cada um acessível através de uma página dedicada na interface:

### 1. 📝 Correção de Redação

Uma ferramenta robusta para corrigir redações com base nos critérios de importantes vestibulares brasileiros.

- **Múltiplos Vestibulares**: Suporte para os critérios oficiais do **ENEM**, **FUVEST**, **UNICAMP** e **UECE**.
- **Análise Detalhada**: A IA avalia o texto de acordo com as competências e critérios específicos de cada prova, fornecendo notas e justificativas técnicas.
- **Flexibilidade de Envio**: O usuário pode digitar a redação diretamente na interface ou enviar um arquivo (`.pdf`, `.docx`, `.txt`, `.png`, `.jpg`).
- **Validação de Conteúdo**: Antes de corrigir, a IA verifica se o texto enviado é coerente com o tema proposto, evitando correções de conteúdo inadequado.

### 2. 📚 Gerador de Resumos

Crie resumos concisos e informativos sobre qualquer assunto.

- **Tópico Aberto**: Basta inserir o conteúdo ou tópico desejado.
- **Geração Rápida**: A IA gera um resumo bem estruturado sobre o assunto solicitado.

### 3. ✍️ Gerador de Exercícios

Produza listas de exercícios personalizadas para praticar e testar seus conhecimentos.

- **Conteúdo Personalizado**: Gere exercícios sobre qualquer tópico (ex: "Matemática Financeira", "Literatura Brasileira").
- **Níveis de Dificuldade**: Escolha entre os níveis Básico, Intermediário e Avançado.
- **Quantidade Ajustável**: Defina o número de questões que deseja gerar.

## 🚀 Tecnologias Utilizadas

- **Backend**: Python
- **Frontend (UI)**: Streamlit
- **Inteligência Artificial**: Google Gemini API
- **Gerenciamento de Dependências**: `pip`
- **Variáveis de Ambiente**: `python-dotenv`



## ⚙️ Configuração e Instalação

Siga os passos abaixo para configurar e executar o projeto em seu ambiente local.

### Pré-requisitos

- Python 3.8 ou superior
- `pip` (gerenciador de pacotes do Python)

### Passos

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/seu-usuario/VirtualSchool.git
    cd VirtualSchool
    ```

2.  **Crie e ative um ambiente virtual (recomendado):**
    ```bash
    python -m venv env
    # Windows
    .\env\Scripts\activate
    # macOS/Linux
    source env/bin/activate
    ```

3.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure as variáveis de ambiente:**
    -   Obtenha sua chave de API do Google Gemini no Google AI Studio.
    -   Crie um arquivo chamado `.env` na raiz do projeto.
    -   Adicione sua chave de API ao arquivo `.env`:
        ```
        GEMINI_API_KEY="SUA_CHAVE_DE_API_AQUI"
        ```

## ▶️ Como Executar

Com o ambiente configurado, inicie a aplicação Streamlit com o seguinte comando:

```bash
streamlit run main.py
```

A aplicação será aberta automaticamente em seu navegador padrão.


---

## 📖 Como Usar

### Correção de Redação
1.  Acesse a página **"Redação"** no menu lateral.
2.  Escolha o método de envio: "Escrever texto" ou "Enviar arquivo".
3.  Insira o tema da redação.
4.  Selecione o vestibular desejado (ENEM, FUVEST, UNICAMP ou UECE).
5.  Clique em **"Corrigir redação"** e aguarde a análise completa.

### Gerador de Resumos
1.  Acesse a página **"Resumos"**.
2.  Na barra lateral, digite o tópico sobre o qual deseja um resumo.
3.  Clique em **"Gerar Conteúdo"**.

### Gerador de Exercícios
1.  Acesse a página **"Exercícios"**.
2.  Na barra lateral, defina o tópico, o nível de dificuldade e a quantidade de questões.
3.  Clique em **"Gerar Conteúdo"**.

