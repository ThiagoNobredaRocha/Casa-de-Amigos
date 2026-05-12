🍰 Casa de Amigos - Sistema de Gestão de Doceria

📝 Descrição do Projeto
A Casa de Amigos é uma doceria especializada em bolos caseiros e brownies que busca migrar do controle manual (cadernos e WhatsApp) para um sistema informatizado. O objetivo é automatizar vendas, estoque e produção, permitindo uma interface intuitiva e funcionamento offline.  

👥 Atores do Sistema:

Ator,Papel,Classificação
Cliente,Consulta produtos e realiza pedidos   ,Primário
Atendente,Gerencia o atendimento e pedidos   ,Secundário
Confeiteiro,Responsável pela produção   ,Secundário
Gerente/Sócio,Administra o sistema e relatórios   ,Primário

🛠️ Requisitos Funcionais (Principais)

RF01: Exibição de cardápio completo com fotos e preços.  
RF04: Personalização de bolos pelo usuário.  
RF07: Organização de pedidos por horário e prioridade.  
RF14: Funcionamento parcial em modo offline.

📏 Regras de Negócio (RN)

As regras principais que regem o fluxo de pedidos são:
RN01: Pedidos personalizados exigem 24h de antecedência.  
RN04: Bloqueio de pedidos para produtos sem estoque.  
RN11: Pedidos atrasados ganham prioridade máxima automaticamente.

🏗️ Arquitetura RecomendadaFront-end: 

PWA (Progressive Web App) com HTML5, CSS3 e JavaScript. 
Back-end: Node.js com API REST.  
Banco de Dados: PostgreSQL (Nuvem) e SQLite (Cache Offline).  

🚀 MVP (Produto Mínimo Viável)
A primeira versão deve focar no essencial para eliminar o uso de cadernos:

Cardápio digital.  
Realização de pedidos com escolha de horário.  
Organização da fila de produção para o confeiteiro.  
Login básico e funcionamento offline.

🔒 Segurança e Privacidade

Criptografia de dados via AES-256.  
Comunicação via protocolo TLS 1.3.  
Conformidade integral com a LGPD.