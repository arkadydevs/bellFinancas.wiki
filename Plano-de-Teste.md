# Plano de Teste

**Bell Investimentos**

*versão 0.1*

# Histórico das alterações

   Data    | Versão |    Descrição   | Autor(a)
-----------|--------|----------------|-----------------
18/09/2023 |  0.0   | Release inicial | Mariana Megumi Yorinori
21/11/2023 |  0.1   | Versão Final    | Mariana Megumi Yorinori


# 1 - Introdução

Este documento tem como objetivo centralizar e descrever os processos para o desenvolvimento do site Bell Finanças; organizar as informações sobre o cronograma do projeto; apresentar as funcionalidades e requisitos a testar; em função de um gerenciamento mais transparente e coletivo, facilitando o acompanhamento da evolução dos testes.

Nesse documento, você encontrará:
- Informações do projeto e os componentes de software que devem ser testados;
- Lista dos requisitos a testar;
- Descrição das estratégias de teste a serem empregadas;
- Recursos necessários e estimativa dos esforços de teste;
- Lista dos elementos resultantes do projeto de testes.

Apresentação ao programa: 
Bell Finanças é um site construído em HTML, CSS e JavaScript. Um projeto de educação financeira, tendo como objetivo principal ser informativo, de forma amigável para iniciantes no ramo, sobre assuntos que dizem respeito ao meio de investimentos e finanças, possuindo como seu mascote e dono, Bell. 

# 2 - Requisitos a Testar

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

# 3 - Tipos de teste

Para teste de design de interface, será utilizado como base as heurísticas de Nielsen.
Aqui deve-se verificar se cada item se encaixa no projeto para certificação de qualidade e acessibilidade ao usuário.
#### 1. Visibilidade do Status do Sistema:
- Feedback instantâneos do que está acontecendo na tela.
#### 2. Compatibilidade entre o sistema e o mundo real:
- Utilização de conceitos familiares ao usuário para exibir a interface.
#### 3. Controle e liberdade para o usuário:
- Controle para o usuário fazer e desfazer ações.
#### 4. Consistência e padronização:
- Padronização de significados e interface para a familiarização do usuário com o 
  programa.
#### 5. Prevenção de erros:
- Sinalizações e avisos de ações que possam impactar o progresso do usuário no uso 
  do programa. 
#### 6. Reconhecimento em vez de memorização:
- Visibilidade de informações importantes para que o usuário tenha que decorar o 
  mínimo de caminhos complicados o possível.
#### 7. Eficiência e flexibilidade de uso:
- Deve ser capaz de atender as necessidades de ambos usuários experientes e 
  inexperientes, com informações detalhadas, porém, que possam ser aprimoradas. Como 
  por exemplo: pelo uso de atalhos de teclado.
#### 8. Estética e design minimalista
- Utilização de diálogos e informações relevantes, ou seja, evitar o uso 
  desnecessário de elementos visuais poluentes que possam confundir o usuário.
#### 9. Ajude os usuários a reconhecerem, diagnosticarem e recuperarem-se de erros
- Mensagens de erros em linguagem simples e que preferivelmente sugiram uma solução.
#### 10. Ajuda e documentação
- Inclusão de ferramentas de auxílio ao usuário.

####
<br/>
<table>
    <tr>
        <th>
            Diagrama de testes
        </th>
        <th colspan="4">
            verificação de usabilidade do site
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="2">
            (x) manual
        </th>
        <th colspan="2">
            (x) automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th>
            Integração ( )
        </th>
        <th>
            Sistema ( )
        </th>
        <th>
            Unidade ( )
        </th>
        <th>
            Aceitação (x)
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="2">
            Caixa branca (x)
        </th>
        <th colspan="2">
            Caixa preta (x)
        </th>
    </tr>
    <tr>
        <th>
            Responsáveis
        </th>
        <th colspan="4">
            Programadores e equipe de testes
        </th>
    </tr>
</table>
<br/>

# 4 - Feedback do usuário
A utilidade do site será acompanhada por meio de formulários de pesquisa oferecidos aos usuários, para que possamos tornar a ferramenta ainda mais eficaz com base no feedback recebido.

#### Questionário de investimento: 
https://docs.google.com/forms/d/e/1FAIpQLScK_Ey8OIprXknhO1-yw1LHWMrhAvcnL5ChM5h4Q4FE3MF4ew/viewform?vc=0&c=0&w=1&flr=0&pli=1
- Medir o quanto o material oferecido pelo site é relevante.

