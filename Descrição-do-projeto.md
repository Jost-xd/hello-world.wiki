# Descrição do Projeto

O **EstufaControl** é um aplicativo móvel voltado ao monitoramento e controle remoto de estufas agropecuárias. A proposta é integrar sensores de campo (temperatura, umidade do ar, umidade do solo e luminosidade) e atuadores (irrigação, ventilação e iluminação artificial) a uma interface móvel intuitiva, permitindo que o produtor rural acompanhe em tempo real as condições ambientais internas da estufa e atue remotamente sobre os equipamentos instalados.

A solução segue arquitetura cliente-servidor: dispositivos IoT instalados na estufa coletam os dados ambientais e os transmitem via Wi-Fi/MQTT a um servidor intermediário responsável pelo armazenamento e processamento das informações. O aplicativo Android consome esses dados por meio de requisições à API do servidor, exibindo-os em formato de painel (dashboard) e permitindo o envio de comandos de controle aos atuadores.

O projeto também contempla um módulo administrativo, para configuração de parâmetros críticos, gerenciamento de usuários com diferentes níveis de permissão e supervisão de múltiplas estufas, cenário comum em propriedades de médio e grande porte.

Do ponto de vista acadêmico, o projeto será desenvolvido de forma incremental ao longo da disciplina, incorporando progressivamente conceitos de desenvolvimento de interfaces, persistência de dados, comunicação em rede e boas práticas de engenharia de software, culminando em uma entrega final funcional no Módulo 8.

---
⬅ [Voltar para a Home](Home)  |  ➡ [Próximo: Declaração do Problema](Declaracao-do-Problema)
