1. Configuração do Back-end (API Route)

Para segurança, a sua chave de API nunca deve aparecer no front-end. No Next.js, criamos uma "Route Handler" que roda no servidor.

Arquivo: app/api/chat/route.ts
TypeScript

import { OpenAI } from 'openai';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY, // Defina isso no seu arquivo .env
});

export async function POST(req: Request) {
  const { messages } = await req.json();

  try {
    const response = await openai.chat.completions.create({
      model: "gpt-4o", // Modelo mais atual e eficiente
      messages: [
        { role: "system", content: "Você é um assistente prestativo, clone do ChatGPT." },
        ...messages
      ],
      stream: true, // Ativa o efeito de digitação em tempo real
    });

    // Retorna a resposta como um stream para o front-end
    return new Response(response.toReadableStream());
  } catch (error) {
    return new Response(JSON.stringify({ error: "Erro na API" }), { status: 500 });
  }
}

2. Front-end (Interface Clone)

Utilizaremos Tailwind CSS para replicar o visual minimalista e escuro do ChatGPT, com uma barra lateral e área de chat centralizada.

Arquivo: app/page.tsx
TypeScript

"use client";
import { useState } from "react";

export default function ChatGPTClone() {
  const [input, setInput] = useState("");
  const [messages, setMessages] = useState<{role: string, content: string}[]>([]);

  const sendMessage = async () => {
    if (!input) return;
    const userMsg = { role: "user", content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput("");

    const response = await fetch("/api/chat", {
      method: "POST",
      body: JSON.stringify({ messages: [...messages, userMsg] }),
    });

    // Lógica simplificada para lidar com o stream de texto
    const reader = response.body?.getReader();
    // (Em uma app real, use bibliotecas como 'ai' da Vercel para facilitar o streaming)
  };

  return (
    <div className="flex h-screen bg-[#212121] text-white">
      {/* Sidebar */}
      <aside className="w-64 bg-[#171717] p-4 hidden md:flex flex-col">
        <button className="border border-white/20 rounded-md p-2 hover:bg-white/10 transition">
          + Novo Chat
        </button>
      </aside>

      {/* Main Chat */}
      <main className="flex-1 flex flex-col items-center justify-between p-4">
        <div className="w-full max-w-3xl overflow-y-auto space-y-6">
          {messages.map((m, i) => (
            <div key={i} className={`p-4 rounded-lg ${m.role === 'user' ? 'bg-[#2f2f2f]' : ''}`}>
              <span className="font-bold block mb-1">{m.role === 'user' ? 'Você' : 'ChatGPT'}</span>
              <p className="text-gray-300">{m.content}</p>
            </div>
          ))}
        </div>

        {/* Input Area */}
        <div className="w-full max-w-3xl relative mb-4">
          <input 
            className="w-full bg-[#2f2f2f] rounded-xl py-4 px-6 pr-12 focus:outline-none border border-white/10"
            placeholder="Envie uma mensagem..."
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyDown={(e) => e.key === 'Enter' && sendMessage()}
          />
          <button onClick={sendMessage} className="absolute right-4 top-4 text-gray-400 hover:text-white">
            ➤
          </button>
        </div>
      </main>
    </div>
  );
}

3. Requisitos para Rodar

Para colocar essa aplicação de pé, você precisará seguir estes passos:

    Instalar Dependências:
    Bash

npm install openai lucide-react

Variáveis de Ambiente: Crie um arquivo .env.local na raiz e adicione:
OPENAI_API_KEY=sua_chave_aqui

Executar:
Bash

    npm run dev

Destaques do Projeto:

    Modelo: Utiliza o gpt-4o, garantindo respostas rápidas e inteligentes.

    Design: Sidebar fixa, esquema de cores oficial (cinza escuro e carvão) e input arredondado.

    Segurança: A chave de API fica protegida no servidor (Next.js API Routes).
