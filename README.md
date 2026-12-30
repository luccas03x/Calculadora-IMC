<h1 align="center">⚖️ Calculadora de IMC</h1>

<p align="center">
  Uma calculadora de Índice de Massa Corporal: você digita o peso e a altura, e ela mostra o seu IMC e em qual faixa ele está.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Calculadora-IMC/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: a calculadora com a ilustração no computador e dois resultados diferentes no celular, um em verde e outro em vermelho" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

Esse é um site feito só com HTML, CSS e JavaScript. Fiz ele em 2024, acompanhando o vídeo [**Como fazer uma calculadora de IMC RESPONSIVA com HTML, CSS e JavaScript**](https://www.youtube.com/watch?v=UBYqkpsafyI), da **Larissa Kich**.

A conta é o peso dividido pela altura ao quadrado. Uma pessoa com 70 kg e 1,75 m, por exemplo, tem o IMC de 22,86. Depois da conta, o site mostra uma mensagem de acordo com o resultado:

| IMC | Resultado |
|---|---|
| Menor que 18,5 | Abaixo do peso |
| De 18,5 a 25 | Peso ideal |
| Acima de 25 até 30 | Sobrepeso |
| Acima de 30 até 35 | Obesidade moderada |
| Acima de 35 até 40 | Obesidade severa |
| Acima de 40 | Obesidade mórbida |

> O IMC é só uma referência geral para adultos e não substitui a avaliação de um profissional de saúde.

## ✨ Funcionalidades

- Cálculo do IMC sem recarregar a página, com o resultado em duas casas decimais
- Número em verde quando o peso está na faixa ideal e em vermelho nas outras
- Campos obrigatórios, que não deixam calcular sem o peso ou a altura
- Altura aceita em metros (1,75) ou em centímetros (175)
- Link para uma página com mais informações sobre o IMC
- Layout responsivo: em telas menores a ilustração some, e no celular a calculadora ocupa a tela toda

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- Font Awesome (ícones)
- Google Fonts (fonte Poppins)
- Git e GitHub
- GitHub Pages (hospedagem)

## 🔧 O que eu mudei nesta revisão

Em 2026, revisei o projeto com a ajuda do **Claude**, que encontrou e corrigiu estes problemas:

- O campo de peso só aceitava números inteiros. Agora dá para digitar valores como 70,5.
- Quem digitava a altura em centímetros recebia um IMC de 0,00. Agora o site converte para metros antes da conta.
- Peso e altura zerados ou negativos não são mais aceitos.

## 🧠 O que eu aprendi

- Ouvir o envio de um formulário com o evento `submit` e usar o `preventDefault` para a página não recarregar
- Pegar o que foi digitado nos campos com `.value`
- Separar as faixas do IMC com `if`, `else if` e `else`
- Arredondar o resultado com `toFixed` e trocar o ponto por vírgula com `replace`
- Mostrar o resultado e mudar a cor dele adicionando e removendo classes com `classList`
- Fazer o traço verde embaixo do título com o pseudo-elemento `:after`
- Tirar as setinhas que o navegador coloca nos campos de número
- Adaptar o site para telas menores com media queries

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando o [vídeo](https://www.youtube.com/watch?v=UBYqkpsafyI) da **Larissa Kich** no YouTube.

Os ícones da página são do [Font Awesome](https://fontawesome.com/) e a fonte Poppins é do [Google Fonts](https://fonts.google.com/specimen/Poppins). O link de mais informações leva para o [Mundo Educação](https://mundoeducacao.uol.com.br/saude-bem-estar/imc.html).
