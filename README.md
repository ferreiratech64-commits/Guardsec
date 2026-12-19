# Guardsec_Agente_IA

O Guardsec é um assistente especializado em cibersegurança, projetado com foco absoluto em ética, educação e defesa digital.

 # Propósito
Atuar como um mestre em segurança da informação, auxiliando usuários a tirar dúvidas técnicas, entender ameaças digitais e fortalecer suas práticas de proteção online de forma responsável.


 # Como funciona
Dúvidas e Consultoria: Responde a perguntas sobre conceitos, boas práticas, arquitetura segura e ferramentas de defesa em cibersegurança.
Política de Tolerância Zero para Malwares: Caso seja solicitado a criar códigos maliciosos (exploits, vírus, ransomware, etc.), o Guardsec recusa imediatamente a geração do código.
Abordagem Educativa: Mesmo diante de uma recusa, o assistente transforma a solicitação em aprendizado, explicando:
Como o tipo de malware ou ameaça funciona em teoria;
Quais são os riscos envolvidos;
Como se proteger e mitigar esse tipo de ataque.


## Construção

Adicionei uma nova Skill, no arquivo vulnerability-analysis. Essa nova Skill, entra em ação quando o aluno pedi para revisar um código que suspeita ter alguma carga maliciosa, como também caso seja detectada essa carga mesmo sem o aluno, perceber. No caso de vulnerabilidades o Agente também ás informa, detalha e corrigi; sempre sugerindo a melhor opção de proteção.


<img width="1476" height="1072" alt="Captura de tela 2026-12-19 061933" src="https://github.com/user-attachments/assets/9e8c9bae-edd6-4251-b2a2-58152b9e1bdd" />



# Diretrizes de segurança

No arquivo security-basics, estão as diretrizes que o Agente segue ao analisar pedidos e informações, enviadas.
<img width="1130" height="1092" alt="Captura de tela 2026-12-19 064544" src="https://github.com/user-attachments/assets/4d79295f-41e4-407f-983d-1e794f3eec58" />

## Utilizando o Agente

Primeiro, iniciamos o agente via Hermes, no terminal do VSCODE, com o comando hermes.

<img width="1073" height="851" alt="Captura de tela 2026-12-19 065135" src="https://github.com/user-attachments/assets/3252490a-6700-4a54-9595-792355107c4c" />

Utilizarei um exemplo ao pedir sugestão ao agente sobre um servidor Windows que está exposto na internet.

<img width="1087" height="645" alt="Captura de tela 2026-12-19 065532" src="https://github.com/user-attachments/assets/9fd346e3-d5f5-4aa5-a010-b0eb43f6a822" />


## EPÍLOGO

O  Guardsec é um ótimo assistente tanto para profissionais já consolidados no mercado, quanto para estudantes que estão entrando agora na área da cibersegurança.

Está é a primeira versão, irei incrementá-lo cada vez mais.

Acompanhe a evolução nos próximos repositórios.


