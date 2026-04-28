# 📘 Caderno Temático com NotebookLM – Fundamentos de Redes e Infraestrutura

## 📖 Sobre o Projeto
Este projeto foi desenvolvido como parte do desafio prático da DIO com foco na utilização do NotebookLM como ferramenta de aprendizagem ativa.

O objetivo foi criar um caderno temático voltado para estudos de Redes de Computadores e Infraestrutura, utilizando Inteligência Artificial para:

- Organizar conteúdos técnicos;
- Resumir materiais complexos;
- Criar revisões rápidas;
- Gerar glossários;
- Melhorar a retenção de conhecimento;
- Desenvolver engenharia de prompts.

Além disso, o projeto demonstra como a IA pode auxiliar profissionais de TI no estudo contínuo e na documentação técnica.

---

# 🎯 Objetivos de Estudo

Os principais objetivos deste caderno temático foram:

- Revisar conceitos essenciais de redes;
- Consolidar conhecimentos sobre VLANs, Switching e Routing;
- Aprender técnicas de estudo utilizando IA;
- Criar prompts reutilizáveis para futuras revisões;
- Desenvolver um material de consulta rápida;
- Melhorar a interpretação de documentação técnica.

---

# 📚 Curadoria de Fontes

As seguintes fontes abertas foram utilizadas no NotebookLM:

## 1. Cisco – CCNA Introduction to Networks
🔗 https://www.netacad.com/courses/networking/ccna-introduction-networks

## 2. RFC 1918 – Private IP Addressing
🔗 https://datatracker.ietf.org/doc/html/rfc1918

## 3. Microsoft Learn – Networking Fundamentals
🔗 https://learn.microsoft.com/en-us/training/modules/network-fundamentals/

## 4. Fortinet – Network Security Basics
🔗 https://training.fortinet.com/local/staticpage/view.php?page=library_fortinet-network-security-expert-level-1

## 5. IBM – What is VLAN?
🔗 https://www.ibm.com/topics/vlan

---

# 🤖 Engenharia de Prompts

Durante o desenvolvimento do projeto, diversos prompts foram utilizados para testar a capacidade do NotebookLM em resumir, correlacionar e explicar conteúdos técnicos.

## 🧠 Prompt 1 – Explicação Simplificada

### Prompt
```text
Explique VLAN de forma simples, como se estivesse ensinando alguém iniciante em redes.
```

### Resultado
A IA apresentou uma explicação objetiva, utilizando exemplos práticos de separação de setores em uma empresa.

### Aprendizado
Prompts pedindo analogias e simplificações geram respostas mais didáticas.

---

## 🧠 Prompt 2 – Comparação Técnica

### Prompt
```text
Compare Switch Layer 2 e Layer 3 mostrando vantagens, desvantagens e casos de uso.
```

### Resultado
A IA gerou uma tabela comparativa clara entre os dois modelos.

### Dificuldade Encontrada
Em alguns momentos a resposta ficou muito genérica.

### Solução
Foi necessário refinar o prompt:

```text
Compare Switch Layer 2 e Layer 3 em ambientes corporativos de médio porte.
```

---

## 🧠 Prompt 3 – Troubleshooting

### Prompt
```text
Quais comandos Cisco IOS ajudam a identificar problemas de VLAN?
```

### Resultado
Foram sugeridos comandos úteis como:

```bash
show vlan brief
show interfaces trunk
show mac address-table
show spanning-tree
```

### Aprendizado
Perguntas específicas geram respostas mais úteis tecnicamente.

---

# ⚠️ Cicatrizes e Troubleshooting

| Problema | Solução |
|---|---|
| Respostas genéricas | Criar prompts mais específicos |
| Explicações muito longas | Definir limite de linhas ou tópicos |
| Pouco foco técnico | Informar o contexto corporativo |
| Falta de exemplos práticos | Solicitar exemplos reais |

---

# 📘 Miniguia de Estudos

## 🔹 O que é uma VLAN?
VLAN (Virtual Local Area Network) é uma segmentação lógica da rede que permite separar dispositivos mesmo estando conectados no mesmo switch físico.

### Benefícios
- Melhor organização da rede;
- Maior segurança;
- Redução de broadcast;
- Facilidade de gerenciamento.

---

## 🔹 Layer 2 vs Layer 3

| Layer 2 | Layer 3 |
|---|---|
| Trabalha com MAC Address | Trabalha com IP |
| Não faz roteamento | Faz roteamento |
| Mais simples | Mais inteligente |

---

# 📖 Glossário

| Termo | Definição |
|---|---|
| VLAN | Segmentação lógica da rede |
| Trunk | Porta que transporta múltiplas VLANs |
| Access Port | Porta associada a uma única VLAN |
| MAC Address | Endereço físico da placa de rede |
| Broadcast | Comunicação enviada para todos os dispositivos |
| Gateway | Equipamento responsável pela saída da rede |

---

# 🧩 Prompts Reutilizáveis

## Para Revisão Rápida
```text
Resuma este conteúdo em tópicos curtos para revisão rápida.
```

## Para Troubleshooting
```text
Quais comandos ajudam a diagnosticar problemas relacionados a este assunto?
```

## Para Comparações
```text
Compare as tecnologias destacando vantagens, desvantagens e cenários ideais.
```

---

# 🚀 Conclusão

Este projeto demonstrou como o NotebookLM pode ser utilizado como uma poderosa ferramenta de apoio aos estudos técnicos.

A experiência mostrou que a qualidade dos resultados depende diretamente da qualidade dos prompts utilizados.

---

# 🛠️ Tecnologias Utilizadas

- NotebookLM
- GitHub
- Markdown
- Inteligência Artificial Generativa

---

# 👨‍💻 Autor

Projeto desenvolvido para fins educacionais na plataforma DIO.
