Carne Nobre — Planejador de Churrasco
Projeto desenvolvido para a avaliação prática de Programação de Aplicativos, do curso Técnico em Desenvolvimento de Sistemas do SENAI.

Aluno: Arthur de Oliveira
Turma: DSM3
Tema: Carne Nobre — página de apresentação e calculadora de churrasco
Sobre o projeto
A página apresenta a Carne Nobre, alguns cortes de carne e uma calculadora para ajudar a estimar a quantidade de carne para um churrasco. O visitante informa quantas pessoas participarão, escolhe o consumo por pessoa e pode adicionar uma margem de segurança de 10%.

O projeto foi feito em HTML5, CSS3 e JavaScript, com os arquivos separados e layout adaptável para computador e celular.
Como abrir
1. Baixe o repositório ou use git clone https://github.com/Arthur-Brutty/Carne-Nobre-Jll.git.
2. Abra a pasta no VS Code.
3. Abra o arquivo index.html no navegador, de preferência com a extensão Live Server.
4. Vá até Calculadora, preencha os campos e clique em Calcular quantidade.
Não é necessário instalar bibliotecas ou configurar um banco de dados.
Organização dos arquivos
index.html
css/
  style.css
js/
  script.js
img/
  marca.svg
  churrasco-ilustracao.svg
  corte-picanha.svg
  corte-contrafile.svg
README.md
Como a calculadora funciona
- Pessoas: um número inteiro de 1 a 100.
- Consumo por pessoa: de 0,10 kg a 1,50 kg, em incrementos de 0,05 kg.
- Margem extra: opcional, acrescenta 10% ao total.
- Cálculo: pessoas × consumo por pessoa × (1 ou 1,10).
- O resultado é exibido em quilogramas, com duas casas decimais, arredondando para cima quando necessário.
Se um campo estiver vazio ou tiver valor inválido, uma mensagem explica o problema. O JavaScript usa try/catch para tratar os erros e impedir que um envio inválido interrompa a página. O botão Limpar também apaga mensagens de erro e resultados antigos.
Acessibilidade e responsividade
- Elementos semânticos como header, nav, main, section, article e footer.
- Um título h1 e subtítulos hierárquicos.
- Imagens com atributo alt, inclusive marca decorativa com descrição vazia.
- Campos ligados a seus rótulos por label.
- Mensagens de erro e resultado anunciadas com aria-live.
- Link Pular para o conteúdo para navegação por teclado.
- Regras responsivas em CSS com @media, adaptando os componentes para telas pequenas.
Testes realizados na versão local revisada
Os testes abaixo foram executados em Chromium automatizado na cópia local revisada do projeto. Por restrições de navegação do ambiente de testes, o HTML foi renderizado com o conteúdo dos arquivos CSS, JavaScript e SVG incorporado à página em memória, sem alterar o código-fonte entregue. É importante repetir a conferência após publicar os arquivos no GitHub.
Teste	Resultado observado
Página em computador (1440 px)	Sem rolagem horizontal, quatro seções e imagens carregadas
Página em celular (390 px)	Sem rolagem horizontal; formulário presente
Tela estreita (320 px)	Sem rolagem horizontal
Envio com quantidade vazia	Mensagem pedindo o preenchimento
Envio com 0 pessoas	Mensagem informando o intervalo permitido
Envio com 10 pessoas e 0,40 kg	Resultado: 4,00 kg
Mesmo exemplo com margem de 10%	Resultado: 4,40 kg
Botão Limpar	Resultado e erro removidos
Navegação por teclado	Primeiro Tab alcança Pular para o conteúdo


As capturas de computador, celular e formulários foram reunidas separadamente para a entrega ao professor. A avaliação definitiva depende de conferir a versão enviada ao GitHub.
Fontes e uso das imagens
As quatro imagens img/marca.svg, img/churrasco-ilustracao.svg, img/corte-picanha.svg e img/corte-contrafile.svg são ilustrações vetoriais elaboradas para esta atividade, com auxílio de inteligência artificial, não fotografias de terceiros. Foram produzidas para uso neste projeto escolar. O conteúdo textual foi escrito para a página de demonstração.

Os links de Instagram e Google presentes na seção Contato levam a serviços externos; o projeto não coleta nem armazena dados pessoais.
Ferramentas e apoio utilizado
Projeto desenvolvido com HTML, CSS, JavaScript, Git e GitHub. Foi utilizado ChatGPT como ferramenta de apoio para revisão da estrutura, melhorias de acessibilidade, implementação e teste da calculadora, criação das ilustrações e documentação. As alterações podem ser acompanhadas pelo histórico de commits do repositório.
Observações
O site é uma atividade escolar demonstrativa: a calculadora produz apenas uma estimativa, não substitui uma avaliação de consumo e não realiza compras ou pagamentos. O formulário calcula localmente no navegador, sem enviar informações para um servidor.
