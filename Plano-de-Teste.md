# Plano de Teste

**Bell Investimentos**

*versão 0.1*

## Histórico das alterações

   Data    | Versão |    Descrição   | Autor(a)
-----------|--------|----------------|-----------------
18/09/2023 |  0.0   | Release inicial | Mariana Megumi Yorinori
21/11/2023 |  0.1   | Versão Final    | Mariana Megumi Yorinori


## 1 - Introdução

Este documento tem como objetivo centralizar e descrever os processos para o desenvolvimento do site Bell Finanças; organizar as informações sobre o cronograma do projeto; apresentar as funcionalidades e requisitos a testar; em função de um gerenciamento mais transparente e coletivo, facilitando o acompanhamento da evolução dos testes.

Nesse documento, você encontrará:
- Informações do projeto e os componentes de software que devem ser testados;
- Lista dos requisitos a testar;
- Descrição das estratégias de teste a serem empregadas;
- Recursos necessários e estimativa dos esforços de teste;
- Lista dos elementos resultantes do projeto de testes.

Apresentação ao programa: 
Bell Finanças é um site construído em HTML, CSS e JavaScript. Um projeto de educação financeira, tendo como objetivo principal ser informativo, de forma amigável para iniciantes no ramo, sobre assuntos que dizem respeito ao meio de investimentos e finanças, possuindo como seu mascote e dono, Bell. 

## 2 - Requisitos a Testar

Seção dedicada aos casos de uso e requisitos não funcionais, sendo eles objetos dos testes ao longo do desenvolvimento.

### Casos de uso 01 - Tela de menu:
#### 1.1 Carrossel
- O visitante acessa a página do menu:
    -O sistema exibe dados dinâmicos sobre o valor das ações de determinadas empresas com uma animação de carrossel na parte de cima do site. 

#### 1.2 Bell Mascote                           
- O visitante clica no ícone do Bell:
    - O sistema inicia uma animação de fala do mascote Bell.
    - O Bell apresenta uma saudação e informações iniciais sobre o site. Ao clicar no ícone do Bell, sua fala deve mudar continuamente para receber o 
      visitante e introduzi-lo ao site.

#### 1.3 Botão esquerda (renda fixa)
- O visitante passa o mouse sobre o botão:
     - O sistema inicia uma simples animação de brilho para destacar o botão.
- O visitante clica no botão:
     - O sistema direciona o visitante a tela de renda fixa.

#### 1.4 Botão direita (renda variável)
- O visitante passa o mouse sobre o botão:
     - O sistema inicia uma simples animação de brilho para destacar o botão.
- O visitante clica no botão:
     - O sistema direciona o visitante a tela de renda variável.

#### 1.5 Repositório
- O visitante passa o mouse sobre o botão:
     - O sistema inicia uma simples animação de aumento para destacar o botão.
- O visitante clica no botão:
     - O sistema direciona o visitante ao repositório no GitHub do projeto simulador pregão.

#### 1.6 Colaboradores
- O visitante passa o mouse sobre os botões:
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica em uma das fotos:
     - O sistema direciona o visitante ao perfil no GitHub do colaborador selecionado.

### Casos de uso 02 - Tela de renda fixa:
#### 1.1 Botões (LCI, LCA, CBD, poupança)
- O visitante clica em um botão individual:
    -O sistema exibe na caixa de texto do Bell, informações sobre o assunto selecionado, separado por páginas.

#### 1.2 Mudar fala (frente)
- O visitante passa o mouse sobre o botão de seta para esquerda (do sistema):
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica na seta para esquerda (do sistema):
     - O sistema avança uma página nas informações até voltar em um loop, exibindo sua posição, número de páginas contidas e assunto sendo exibido.

#### 1.3 Mudar fala (Trás)
- O visitante passa o mouse sobre o botão de seta para direita (do sistema):
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica na seta para direita (do sistema):
     - O sistema volta uma página nas informações, até que chegue na primeira de volta; quando isso acontece, o botão fica desativado até avançar uma 
       página de novo.

#### 1.4 Home
- O visitante passa o mouse sobre o botão home:
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica no botão home:
     - O sistema direciona o usuário de volta à tela de menu.

### Casos de uso 03 - Tela de renda variável:
#### 1.1 Botões (Ações, FII)
- O visitante clica em um botão individual:
    -O sistema exibe na caixa de texto do Bell, informações sobre o assunto selecionado, separado por páginas.

#### 1.2 Mudar fala (frente)
- O visitante passa o mouse sobre o botão de seta para esquerda (do sistema):
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica na seta para esquerda (do sistema):
     - O sistema avança uma página nas informações até voltar em um loop, exibindo sua posição, número de páginas contidas e assunto sendo exibido.

#### 1.3 Mudar fala (Trás)
- O visitante passa o mouse sobre o botão de seta para direita (do sistema):
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica na seta para direita (do sistema):
     - O sistema volta uma página nas informações, até que chegue na primeira de volta; quando isso acontece, o botão fica desativado até avançar uma 
       página de novo.

#### 1.4 Home
- O visitante passa o mouse sobre o botão home:
     - O sistema inicia uma simples animação de aumento e brilho para destacar o botão selecionado.
- O visitante clica no botão home:
     - O sistema direciona o usuário de volta à tela de menu.

### Requisitos não-funcionais:
#### 1.1 Desempenho
- O site deve ter tempo de carregamento das páginas inferior a 3 segundos para proporcionar uma experiência de usuário rápida.

#### 1.2 Usabilidade
- O design do site deve ser responsivo, proporcionando uma experiência consistente em dispositivos desktop e móveis.
- A interface do usuário deve ser intuitiva e fácil de usar para visitantes de todas as faixas etárias e níveis de habilidade.

#### 1.3 Manutenção
- Atualizações e manutenções do site devem ser realizadas com impacto mínimo no tempo de atividade.
- A documentação do código e do sistema deve ser mantida e estar acessível para a equipe de desenvolvimento.

