🎬 ClipMaker – Gerador de Clips Virais com IA

O ClipMaker é uma aplicação web que utiliza Inteligência Artificial para analisar vídeos enviados e gerar automaticamente o momento mais viral deles.

O sistema transcreve o vídeo, analisa o texto usando IA, detecta o momento mais interessante e gera automaticamente um clip curto pronto para ser compartilhado nas redes sociais.

🚀 Funcionalidades

📤 Upload de arquivos de vídeo

🎤 Transcrição automática do áudio

🤖 Análise com IA para detectar momentos virais

✂️ Corte automático do vídeo

🎥 Player para visualizar o clip gerado

⚡ Pipeline de processamento rápido

🧠 Como Funciona

O sistema segue este fluxo de processamento:

Upload do Vídeo
      ↓
Armazenamento do Vídeo (Cloud Storage)
      ↓
Extração do Áudio
      ↓
Transcrição (Speech-to-Text)
      ↓
Análise do Texto com IA
      ↓
Detecção do Momento Viral
      ↓
Geração do Clip de Vídeo
      ↓
Retorno do Clip Viral

A IA identifica o segmento mais envolvente do vídeo, geralmente entre 30 e 60 segundos, com base na transcrição.

🏗️ Arquitetura do Projeto
clipmaker/
│
├── server/
│   ├── server.js
│   ├── transcribe.js
│   ├── viralMoment.js
│
├── public/
│   ├── index.html
│
├── package.json
└── README.md
🛠️ Tecnologias Utilizadas

Frontend

HTML

TailwindCSS

GSAP (animações)

Backend

Node.js

Express.js

IA e Processamento

Google Gemini API (análise de texto)

OpenAI Whisper (transcrição de áudio)

Processamento de mídia

Cloudinary (armazenamento e corte de vídeos)

📦 Instalação

Clone o repositório:

git clone https://github.com/seuusuario/clipmaker.git

Entre na pasta do projeto:

cd clipmaker

Instale as dependências:

npm install
⚙️ Variáveis de Ambiente

Crie um arquivo .env na raiz do projeto:

OPENAI_KEY=sua_openai_key
GEMINI_KEY=sua_gemini_key
CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=sua_api_key
CLOUDINARY_API_SECRET=seu_api_secret
▶️ Executando o Projeto

Inicie o servidor backend:

node server/server.js

O servidor irá rodar em:

http://localhost:3000

Abra o frontend no navegador e envie um vídeo para começar o processamento.

🎯 Exemplo de Resultado

Vídeo de entrada:

Podcast de 10 minutos

Momento viral detectado:

so_45,eo_72

Clip gerado:

Highlight viral de 27 segundos
🔥 Melhorias Futuras

Funcionalidades que podem ser adicionadas no futuro:

Detecção de múltiplos clips virais

Legendas automáticas

Formato vertical para TikTok / Reels / Shorts

Geração automática de títulos e hashtags com IA

Detecção de rosto e zoom automático

Publicação automática nas redes sociais

💡 Possíveis Casos de Uso

Criadores de conteúdo

Podcasters

YouTubers

Equipes de marketing

Gerentes de redes sociais

💰 Potencial de Negócio

Este projeto pode evoluir para uma plataforma SaaS, semelhante a ferramentas de geração automática de clips virais.

Exemplo de modelo de preço:

Plano Gratuito → 3 clips por mês
Plano Pro → $19/mês com clips ilimitados
👨‍💻 Autor

Projeto desenvolvido como uma aplicação de processamento de vídeo com IA para geração automática de clips virais.
