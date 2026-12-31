---
layout: single
title: "Running local llms in Macbook AIR M1"
date: 2026-12-30
categories: development
comments: true
lang: en
tags: llm, ollama, mlx
image:
---

{:refdef: style="text-align: center;"}
![Data streaming and pipelines](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&h=600&fit=crop)
{: refdef}

> ollama serve

> ollama list

## Use a model downloaded with llmfit with Ollama

> ls -lh /Users/alex/.lmstudio/models/lmstudio-community/NVIDIA-Nemotron-3-Nano-4B-GGUF/NVIDIA-Nemotron-3-Nano-4B-Q4_K_M.gguf && printf 'FROM /Users/alex/.lmstudio/models/lmstudio-community/NVIDIA-Nemotron-3-Nano-4B-GGUF/NVIDIA-Nemotron-3-Nano-4B-Q4_K_M.gguf\n' > ~/Modelfile && cat ~/Modelfile
> -rw-r--r--@ 1 alex staff 2.6G Aug 7 12:53 /Users/alex/.lmstudio/models/lmstudio-community/NVIDIA-Nemotron-3-Nano-4B-GGUF/NVIDIA-Nemotron-3-Nano-4B-Q4_K_M.gguf
> FROM /Users/alex/.lmstudio/models/lmstudio-community/NVIDIA-Nemotron-3-Nano-4B-GGUF/NVIDIA-Nemotron-3-Nano-4B-Q4_K_M.gguf

> ollama create nemotron-4b -f ~/Modelfile
> gathering model components
> copying file sha256:083af225449463dd7c38bebc888f9dcad187b834d8b15e08c297dda37c968b50 100%
> parsing GGUF
> using existing layer sha256:083af225449463dd7c38bebc888f9dcad187b834d8b15e08c297dda37c968b50
> writing manifest
> success

## Run the model with Ollama

ollama run nemotron-4b

> > > hola
> > > Thinking...
> > > We need to respond. The user says "hola". Probably they want to greet. Should respond in Spanish maybe. Could ask how can help. Simple.
> > > ...done thinking.

¡Hola! ¿En qué puedo ayudarte hoy?

> > > en que me puedes ayudar?
> > > Thinking...
> > > The user asks "en que me puedes ayudar?" They are speaking Spanish. We can respond in Spanish. They want to know what we can help with. We should answer:
> > > can help with questions, advice, writing, etc. Also can do translations, calculations, programming, etc. Provide a friendly answer. No disallowed content.
> > > So respond in Spanish.
> > > ...done thinking.

¡Claro! Puedo ayudarte con:

- **Responder preguntas** (cualquier tema: ciencia, cultura, tecnología, etc.).
- **Escribir o mejorar textos**: ensayos, correos, cartas, relatos, guiones, descripciones creativas…
- **Asistir con traducciones** entre varios idiomas.
- **Resolver problemas matemáticos o de lógica** paso a paso.
- **Programar**: escribir fragmentos en varios lenguajes (Python, JavaScript, HTML, etc.) y explicar cómo funciona el código.
- **Dar consejos** sobre estudios, trabajo, organización del tiempo o hábitos saludables.
- **Revisar y corregir errores** de gramática o ortografía.
- **Explicar conceptos** de forma sencilla y clara.

## Run a model with mlx instead of Ollama

No podías ejecutar el modelo `qwen3-4b-instruct-2507-mlx-8bit` en Ollama porque son dos motores distintos que usan formatos de archivo incompatibles:

Ollama usa formato GGUF: Por debajo funciona con llama.cpp (como viste en la columna RUNNER: llamacpp de ollama ps). Solo entiende archivos en formato GGUF y los que gestiona en su propia carpeta (~/.ollama/models).

MLX usa formato safetensors (MLX): Es un framework propio de Apple optimizado para chips M1/M2/M3/M4. Los modelos que descargaste en la caché de Hugging Face (~/.cache/huggingface/hub/...) están guardados en ese formato específico de MLX, con sus pesos divididos en varios archivos (blobs) y sus propios metadatos.

Aunque el modelo sea el mismo (por ejemplo, Qwen3 4B), no puedes simplemente apuntar un Modelfile de Ollama a la carpeta de MLX porque llama.cpp no sabe leer ese formato de pesos ni la estructura de caché de Hugging Face.

Qué tendrías que hacer si quieres usar un modelo equivalente en ambos
En Ollama: Descargar su versión GGUF desde el registro de Ollama (por ejemplo, ollama run qwen3:4b) o importar un archivo .gguf suelto como hiciste con nemotron-4b.

En MLX: Seguir usando mlx_lm.chat con los modelos de Hugging Face en formato mlx.

> mlx_lm.chat --model lmstudio-community/qwen3-4b-instruct-2507-mlx-8bit --max-tokens 1024

`Fetching 11 files: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████| 11/11 [00:00<00:00, 1337.39it/s]
Download complete: | 0.00B  
Reconstruction complete: | | 0.00B / 0.00B  
╭─ mlx_lm.chat ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ model lmstudio-community/qwen3-4b-instruct-2507-mlx-8bit │
│ max tokens 1,024 │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
commands q exit r reset h help`
